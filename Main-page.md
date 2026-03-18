From the main page, you can monitor the various sources and the audio output in real time.
<br>
This is also where you can configure the main settings.

## Sources monitoring and VU meters
![sources-vu-meters](https://github.com/user-attachments/assets/118472dd-c52a-435d-80cb-f588161212c6)
<br>
<br>
This part of the interface allows you to monitor your various sources in real time, including their format, audio bitrate, status, and audio levels in dB.
<br>
You can also monitor the audio output.
<br>
<br>
By default, the decoder operates in “Automatic” mode, which means that if there is an issue with the Main Source, it will switch to Backup Source 1.
<br>
If Backup Source 1 is also affected by a problem, it will switch to Backup Source 2.
<br>
<br>
You can force playback of a specific source by clicking the "Force Source" button below the VU meter for that source.
<br>
<br>
The white bars on the VU meters (disabled by default) are indicators that show the maximum dB level reached by the source. 
## Now Playing bar
![np-bar](https://github.com/user-attachments/assets/a0d26f39-08a4-49f8-bfc0-59c2ec3bba33)
<br>
<br>
The "Now Playing" bar displays the currently playing stream or the type of source being played (if the selected type is not "IP Stream").
<br>
The name of the currently playing song is displayed in parentheses, if it is included in the IP stream's metadata.
## Sources configuration
![sources-config](https://github.com/user-attachments/assets/cedde782-0b6c-4e92-a46a-e7f239add392)
<br>
<br>
This is where you can configure the main source as well as the two backup sources.
<br>
<br>
| Option | Description |
| --- | --- |
| `Type` | Allows you to choose whether to configure the source as an IP stream, an RTP stream, an audio device input, a local file (backup loop stored on the host computer), a file located in the "Backup Audio Files" directory, or a test tone. <br> <br> Depending on your choice, you will be asked to provide information specific to the source type. |
| `Input Gain (dB)` | Allows you to decrease or increase the audio gain (in decibels) of your source. <br> This is useful if you feel that the source volume is too loud or too soft. |
| `Buffer Size (KB)` | Allows you to specify a buffer size in kilobytes. In general, the default value (1024) works just fine. <br> Only change this value if you know what you're doing. |
| `Export "Currently Playing" info to text file` | `Available only when "IP Stream" type is selected.` <br> <br> Exports the "Currently Playing" information from the IP stream metadata, if available, as a text file on the host machine. |
| `Export Path` | `Appears only when the "Currently Playing" export feature is enabled.` <br> <br> Allows you to specify the path where you want to save the text file containing the current song title. <br> (Example: D:\streamer-main.txt)
| `Export only when played` | `Appears only when the "Currently Playing" export feature is enabled.` <br> <br> Enable text file generation only if the source is currently playing. <br> This is useful if you want to use the same path for all sources.
| `Normalize letters with accents` | `Appears only when the "Currently Playing" export feature is enabled.` <br> <br> Replaces accented letters with unaccented letters. <br> This is useful if you want to use the text file in a software that does not support accented letters. |
| `Convert all letters to uppercase` | `Appears only when the "Currently Playing" export feature is enabled.` <br> <br> Replaces all lowercase letters with uppercase letters. |
| `Send email alerts when...` | Enables the sending of alert emails if an anomaly is detected on the specified source. <br> For this option to work, you must have configured the sending account and the list of recipients in "SMTP Settings". <br> <br> `This source is silent` -> When this box is checked, an alert email will be sent as soon as the source is detected as silent, based on your silence detector settings. <br> <br> `This source is unreachable` -> When this box is checked, an alert email will be sent as soon as the source becomes unreachable (due to a streaming server outage for example). |
## Audio Output / Loss & Recovery
![audio-out](https://github.com/user-attachments/assets/948ebb71-42ff-47c5-854c-63d6d56c2c99)
<br>
<br>
This section allows you to configure the audio output, gain, and buffer.
<br>
It also lets you adjust the silence detection thresholds, as well as the recovery thresholds used to determine when a silent source is functional again.