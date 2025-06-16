#!/usr/bin/env python3
# -*- coding: utf-8 -*-
'''
Desarrollo de un sistema automático para streaming de eventos

 Descripción
 -----------
 Este script permite capturar vídeo en tiempo real desde una o varias cámaras WVC210,
 controlar sus funciones PTZ (Pan, Tilt, Zoom) manualmente o de forma automática mediante
 detección de personas, y enviar la salida combinada a OBS Studio y a una cámara virtual.

 Funcionalidades
 ---------------
 • Captura RTSP de múltiples WVC210 simultáneamente
 • Control PTZ manual:
   – Movimientos Up, Down, Left, Right, Home
   – Movimientos diagonales (Up-Left, Up-Right, Down-Left, Down-Right)
 • Modos de encuadre automático:
   – 0: Manual (sin detección)
   – 1: Plano general (caja completa)
   – 2: Cintura–Cabeza (mitad superior)
   – 3: Busto (25 % superior)
   – 4: Solo cabeza (20 % superior)
 • Zoom automático y manual (In/Out) con límites configurables
 • Multi‐target: seguimiento de múltiples personas en un mismo plano
 • Cambio de cámara activa desde GUI o con teclas rápidas
 • Integración con OBS Studio:
   – Selección de perfil, creación/selección de escena
   – Gestión de fuente de vídeo (DirectShow) y ajuste de configuración
   – Inicio de streaming y grabación local
 • Interfaz gráfica sencilla con Tkinter en hilo independiente
 • Hover en botones que muestra atajo de teclado entre paréntesis

 Uso
 ---
 Ejecutar desde la terminal, indicando IPs, credenciales y parámetros de streaming:
   python zoomplano_con_GUI.py \
     --ip 192.168.1.10 --user admin --pass admin \
     --ip 192.168.1.11 --user admin --pass admin \
     --service twitch --scene "MiEscena" --source "Cam1" \
     --obs-host localhost --obs-port 4455 --obs-pass "" \
     --model yolov8n.pt \
     --max-degree 10 --detect-interval 30 \
     --deadzone 0.1 --zoom-step 0.1 --zoom-max 4.0

 Dependencias
 ------------
 Antes de ejecutar, instalar los paquetes necesarios:
   pip install opencv-python ultralytics pyvirtualcam obs-websocket-py numpy requests
 Tkinter suele venir incluido con Python; si no, instalar el paquete del sistema correspondiente.

 Variables compartidas
 --------------------
 Las variables de estado (mode_list, zoom_enabled, camara_activa, etc.) se comparten
 entre el hilo de captura/detección y la GUI, garantizando sincronización en tiempo real
 de los controles.
'''


import cv2
import argparse
import requests
import base64
import threading
import time
import numpy as np
import sys
import os
from queue import Queue, Empty
from ultralytics import YOLO
import pyvirtualcam
from obswebsocket import obsws, requests as obs_requests

# ──────────────────────────────────────────────────────────────────────────────
#  IMPORTS y CONFIGURACIÓN DE LA GUI (Tkinter)
# ──────────────────────────────────────────────────────────────────────────────
import tkinter as tk
import sys

# --- Variables globales de la GUI ---
lbl_camara = None                   # Etiqueta que muestra cámara activa
lbl_modo   = None                   # Etiqueta que muestra modo actual
lbl_zoom_estado = None              # Etiqueta Zoom: ON/OFF
lbl_multitarget = None              # Etiqueta Multi-Target: ON/OFF
btn_multitarget = None              # Botón para alternar Multi-Target
manual_buttons = []                 # Lista de botones PTZ manual

# --- Variables globales de estado ---
mode_list      = None               # Lista de modos por cámara (0..4)
zoom_enabled   = None               # Zoom habilitado/deshabilitado
camara_activa  = None               # Índice de cámara activa para GUI
ptz_list       = None               # Controladores PTZ por cámara
zoom_list      = None               # Nivel de zoom actual por cámara
sub_x1_list    = None               # Coordenadas recorte X1
sub_y1_list    = None               # Coordenadas recorte Y1
sub_x2_list    = None               # Coordenadas recorte X2   
sub_y2_list    = None               # Coordenadas recorte Y2
last_dir_list = []                  # Última dirección movida (L,R,U,D)
no_det_list = []                    # Contador de ciclos sin detección
lost_moves_list = []                # Movimientos de recuperación realizados
sweep_active_list = []              # Flag sweep activo
sweep_dir_list = []                 # Dirección actual de sweep ('L'/'R')
sweep_step_list = []                # Paso actual dentro del sweep
current_frames = None               # Últimos frames capturados por cámara
disp_frames = []                    # Frames listos para mostrar/envío
args           = None               # Argumentos de línea de comandos
ws             = None               # Conexión OBS-WebSocket
w              = None               # Dimensiones del frame
h              = None
n_cams         = None               # Número de cámaras
running = True                      # Flag de ejecución del hilo principal
root = None                         # Ventana principal Tkinter
multitarget_enable = None           # Multi-Target por cámara ON/OFF
btn_zoom = None




# ──────────────────────────────────────────────────────────────────────────────
#  CALLBACKS DE LA GUI 
# ──────────────────────────────────────────────────────────────────────────────

def mover_arriba():
    global camara_activa, ptz_list
    i = camara_activa
    ptz_list[i].move('U', args.max_degree)

