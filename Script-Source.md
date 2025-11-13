import obspython as obs
import datetime

# CONFIGURACIÓN
target_time = datetime.datetime(2025, 11, 20, 18, 0, 0)  # Fecha objetivo (año, mes, día, hora, minuto, segundo)
source_name = "CountdownText"  # Nombre de la fuente de texto en OBS

def script_description():
    return "Conteo regresivo dinámico para OBS"

def script_update(settings):
    global source_name
    source_name = obs.obs_data_get_string(settings, "source")

def script_properties():
    props = obs.obs_properties_create()
    obs.obs_properties_add_text(props, "source", "Nombre de la fuente de texto", obs.OBS_TEXT_DEFAULT)
    return props

def script_tick(seconds):
    now = datetime.datetime.now()
    remaining = target_time - now

    if remaining.total_seconds() > 0:
        hours, remainder = divmod(int(remaining.total_seconds()), 3600)
        minutes, seconds = divmod(remainder, 60)
        countdown_text = f"{hours:02d}:{minutes:02d}:{seconds:02d}"
    else:
        countdown_text = "¡Lanzamiento!"

    source = obs.obs_get_source_by_name(source_name)
    if source:
        settings = obs.obs_data_create()
        obs.obs_data_set_string(settings, "text", countdown_text)
        obs.obs_source_update(source, settings)
        obs.obs_data_release(settings)
        obs.obs_source_release(source)