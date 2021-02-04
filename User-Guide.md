## Contents

## Dashboard Overview
Congratulations on being selected as a restreamer! Your job consists of managing the ins and outs of the stream, maintaining the best quality possible and fixing issues if they arise. Your duties include choosing the appropriate layout for the game/runner, resetting the timer, changing the active game, setting the audio levels, and monitoring the stream. If you come across any bugs or issues with the dashboard itself (not the stream!), please let your marathon organizers know, and if they can't solve the problem, open an issue in the [issue tracker](https://github.com/nicnacnic/Restreamer-Dashboard/issues).

Please note that this is only a general overview of the dashboard, your marathon might have different procedures than what's listed here. Please check with your organizers, most likely they have a document complimenting this guide on their specific procedures.

### Scenes
This is where the magic happens! Here, you'll be able to control what appears on the stream, such as the layout, active run, timer, and more!

![](https://github.com/nicnacnic/restreamer-dashboard/blob/main/images/user-guide/scenes-overview.png)
- ```OBS Preview```: A preview of the OBS preview window. This is NOT LIVE, therefore you can adjust the scene without the viewer noticing.
- ```OBS Program```: A preview of the OBS program window. This is what the viewer is currently seeing.
- ```Stream Status```: Displays the status of the stream. Green means the steam is live, white means the stream is offline.
- ```Recording Status```: Displays the status of the recording. Red means that OBS is recording, white means that OBS is not recording.
- ```Transition```: Press to transition between the preview and program windows.
- ```Cut```: Press to cut between the preview and program windows.
- ```Emergency Transition```: Start and Emergency Transition. View the [Emergency Transition] section for more information.
- ```Auto Record```: Displays the status of Auto Record. View the [Auto Record] section for more information.
- ```Layouts```: A collection of available layouts. Press any button to change the layout in the preview window.
- ```Custom Layouts```: A collection of custom layouts, defined by your marathon organizers. Works the same as the normal layouts.
- ```Twitch Name/RTMP Stream Key```: Enter the runner's Twitch name or RTMP stream key here, and select the quality (Twitch only). Hidden are the apply and reload buttons.
- ```Twitch Control```: This controls what shows up on Twitch for the current stream name and game.
- ```Timer Control```: This controls the timer on the layout. View the [Timer Control] section for more information.
- ```Run Control```: This controls the active run on the layout. View the [Run Control] section for more information.

### Audio
From here you'll be able to control the audio levels of individual sources. Due to a limitation, live feed of the audio meter is not available, so you'll need to use the Twitch feed.

![](https://github.com/nicnacnic/restreamer-dashboard/blob/main/images/user-guide/audio-overview.png)
- ```OBS Preview```: A preview of the OBS preview window. This is NOT LIVE, therefore you can adjust the scene without the viewer noticing.
- ```OBS Program```: A preview of the OBS program window. This is what the viewer is currently seeing.
- ```Audio Mixer```: This is where you can control audio levels on a per-source basis. Use the slider to adjust volume, and use the mute buttons below to toggle muting.

### Monitoring
This is where you'll be spending most of your time waiting for the next run to set up. Sit back, relax, and chill with the Twitch feed, including the live chat (if enabled). 

![](https://github.com/nicnacnic/restreamer-dashboard/blob/main/images/user-guide/monitoring-overview.png)
- ```OBS Preview```: A preview of the OBS preview window. This is NOT LIVE, therefore you can adjust the scene without the viewer noticing.
- ```OBS Program```: A preview of the OBS program window. This is what the viewer is currently seeing.
- ```Twitch Feed```: If enabled, this displays a live Twitch feed of the marathon.
- ```Twitch Chat```: If enabled, this displays the live Twitch chat of the marathon. To be able to chat, you must be logged into Twitch.
- ```Bitrate Graph```: This shows the bitrate over the last minute.
- ```OBS Stats```: This shows the same information as the OBS stats window.

## Features
The dashboard provides a lot of features to make managing the stream a lot easier. For more information, contact your marathon organizers.

### Emergency Transition
If there's ever a problem with a runner live-on-the-air, and you need to switch back to intermission, this is the button to press. It will automatically switch to intermission and transition the scene, without you having to do it manually. It will also continue the recording if Auto Record is active.

### Auto Record

### Timer Control

### Run Control
## Setting Up A Run

## Troubleshooting