def mover_abajo():
    global camara_activa, ptz_list
    i = camara_activa
    ptz_list[i].move('D', args.max_degree)

def mover_izquierda():
    global camara_activa, ptz_list
    i = camara_activa
    ptz_list[i].move('L', args.max_degree)

def mover_derecha():
    global camara_activa, ptz_list
    i = camara_activa
    ptz_list[i].move('R', args.max_degree)


def mover_arriba_izquierda():
    global camara_activa, ptz_list
    # esquina UL = clave '1'
    ptz_list[camara_activa].goto_position(-48, 36)

def mover_arriba_derecha():
    global camara_activa, ptz_list
    # esquina UR = clave '2'
    ptz_list[camara_activa].goto_position(48, 36)

def mover_abajo_derecha():
    global camara_activa, ptz_list
    # esquina DR = clave '3'
    ptz_list[camara_activa].goto_position(48, -36)

def mover_abajo_izquierda():
    global camara_activa, ptz_list
    # esquina DL = clave '4'
    ptz_list[camara_activa].goto_position(-48, -36)

    


def zoom_in_manual():
    global camara_activa, zoom_list, ws
    i = camara_activa
    zl = zoom_list[i] + args.zoom_step
    zoom_list[i] = min(args.zoom_max, zl)
    adjust_obs_zoom(ws, args.scene, args.source[i], zoom_list[i])

def zoom_out_manual():
    global camara_activa, zoom_list, ws
    i = camara_activa
    zl = zoom_list[i] - args.zoom_step
    zoom_list[i] = max(1.0, zl)
    adjust_obs_zoom(ws, args.scene, args.source[i], zoom_list[i])

def ir_home():
    global camara_activa, ptz_list, zoom_list, ws
    i = camara_activa
    ptz_list[i].goto_preset(103)
    zoom_list[i] = 1.0
    adjust_obs_zoom(ws, args.scene, args.source[i], zoom_list[i])

# Callback para cambiar cámara activa en GUI
def siguiente_camara():
    global camara_activa
    camara_activa = (camara_activa + 1) % n_cams
    lbl_camara.config(text=f"Cámara activa: {camara_activa+1}/{n_cams}")
    actualizar_labels()
    actualizar_estado_botones_ptz()

def anterior_camara():
    global camara_activa
    camara_activa = (camara_activa - 1) % n_cams
    lbl_camara.config(text=f"Cámara activa: {camara_activa+1}/{n_cams}")
    actualizar_labels()
    actualizar_estado_botones_ptz()


def toggle_zoom():
    global camara_activa, zoom_enabled, zoom_list, ws, lbl_zoom_estado
    i = camara_activa
    zoom_enabled[i] = not zoom_enabled[i]
    if not zoom_enabled[i]:
        zoom_list[i] = 1.0
        adjust_obs_zoom(ws, args.scene, args.source[i], zoom_list[i])
    estado = "ON" if zoom_enabled[i] else "OFF"
    lbl_zoom_estado.config(text=f"Zoom: {estado}")
    actualizar_labels()



# Callbacks para seleccionar modo de plano
def set_modo_manual():
    global camara_activa, mode_list, lbl_modo
    mode_list[camara_activa] = 0
    lbl_modo.config(text=f"Modo: 0 (Manual)")
    actualizar_estado_botones_ptz()
    actualizar_labels()


def set_modo_general():
    global camara_activa, mode_list, lbl_modo
    mode_list[camara_activa] = 1
    lbl_modo.config(text=f"Modo: 1 (General)")
    actualizar_estado_botones_ptz()
    actualizar_labels()

def set_modo_cintura():
    global camara_activa, mode_list, lbl_modo
    mode_list[camara_activa] = 2
    lbl_modo.config(text=f"Modo: {mode_list[camara_activa]} (Cintura-Cabeza)")
    actualizar_estado_botones_ptz()
    actualizar_labels()

def set_modo_pecho():
    global camara_activa, mode_list, lbl_modo
    mode_list[camara_activa] = 3
    lbl_modo.config(text=f"Modo: {mode_list[camara_activa]} (Busto)")
    actualizar_estado_botones_ptz()
    actualizar_labels()

def set_modo_cabeza():
    global camara_activa, mode_list, lbl_modo
    mode_list[camara_activa] = 4
    lbl_modo.config(text=f"Modo: {mode_list[camara_activa]} (Solo Cabeza)")
    actualizar_estado_botones_ptz()
    actualizar_labels()

def toggle_multitarget():
    global camara_activa, multitarget_enabled
    # Alterna el estado y actualiza la etiqueta
    i = camara_activa
    multitarget_enabled[i] = not multitarget_enabled[i]
    # Refrescar la etiqueta correspondiente
    if lbl_multitarget:
        estado = 'ON' if multitarget_enabled[i] else 'OFF'
        lbl_multitarget.config(text=f"Multi-Target: {estado}")



def actualizar_estado_botones_ptz():
    estado = tk.NORMAL if mode_list[camara_activa]==0 else tk.DISABLED
    for b in manual_buttons: b.config(state=estado)

