# Speaker Selection Setup Guide

This guide explains how to set up the dynamic speaker selection feature for the Music Assistant Lovelace UI.

## Overview

The speaker selection feature allows you to:
- Dynamically discover all Music Assistant players and groups
- Select multiple speakers to play audio simultaneously
- Remember your speaker selections between sessions
- Use a beautiful liquid glass styled popup interface

## Required Home Assistant Helpers

You need to create the following helpers in Home Assistant. Go to **Settings → Devices & Services → Helpers** and create:

### 1. Speaker Popup Control
- **Type:** Toggle (input_boolean)
- **Name:** `MA Speaker Popup`
- **Entity ID:** `input_boolean.ma_speaker_popup`
- **Purpose:** Controls the visibility of the speaker selection popup

### 2. Default Player
- **Type:** Text (input_text)
- **Name:** `MA Default Player`
- **Entity ID:** `input_text.ma_default_player`
- **Max length:** 255
- **Purpose:** Stores the default/primary player entity ID (e.g., `media_player.squeeze_rxstereo`)
- **Initial value:** Set this to your preferred default player (e.g., `media_player.squeeze_rxstereo`)

### 3. Selected Players
- **Type:** Text (input_text)
- **Name:** `MA Selected Players`
- **Entity ID:** `input_text.ma_selected_players`
- **Max length:** 1000
- **Purpose:** Stores comma-separated list of currently selected player entity IDs
- **Initial value:** Leave empty or set to your default player

## Required Custom Lovelace Cards

Make sure you have these custom cards installed via HACS:

### New Requirements:
- **Auto-entities** - https://github.com/thomasloven/lovelace-auto-entities
- **Card-mod** - https://github.com/thomasloven/lovelace-card-mod
- **Button-card** - https://github.com/custom-cards/button-card
- **Mod-card** - Included with card-mod

### Existing Requirements (already in original setup):
- Mini-Media-Player
- Lovelace-hui-element
- Lovelace Mushroom Cards
- My-Slider-v2
- Lovelace-State-Switch
- Lovelace-Layout-Card
- Kiosk-Mode

## Required Script

Create a new script in Home Assistant:

1. Go to **Settings → Automations & Scenes → Scripts**
2. Click **+ Add Script**
3. Switch to **YAML mode** (three dots menu → Edit in YAML)
4. Paste the contents from `Script-MA_Speaker_Toggle.yaml`
5. Save with the name **Music Assistant - Toggle Speaker Selection**

## How It Works

### Speaker Selection Flow:

1. **Click the speaker icon** (🔊) at the bottom of the UI to open the popup
2. **Auto-discovery**: The popup automatically discovers all Music Assistant players and groups
3. **Select speakers**: Tap any speaker card to select/deselect it for playback
4. **Multiple selection**: You can select multiple speakers - they will form a group
5. **Close popup**: Click the "Close" button or click outside the popup
6. **Persistence**: Your selections are remembered in `input_text.ma_selected_players`

### Dynamic Player Detection:

The UI uses the `auto-entities` card to automatically detect all Music Assistant media players. It filters by:
- **Domain:** `media_player`
- **Integration:** `mass` (Music Assistant integration)

This means:
- New speakers are automatically discovered
- No need to manually configure each speaker
- Groups are automatically included
- Works universally across different Music Assistant setups

### Liquid Glass Styling:

The popup features a modern "liquid glass" effect with:
- Semi-transparent background with blur
- Glassmorphism design
- Smooth backdrop filters
- Elegant borders and shadows

## Button Locations

The new **Speaker Selector button** (🔊) is positioned:
- **Bottom area** of the UI
- **Left of the power button**
- **Animated** - slides with the menu like other controls
- **Hidden** when media player is off

## Customization

### Change Primary/Default Player:

The main UI controls a primary player (currently set to `media_player.squeeze_rxstereo`). You can change this in two ways:

#### Option 1: Quick Find & Replace (Recommended)
1. Open the **Music-Assistant-Lovelace-UI - Complex CSS.yaml** file
2. Use find & replace to change all instances of:
   - **Find:** `media_player.squeeze_rxstereo`
   - **Replace:** `media_player.YOUR_PLAYER_NAME`
3. Save the file

#### Option 2: Set Default Helper
1. Go to **Developer Tools → States**
2. Find `input_text.ma_default_player`
3. Set state to your preferred player entity ID
4. Note: This controls which player is the "primary" for the speaker selection feature

### Understanding Primary vs. Multi-Select:

- **Primary Player:** The main player that the UI controls (album art, track info, play/pause, etc.)
- **Multi-Select:** Additional speakers that receive the same audio via the speaker selection popup
- The speaker popup allows you to ADD speakers to the playback without changing the primary UI

### Change Popup Size:

Edit line 1273 in the Complex CSS file:
```yaml
width: 600px  # Change this value
max-height: 600px  # Change this value
```

### Change Popup Position:

The popup is centered by default. To change position, edit lines 1270-1272:
```yaml
top: 50%  # Vertical position
left: 50%  # Horizontal position
transform: translate(-50%, -50%)  # Centers the popup
```

## Troubleshooting

### Popup doesn't open:
- Verify `input_boolean.ma_speaker_popup` helper exists
- Check that the speaker icon button is visible
- Ensure media player is turned on

### No speakers shown in popup:
- Verify Music Assistant integration is installed
- Check that Music Assistant players are available
- Verify `auto-entities` card is installed
- Check integration filter (line 1209): may need to adjust `integration: mass`

### Speakers don't toggle:
- Verify the script `script.ma_toggle_speaker` exists
- Check helper `input_text.ma_selected_players` exists
- Review Home Assistant logs for errors

### Visual issues:
- Ensure `card-mod` is installed and up to date
- Clear browser cache
- Try different browser
- Check for JavaScript errors in browser console

## Next Steps

After setup:
1. Test the speaker selector button
2. Verify auto-discovery finds your players
3. Test selecting multiple speakers
4. Confirm selections persist after refresh
5. Customize popup styling if desired

## Future Enhancements

Planned improvements:
- Visual checkboxes showing selection state
- Speaker group creation from UI
- Volume control per speaker in popup
- Drag-and-drop speaker ordering
- Favorite speaker presets
