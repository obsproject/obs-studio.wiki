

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