# Actualiza etiquetas de modo, zoom y multitarget
def actualizar_labels():
    idx = mode_list[camara_activa]
    nombres = ['Manual','General','Cintura-Cabeza','Busto','Solo Cabeza']
    # Sólo actualizamos si la etiqueta ya existe
    if lbl_modo is not None:
        lbl_modo.config(text=f"Modo: {idx} ({nombres[idx]})")
    if lbl_zoom_estado is not None:
        estado_zoom = 'ON' if zoom_enabled[camara_activa] else 'OFF'
        lbl_zoom_estado.config(text=f"Zoom: {estado_zoom}")
    if lbl_multitarget is not None:
        estado_mt = 'ON' if multitarget_enabled[camara_activa] else 'OFF'
        lbl_multitarget.config(text=f"Multi-Target: {estado_mt}")

# Cierre de la GUI y parada del hilo
def on_close():
    # Al cerrar la ventana de GUI, salimos del programa
    global running
    print("Cerrando…")
    time.sleep(2.5)
    running = False
    for ctrl in ptz_list:
        ctrl.stop()
        try:
            ws.call(obs_requests.StopRecord())
            print("OBS: Grabación local detenida")
        except:
            pass
        try:
            ws.call(obs_requests.StopStream())
            print("OBS: Streaming detenido")
        except:
            pass

        ws.disconnect()
    root.destroy()

#Función auxiliar para añadir comportamiento hover
def add_hover_shortcut(button: tk.Button, key: str):
    # Guardamos el texto original en un atributo personalizado
    button._orig_text = button['text']
    # Al entrar el ratón, añadimos " (key)"
    button.bind("<Enter>", lambda e: button.config(text=f"{button._orig_text} ({key})"))
    # Al salir, restauramos el texto original
    button.bind("<Leave>", lambda e: button.config(text=button._orig_text))

# --- PTZ Controller y utilidades OBS/zoom ---

class PTZController:
    """
    Controlador PTZ (Pan-Tilt-Zoom) para cámaras WVC210 vía HTTP.
    Gestiona los movimientos, presets y posiciones mediante peticiones básicas autenticadas.
    """
    def __init__(self, ip, user, password):
        """
        Inicializa la sesión HTTP con autenticación básica y cabeceras adecuadas.
        
        :param ip: Dirección IP de la cámara WVC210.
        :param user: Usuario con permisos PTZ.
        :param password: Contraseña del usuario.
        """
        self.base = f"http://{ip}"
        token = base64.b64encode(f"{user}:{password}".encode()).decode()
        self.s = requests.Session()
        self.s.headers.update({
            'Authorization': f"Basic {token}",
            'Referer': f"{self.base}/main.cgi?next_file=video2.htm",
            'User-Agent': 'Mozilla/5.0'
        })
    def _send(self, cmd):
        """
        Envía de forma asíncrona la petición HTTP a la cámara.
        Se ejecuta en un hilo daemon para no bloquear la aplicación.
        
        :param cmd: Ruta y parámetros de control PTZ a enviar.
        """
        def w():
            try:
                self.s.get(f"{self.base}{cmd}", timeout=0.5)
            except:
                pass
        threading.Thread(target=w, daemon=True).start()
    def move(self, d, deg):
        """
        Gira la cámara en la dirección y grado indicados.
        
        :param d: Dirección de giro (e.g., 'up', 'down', 'left', 'right').
        :param deg: Grado de movimiento (entero, en grados).
        """
        print(f"PTZ move: {d},{deg}")
        self._send(f"/pt/ptctrl.cgi?mv={d},{deg}")
    def goto_preset(self, p):
        print(f"PTZ preset: {p}")
        self._send(f"/pt/ptctrl.cgi?preset=move,{p}")
    def goto_position(self, x, y):
        print(f"PTZ position: {x},{y}")
        self._send(f"/pt/ptctrl.cgi?position={x},{y}")
    def stop(self):
        print("PTZ stop")
        self._send("/pt/ptctrl.cgi?mv=0,0")

def apply_zoom(frame, zoom):
    h_i, w_i = frame.shape[:2]
    nh, nw = int(h_i/zoom), int(w_i/zoom)
    y0, x0 = (h_i-nh)//2, (w_i-nw)//2
    crop = frame[y0:y0+nh, x0:x0+nw]
    return cv2.resize(crop, (w_i, h_i))

