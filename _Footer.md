[obs_master_dock.html
.com](https://obsproject.com-- Ready Right Now Live - Glitch & SFX Trigger Script
obs           = obslua
source_name   = ""
hotkey_id     = obs.OBS_INVALID_HOTKEY_ID

-- Description displayed in the OBS Scripting window
function script_description()
    return "Ready Right Now Live - Custom Stream Script\n\nSimultaneously fires the glitch stinger transition and triggers the custom transition sound effect on a single hotkey press."
end

-- Defines the user properties/settings in OBS
function script_properties()
    local props = obs.obs_properties_create()
    
    -- Dropdown to select the Audio SFX Source
    local p = obs.obs_properties_add_list(props, "source", "Audio SFX Source:", obs.OBS_COMBO_TYPE_EDITABLE, obs.OBS_COMBO_FORMAT_STRING)
    local sources = obs.obs_enum_sources()
    if sources ~= nil then
        for _, source in ipairs(sources) do
            local id = obs.obs_source_get_id(source)
            if id == "ffmpeg_source" or id == "vlc_source" then
                local name = obs.obs_source_get_name(source)
                obs.obs_property_list_add_string(p, name, name)
            end
        end
        obs.source_list_release(sources)
    end

    return props
end

-- Called when script settings are changed
function script_update(settings)
    source_name = obs.obs_data_get_string(settings, "source")
end

-- The core action triggered by the hotkey
function trigger_glitch_and_sfx(pressed)
    if not pressed then return end

    -- 1. Trigger the audio sound effect
    local source = obs.obs_get_source_by_name(source_name)
    if source ~= nil then
        obs.obs_source_media_restart(source)
        obs.obs_source_release(source)
    end

    -- 2. Execute the current Stinger transition
    local current_transition = obs.obs_get_navigator_type() -- Gets current scene transition context
    local transition = obs.obs_get_output_source(0) -- Gets current program transition channel
    if transition ~= nil then
        -- Forces OBS to execute the transition immediately
        obs.obs_transition_start(transition, obs.OBS_TRANSITION_MODE_AUTO, 0, nil)
        obs.obs_source_release(transition)
    end
end

-- Registers the hotkey when the script loads
function script_load(settings)
    hotkey_id = obs.obs_hotkey_register_frontend("glitch_trigger_hotkey", "TRIGGER: Ready Right Now Live Glitch & SFX", trigger_glitch_and_sfx)
    local hotkey_array = obs.obs_data_get_array(settings, "glitch_trigger_hotkey_array")
    obs.obs_hotkey_load(hotkey_id, hotkey_array)
    obs.obs_data_array_release(hotkey_array)
end

-- Saves the hotkey data when OBS closes or script unloads
function script_save(settings)
    local hotkey_array = obs.obs_hotkey_save(hotkey_id)
    obs.obs_data_set_array(settings, "glitch_trigger_hotkey_array", hotkey_array)
    obs.obs_data_array_release(hotkey_array)
end