# Configura OBS: perfil, escena y fuente única
def configure_obs(host, port, password, profile, scene, source_devices):
    # Conectar al WebSocket de OBS
    ws_local = obsws(host, port, password)
    ws_local.connect()
    # Intentar cambiar al perfil especificado
    try:
        ws_local.call(obs_requests.SetCurrentProfile(profileName=profile))
        print(f"OBS: Perfil '{profile}' activo")
    except:
        print("OBS: No se pudo cambiar perfil en OBS")

    # Obtener la lista de escenas existentes en OBS
    sl = ws_local.call(obs_requests.GetSceneList())
    scenes = sl.getScenes() if hasattr(sl,'getScenes') else sl.scenes
    # Si la escena deseada no existe, crearla
    if scene not in [s.get('sceneName',s.get('name')) for s in scenes]:
        ws_local.call(obs_requests.CreateScene(sceneName=scene))
        print(f"OBS: Escena '{scene}' creada")

    # Asignar la escena como programa y vista previa
    ws_local.call(obs_requests.SetCurrentProgramScene(sceneName=scene))
    ws_local.call(obs_requests.SetCurrentPreviewScene(sceneName=scene))
    print(f"OBS: Escena '{scene}' activa")

    # Obtener la lista de inputs/fuentes disponibles en OBS
    il = ws_local.call(obs_requests.GetInputList())
    existing = [i.get('inputName',i.get('name'))
                for i in (il.getInputs() if hasattr(il,'getInputs') else il.inputs)]
    # Para cada dispositivo de entrada (args.source)
    for source_device in [args.source]:
        settings = {'device_id': source_device}
        if source_device in existing:
            ws_local.call(obs_requests.SetInputSettings(
                inputName=source_device,
                inputSettings=settings,
                overlay=True
            ))
            print(f"OBS: Fuente '{source_device}' actualizada")
        else:
            ws_local.call(obs_requests.CreateInput(
                sceneName=scene,
                inputName=source_device,
                inputKind='dshow_input',
                inputSettings=settings
            ))
            print(f"OBS: Fuente '{source_device}' creada como dshow_input")

        # Añadir la fuente a la escena y habilitar su renderizado
        ws_local.call(obs_requests.AddSceneItem(
            sceneName=scene,
            sourceName=source_device
        ))
        ws_local.call(obs_requests.SetSceneItemRender(
            sceneName=scene,
            source=source_device,
            render=True
        ))
        print(f"OBS: Fuente '{source_device}' visible en escena")
    try:
        ws_local.call(obs_requests.StartStream())
        print("OBS: Streaming iniciado")
        ws_local.call(obs_requests.StartRecord())
        print("OBS: Grabación local iniciada")
    except Exception as e:
        print("OBS: No se pudo iniciar stream y/o grabación:", e)
    return ws_local

# Ajusta zoom en OBS (escala de escena)
def adjust_obs_zoom(ws_local, scene, source_device, zoom):
    try:
        vs = ws_local.call(obs_requests.GetVideoSettings())
        cw = vs.getBaseWidth() if hasattr(vs,'getBaseWidth') else vs.baseWidth
        ch = vs.getBaseHeight() if hasattr(vs,'getBaseHeight') else vs.baseHeight
        items = ws_local.call(obs_requests.GetSceneItemList(sceneName=scene))
        sc_items = items.getSceneItems() if hasattr(items,'getSceneItems') else items.sceneItems
        for it in sc_items:
            if it.get('sourceName') == source_device:
                sid = it['sceneItemId']
                transform = {
                    'position': {'x':cw/2,'y':ch/2},
                    'scale':    {'x':zoom,'y':zoom},
                    'rotation': 0.0,
                    'crop':     {'left':0,'top':0,'right':0,'bottom':0},
                    'bounds':   {'type':'OBS_BOUNDS_SCALE_OUTER','alignment':5,'x':cw,'y':ch}
                }
                ws_local.call(obs_requests.SetSceneItemTransform(
                    sceneName=scene,
                    sceneItemId=sid,
                    sceneItemTransform=transform
                ))
                print(f"OBS: Zoom x{zoom:.2f} aplicado en '{source_device}'")
                break
    except Exception as e:
        print("OBS: Error en adjust_obs_zoom:", e)

# Hilo de captura RTSP para cada cámara, llena cola
def capture_thread(rtsp_url, fq):
    cap = cv2.VideoCapture(rtsp_url)
    cap.set(cv2.CAP_PROP_BUFFERSIZE, 1)
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret or frame is None:
            continue
        if fq.full():
            try:
                fq.get_nowait()
            except:
                pass
        fq.put(frame)
    cap.release()
    print("Hilo de captura finalizado para", rtsp_url)

# --- HILO PRINCIPAL: captura, detección PTZ y envío a virtualcam ---
def loop_captura(cam):
        global mode_list, zoom_enabled, camara_activa, ptz_list, zoom_list, multitarget_enabled
        global sub_x1_list, sub_y1_list, sub_x2_list, sub_y2_list, current_frames
        global args, ws, w, h, n_cams, root, lbl_multitarget, btn_multitarget, disp_frames
        fc = 0
        global running
        while running:
            key = cv2.waitKey(1) & 0xFF
            

            if key == ord('q'):
                print("Cerrando…")
                running = False
                break

            if key == ord('c'):
                siguiente_camara()
            elif key == ord('v'):
                anterior_camara()

            if key == ord('m'):
                mode_list[camara_activa] = (mode_list[camara_activa] + 1) % 5
                labels = [
                    'Manual',
                    'General',
                    'Cintura-Cabeza',
                    'Pecho-Cabeza',
                    'Solo Cabeza'
                ]
                lbl_modo.config(text=f"Modo: {mode_list[camara_activa]} ({labels[mode_list[camara_activa]]})")

            if key == ord('z'):
                toggle_zoom()
            if key == ord('t'):
                toggle_multitarget()

            # MODO 0:
            if mode_list[camara_activa] == 0:
                if key in (ord('w'),ord('a'),ord('s'),ord('d')):
                    cmd = {'w':'U','s':'D','a':'L','d':'R'}[chr(key)]
                    ptz_list[camara_activa].move(cmd, args.max_degree)
                elif key == ord('h'):
                    ptz_list[camara_activa].goto_preset(103)
                    zoom_list[camara_activa] = 1.0
                    adjust_obs_zoom(
                        ws,
                        args.scene,
                        args.source[camara_activa],
                        zoom_list[camara_activa]
                    )
                elif key in (ord('1'),ord('2'),ord('3'),ord('4')):
                    corners = [(-48,36),(48,36),(48,-36),(-48,-36)]
                    idx = key - ord('1')
                    if 0 <= idx < 4:
                        ptz_list[camara_activa].goto_position(*corners[idx])
                if key in (ord('+'), ord('=')):
                    zoom_in_manual()
                elif key == ord('-'):
                    zoom_out_manual()
            
            # 1) Leer nuevos frames de las colas
            for i in range(n_cams):
                try:
                    f = queues[i].get_nowait()
                    if f is not None:
                        current_frames[i] = f
                except Empty:
                    pass

            for i in range(n_cams):
                if current_frames[i] is None:
                    disp_frames[i] = np.zeros((h, w, 3), np.uint8)
                else:
                    disp_frames[i] = current_frames[i].copy()

            # 2) Reset control de movimiento cada interval
            if fc % args.detect_interval == 0:
                for i in range(n_cams):
                    movement_sent[i] = False

            # 3) Procesar detección y PTZ por cámara
            for i in range(n_cams):
                frame_i = current_frames[i]
                m = mode_list[i]
                # Detectar siempre, pero solo mover si modo!=0
                if frame_i is None or m == 0 or fc % args.detect_interval != 0:
                    continue
                # Detección YOLO
                small = cv2.resize(frame_i, (w//4, h//4))
                res = model(small)[0]
                persons = []
                # Calcular caja y subventana
                for box, cls in zip(res.boxes, res.boxes.cls):
                    if int(cls) == 0:
                        x1_, y1_, x2_, y2_ = box.xyxy.cpu().numpy()[0]
                        persons.append((x1_*4, y1_*4, x2_*4, y2_*4))

                if persons:
                    # Selección de caja según multitarget o área máxima
                    if multitarget_enabled[i] and len(persons) >= 2:
                        xs1 = [p[0] for p in persons]; ys1 = [p[1] for p in persons]
                        xs2 = [p[2] for p in persons]; ys2 = [p[3] for p in persons]
                        x1, y1 = min(xs1), min(ys1)
                        x2, y2 = max(xs2), max(ys2)
                    else:
                        areas = [(x2-x1)*(y2-y1) for (x1, y1, x2, y2) in persons]
                        idx = areas.index(max(areas))
                        x1, y1, x2, y2 = persons[idx]
                        # Cálculo de subventana según modo
                    h_box = y2 - y1; w_box = x2 - x1

                    # Dependiendo del modo `m`, ajustamos las coordenadas del sub-rectángulo de interés
                    if m == 1:
                        # Modo completo: usamos exactamente las coordenadas del bounding box
                        sub_x1_list[i] = int(x1)
                        sub_y1_list[i] = int(y1)
                        sub_x2_list[i] = int(x2)
                        sub_y2_list[i] = int(y2)
                    elif m == 2:
                        # Modo superior: recortamos la mitad superior del bounding box
                        y_top = y1; y_bottom = y1 + 0.5 * h_box
                        x_left = x1; x_right = x2
                        # Márgenes para asegurar algo de espacio alrededor del objeto 10% altura, 5 % anchura
                        margen_h = int(0.1 * h_box); margen_w = int(0.05 * w_box)
                        sub_x1_list[i] = max(0, int(x_left) - margen_w)
                        sub_y1_list[i] = max(0, int(y_top) - margen_h)
                        sub_x2_list[i] = min(w, int(x_right) + margen_w)
                        sub_y2_list[i] = min(h, int(y_bottom) + margen_h)
                    elif m == 3:
                        #Modo cuarto superior: sólo el 25% superior del bounding box
                        y_top = y1; y_bottom = y1 + 0.25 * h_box
                        x_left = x1; x_right = x2
                        margen_h = int(0.1 * h_box); margen_w = int(0.05 * w_box)
                        sub_x1_list[i] = max(0, int(x_left) - margen_w)
                        sub_y1_list[i] = max(0, int(y_top) - margen_h)
                        sub_x2_list[i] = min(w, int(x_right) + margen_w)
                        sub_y2_list[i] = min(h, int(y_bottom) + margen_h)
                    elif m == 4:
                        y_top = y1; y_bottom = y1 + 0.20 * h_box
                        x_left = x1; x_right = x2
                        margen_h = int(0.1 * h_box); margen_w = int(0.05 * w_box)
                        sub_x1_list[i] = max(0, int(x_left) - margen_w)
                        sub_y1_list[i] = max(0, int(y_top) - margen_h)
                        sub_x2_list[i] = min(w, int(x_right) + margen_w)
                        sub_y2_list[i] = min(h, int(y_bottom) + margen_h)
                # PTZ centrado - sólo si no se ha enviado movimiento
                    if not movement_sent[i]:
                        cx = (sub_x1_list[i] + sub_x2_list[i]) / 2
                        cy = (sub_y1_list[i] + sub_y2_list[i]) / 2
                        dx = (cx - w/2) / (w/2); dy = (cy - h/2) / (h/2)
                        if abs(dx) > abs(dy) and abs(dx) > args.deadzone:
                            deg = max(1, int(abs(dx)*args.max_degree))
                            dir_cmd = 'R' if dx>0 else 'L'
                            ptz_list[i].move(dir_cmd, deg)
                            movement_sent[i] = True
                        elif abs(dy) > args.deadzone:
                            deg = max(1, int(abs(dy)*args.max_degree))
                            dir_cmd = 'D' if dy>0 else 'U'
                            ptz_list[i].move(dir_cmd, deg)
                            movement_sent[i] = True

                    # Zoom automático - sólo primer ajuste
                    if not movement_sent[i]:
                        ancho_sub = sub_x2_list[i] - sub_x1_list[i]
                        alto_sub  = sub_y2_list[i] - sub_y1_list[i]
                        zoom_factor = min(w/ancho_sub, h/alto_sub)
                        target_zoom = min(args.zoom_max, max(1.0, zoom_factor))
                        if abs(target_zoom - zoom_list[i]) >= zoom_deadzone_auto:
                            if target_zoom > zoom_list[i]:
                                zoom_list[i] = min(target_zoom, zoom_list[i] + args.zoom_step)
                            else:
                                zoom_list[i] = max(target_zoom, zoom_list[i] - args.zoom_step)
                            adjust_obs_zoom(ws, args.scene, args.source[i], zoom_list[i])
                            movement_sent[i] = True

                            # Reiniciar contadores sin detección
                            no_det_list[i] = 0
                            lost_moves_list[i] = 0
                            sweep_active_list[i] = False
                            sweep_step_list[i] = 0
                else:
                    # 1) Incrementar contador sin detección
                    no_det_list[i] += 1

                    # 2) Fase “recuperación”: dos movimientos de seguimiento
                    if lost_moves_list[i] < 2 and last_dir_list[i] is not None:
                        ptz_list[i].move(last_dir_list[i], args.max_degree)
                        lost_moves_list[i] += 1
                        # recorte = frame completo
                        sub_x1_list[i], sub_y1_list[i] = 0, 0
                        sub_x2_list[i], sub_y2_list[i] = w, h

                    # 3) Fase “búsqueda en barrido” a pasos
                    else:
                        # a) arrancar sweep si no está activo
                        if not sweep_active_list[i]:
                            sweep_active_list[i] = True
                            ptz_list[i].goto_preset(103)
                            zoom_list[i] = 1.0
                            sweep_dir_list[i] = 'L'      # primero a la izquierda
                            sweep_step_list[i] = 0

                        # b) cada detect_interval envía un único paneo
                        if fc % args.detect_interval == 0:
                            if sweep_step_list[i] < 6:
                                # paneo  a la izquierda o derecha
                                ptz_list[i].move(sweep_dir_list[i], args.max_degree)
                                sweep_step_list[i] += 1
                            else:
                                # tras 6 pasos, invertimos dirección y reiniciamos contador
                                ptz_list[i].goto_preset(103)
                                zoom_list[i] = 1.0
                                sweep_dir_list[i] = 'R' if sweep_dir_list[i] == 'L' else 'L'
                                sweep_step_list[i] = 0

                        # c) seguimos mostrando el frame completo
                        sub_x1_list[i], sub_y1_list[i] = 0, 0
                        sub_x2_list[i], sub_y2_list[i] = w, h


            for i in range(n_cams):
                # Obtenemos el fotograma original de la cámara i-ésima
                frame_orig = current_frames[i]
                if zoom_enabled[i]:
                    # Si el modo es "ajuste completo" (mode_list[i] == 0), centramos el zoom
                    if mode_list[i] == 0:
                        cx = w / 2
                        cy = h / 2
                    else:
                        # En modo recorte de región, centramos en el centro del rectángulo definido
                        cx = (sub_x1_list[i] + sub_x2_list[i]) / 2
                        cy = (sub_y1_list[i] + sub_y2_list[i]) / 2

                    # Factor de zoom actual para esta cámara
                    z = zoom_list[i]
                    # Calculamos el tamaño de la ventana de visualización antes de reescalar
                    w_vent = int(round(w / z))
                    h_vent = int(round(h / z))

                    # Calculamos las coordenadas de la ventana (x0,y0) a (x1,y1)
                    x0v = int(round(cx - w_vent / 2))
                    y0v = int(round(cy - h_vent / 2))
                    x1v = x0v + w_vent
                    y1v = y0v + h_vent

                    # Ajustamos para que la ventana no se salga de los límites del fotograma
                    if x0v < 0:
                        x1v += -x0v; x0v = 0
                    if x1v > w:
                        dif = x1v - w; x0v -= dif; x1v = w
                    if y0v < 0:
                        y1v += -y0v; y0v = 0
                    if y1v > h:
                        dif = y1v - h; y0v -= dif; y1v = h

                    # Recortamos la región de interés y la reescalamos al tamaño original
                    ventanal = frame_orig[y0v:y1v, x0v:x1v]
                    tmp = cv2.resize(ventanal, (w, h))
                else:
                    # Si el zoom está deshabilitado, no hacemos recorte
                    tmp = frame_orig

                # Mostramos el fotograma procesado en la ventana correspondiente
                cv2.imshow(f"WVC210 Cam {i+1}", tmp)
                # Almacenamos el fotograma para procesamiento posterior
                disp_frames[i] = tmp

            # Almacenamos el fotograma para procesamiento posterior
            if n_cams == 1:
                composite = disp_frames[0]
            else:
                # Si hay varias cámaras, las concatenamos horizontalmente
                composite = np.hstack(disp_frames)
            
            # Enviamos la imagen compuesta a la cámara virtual (reordenando canales BGR→RGB)
            cam.send(composite[:, :, ::-1])
            cam.sleep_until_next_frame()
            fc += 1
 
        # Una vez se sale del bucle principal, detenemos todos los controles PTZ

        cv2.destroyAllWindows()
        os._exit(0)


# --- MAIN: parse args, iniciar colas, hilos y GUI ---
def main():
    global args, n_cams, queues, model, ws, w, h, current_frames, disp_frames, movement_sent
    global mode_list, zoom_enabled, multitarget_enabled, ptz_list, zoom_list, camara_activa
    global sub_x1_list, sub_y1_list, sub_x2_list, sub_y2_list
    global last_dir_list, no_det_list, lost_moves_list, sweep_active_list, sweep_dir_list, sweep_step_list
    global root, lbl_multitarget, btn_multitarget, zoom_deadzone_auto

    
    p = argparse.ArgumentParser()
    p.add_argument("--ip",     required=True, action="append",
                   help="IP de la WVC210. Puede repetirse para varias cámaras")
    p.add_argument("--user",   required=True, action="append",
                   help="Usuario de cada WVC210 (en el mismo orden que --ip)")
    p.add_argument("--pass", dest="pwd", required=True, action="append",
                   help="Contraseña de cada WVC210 (en el mismo orden que --ip)")
    p.add_argument("--obs-host", default="localhost")
    p.add_argument("--obs-port", type=int, default=4455)
    p.add_argument("--obs-pass", default="")
    p.add_argument("--service", choices=['twitch','youtube','custom'], required=True)
    p.add_argument("--scene", required=True)
    p.add_argument("--source", required=True,
                   help="Nombre de la fuente OBS para la cámara")
    p.add_argument("--device", default="OBS Virtual Camera")
    p.add_argument("--model", "-m", default="yolov8n.pt")
    p.add_argument("--max-degree", type=int, default=10)
    p.add_argument("--detect-interval", type=int, default=30)
    p.add_argument("--deadzone", type=float, default=0.1)
    p.add_argument("--zoom-step", type=float, default=0.1,
                   help="Paso de zoom incremental para modos manual y automático.")
    p.add_argument("--zoom-far-threshold", type=float, default=0.1)
    p.add_argument("--zoom-near-threshold", type=float, default=0.3)
    p.add_argument("--zoom-max", type=float, default=4.0)
    # Parseamos los argumentos y los almacenamos en 'args'
    args = p.parse_args()

    zoom_deadzone_auto = args.zoom_step

    # 2) Inicializar PTZ, colas de captura RTSP
    n_cams = len(args.ip)
    assert len(args.user) == n_cams and len(args.pwd)  == n_cams, \
           "Debes repetir --ip, --user, --pass  el mismo número de veces."

    ptz_list = []
    for i in range(n_cams):
        ctrl = PTZController(args.ip[i], args.user[i], args.pwd[i])
        ptz_list.append(ctrl)
        ctrl.goto_preset(103)

    queues = [Queue(maxsize=1) for _ in range(n_cams)]
    for i in range(n_cams):
        rtsp = f"rtsp://{args.user[i]}:{args.pwd[i]}@{args.ip[i]}/img/media.sav"
        threading.Thread(
            target=lambda url=rtsp, q=queues[i]: capture_thread(url, q),
            daemon=True
        ).start()

    # Esperar al menos un frame de cada cámara
    for q in queues:
        while q.empty():
            time.sleep(0.01)

    frame0 = queues[0].get()
    h, w = frame0.shape[:2]

    sub_x1_list = [0] * n_cams
    sub_y1_list = [0] * n_cams
    sub_x2_list = [w] * n_cams
    sub_y2_list = [h] * n_cams

    last_dir_list     = [None] * n_cams
    no_det_list       = [0] * n_cams
    sweep_active_list = [False] * n_cams
    sweep_step_list   = [0] * n_cams
    sweep_dir_list    = ['L'] * n_cams
    sweep_max         = 6
    lost_moves_list   = [0] * n_cams
    zoom_list         = [1.0] * n_cams
    mode_list         = [0] * n_cams
    zoom_enabled      = [True] * n_cams
    multitarget_enabled = [False] * n_cams
    camara_activa     = 0
    movement_sent = [False] * n_cams

    ws = configure_obs(
        args.obs_host, args.obs_port, args.obs_pass,
        args.service, args.scene, args.source
    )

    model = YOLO(args.model)
    fc = 0

    current_frames = [None]*n_cams
    current_frames[0] = frame0
    for i in range(1, n_cams):
        current_frames[i] = queues[i].get()

    disp_frames = [None]*n_cams

    
    # ──────────────────────────────────────────────────────────────────────────
    #   Arrancamos el hilo principal de captura/detección y la GUI dentro del mismo with
    # ──────────────────────────────────────────────────────────────────────────
    with pyvirtualcam.Camera(width=w*n_cams, height=h, fps=30) as cam:
        threading.Thread(target=loop_captura, args=(cam,), daemon=True).start()

        global root
        root = tk.Tk()
        root.title("Mando Control")
        root.protocol("WM_DELETE_WINDOW", on_close)

        # Etiqueta cámara activa
        global lbl_camara
        lbl_camara = tk.Label(root, text=f"Cámara activa: {camara_activa+1}/{n_cams}", font=("Arial", 12))
        lbl_camara.grid(row=0, column=0, columnspan=3, pady=5)

        # Etiqueta modo
        global lbl_modo
        lbl_modo = tk.Label(root, text="Modo: 0 (Manual)", font=("Arial", 12))
        lbl_modo.grid(row=1, column=0, columnspan=3, pady=5)

        # Etiqueta zoom estado
        global lbl_zoom_estado
        lbl_zoom_estado = tk.Label(root, text="Zoom: ON", font=("Arial", 12))
        lbl_zoom_estado.grid(row=2, column=0, columnspan=3, pady=5)

        # Botones de movimiento PTZ
        btn_arriba = tk.Button(root, text="↑ Up", width=10, command=mover_arriba)
        btn_arriba.grid(row=4, column=1, padx=5, pady=5)
        add_hover_shortcut(btn_arriba, 'W')   # Al pasar el ratón, mostrará "↑ Up (w)"

        btn_izq = tk.Button(root, text="← Left", width=10, command=mover_izquierda)
        btn_izq.grid(row=5, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_izq, 'A')

        btn_home = tk.Button(root, text="Home", width=10, command=ir_home)
        btn_home.grid(row=5, column=1, padx=5, pady=5)
        add_hover_shortcut(btn_home, 'H')

        btn_der = tk.Button(root, text="Right →", width=10, command=mover_derecha)
        btn_der.grid(row=5, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_der, 'R')

        btn_abajo = tk.Button(root, text="↓ Down", width=10, command=mover_abajo)
        btn_abajo.grid(row=6, column=1, padx=5, pady=5)
        add_hover_shortcut(btn_abajo, 'D')

        # Movimientos diagonales
        btn_ulti = tk.Button(root, text="↖ UL", width=10, command=mover_arriba_izquierda)
        btn_ulti.grid(row=4, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_ulti, '1')

        btn_ulri = tk.Button(root, text="↗ UR", width=10, command=mover_arriba_derecha)
        btn_ulri.grid(row=4, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_ulri, '2')

        btn_dli = tk.Button(root, text="↙ DL", width=10, command=mover_abajo_izquierda)
        btn_dli.grid(row=6, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_dli, '3')

        btn_dri = tk.Button(root, text="↘ DR", width=10, command=mover_abajo_derecha)
        btn_dri.grid(row=6, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_dri, '4')
        


        # Botones cambio de cámara
        btn_prev_cam = tk.Button(root, text="« Cam Ant", width=10, command=anterior_camara)
        btn_prev_cam.grid(row=7, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_prev_cam, 'V')

        btn_next_cam = tk.Button(root, text="Cam Sig »", width=10, command=siguiente_camara)
        btn_next_cam.grid(row=7, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_next_cam, 'C')

        # Botones para modo 0..4
        btn_modo0 = tk.Button(root, text="Modo \nManual", width=10, command=set_modo_manual)
        btn_modo0.grid(row=8, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_modo0, 'M(0)')

        btn_modo1 = tk.Button(root, text="Plano\nGeneral", width=10, command=set_modo_general)
        btn_modo1.grid(row=8, column=1, padx=5, pady=5)
        add_hover_shortcut(btn_modo1, 'M(1)')

        btn_modo2 = tk.Button(root, text="Plano\nCint-Cab", width=10, command=set_modo_cintura)
        btn_modo2.grid(row=8, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_modo2, 'M(2)')

        btn_modo3 = tk.Button(root, text="Plano\nBusto", width=10, command=set_modo_pecho)
        btn_modo3.grid(row=9, column=0, padx=5, pady=5)
        add_hover_shortcut(btn_modo3, 'M(3)')

        btn_modo4 = tk.Button(root, text="Plano\nCabeza", width=10, command=set_modo_cabeza)
        btn_modo4.grid(row=9, column=1, padx=5, pady=5)
        add_hover_shortcut(btn_modo4, 'M(4)')

        # Alternar zoom
        btn_toggle_zoom = tk.Button(root, text="Cambiar\nZoom", width=10, command=toggle_zoom)
        btn_toggle_zoom.grid(row=10, column=0, columnspan=2, padx=5, pady=5)
        add_hover_shortcut(btn_toggle_zoom, 'Z')

        # Zoom manual In/Out en modo 0
        btn_zoom_in = tk.Button(root, text="Zoom +", width=10, command=zoom_in_manual)
        btn_zoom_in.grid(row=10, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_zoom_in, '+')

        btn_zoom_out = tk.Button(root, text="Zoom -", width=10, command=zoom_out_manual)
        btn_zoom_out.grid(row=11, column=2, padx=5, pady=5)
        add_hover_shortcut(btn_zoom_out, '-')

        global manual_buttons
        manual_buttons = [btn_arriba, btn_abajo, btn_izq, btn_der,
            btn_ulti, btn_ulri, btn_dli, btn_dri,
            btn_zoom_in,btn_zoom_out, btn_home]

        lbl_multitarget = tk.Label(root, text="Multi-Target: OFF", font=("Arial",12))
        lbl_multitarget.grid(row=3, column=0, columnspan=4, pady=(5,0))
        
        btn_multitarget = tk.Button(root, text="Multi-Target", width=10, command=toggle_multitarget)
        btn_multitarget.grid(row=11, column=0, columnspan=2, padx=5, pady=5)
        add_hover_shortcut(btn_multitarget, 't')

        # Refresca las etiquetas de la GUI con los últimos valores o estados
        actualizar_labels()
        # Ajusta la habilitación y apariencia de los botones PTZ según el modo activo
        actualizar_estado_botones_ptz()

        # Evita que el usuario cambie el tamaño de la ventana principal
        root.resizable(False, False)
        root.mainloop()
        

if __name__ == '__main__':
    main()
