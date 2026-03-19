• <b>🤔 All my sources have the "UNREACHABLE" status. What should I do?</b>
<br>
<br>
-> This problem can have several causes:
<br>
<br>
1 - First, check that FFmpeg, which is included in the repository along with FFprobe, is present in the decoder's root directory.
<br>
2 - Make sure the firewall isn't blocking outgoing connections from Python on the host machine.
<br>
3 - If the source is an IP stream, verify that the link is valid using a standard audio player, such as VLC or Foobar2000.
<br>
4 - Check your Python installation. If necessary, try reinstalling it, <b>by making sure to check the "Add Python to PATH" box.</b>

***

• <b>🤔 I hear crackling or brief interruptions in the audio.</b>
<br>
<br>
-> This may indicate that your sound card is having trouble handling the current buffer size.
<br>
<br>
On the main page, in the "Audio Output / Loss & Recovery" section, increase the "Output Buffer (ms)" value and see if the problem goes away. It is recommended to use a value of at least 1000 ms.
<br>
<br>
The problem may also be caused by excessive CPU load that your machine cannot handle. Check your machine's performance.
Also, make sure this problem is not coming from the source itself, especially if it's an IP stream!

***

• <b>🤔 The decoder won't switch to my backup source.</b>
<br>
<br>
-> Make sure the decoder is set to automatic mode and that the backup source status is "READY TO PLAY".
<br>
<br>
If so, check the settings for the silence detection rules in the "Audio Output / Loss & Recovery" section.
<br>
The "Loss Threshold (dB)" value may be too high, and the "Loss Timeout (s)" value may not allow the expected responsiveness.

***

• <b>🤔 The current song title isn't showing up on my IP Stream source.</b>
<br>
<br>
-> Make sure the IP stream you're connected to is sending "Currently Playing" metadata. Not all streams send such information.
<br>
<br>
If you notice that the IP stream is sending this type of metadata and it appears in a standard player, feel free to open an "issue" and include the link to the stream in question, so I can investigate.

***

• <b>🤔 Can I run multiple instances on my machine?</b>
<br>
<br>
-> That's entirely possible if your machine's performance allows it!
<br>
<br>
To do this, make sure to place each instance files in a separate folder. And most importantly, use different HTTP ports to prevent any conflict.

***

• <b>🤔 I can no longer log in to the web interface after three failed attempts.</b>
<br>
<br>
-> This is completely normal.
<br>
It's a security measure that temporarily blocks access to the interface for 90 seconds after three failed login attempts, to prevent unauthorized access.
<br>
<br>
Please wait for 90 seconds, then try logging in again.

***

• <b>🤔 I forgot my account password! What should I do?</b>
<br>
<br>
-> Don't panic. You can find and change your password by opening the config.json file in the decoder's root directory using Notepad.
<br>
<br>
Obviously, this requires access to the host machine. You cannot reset your password remotely through the web interface.

***

• <b>🤔 I'm getting too many alert emails. What should I do?</b>
<br>
<br>
-> In the "SMTP Settings" section, increase the "Interval between alert emails (minutes)" value, which is set to 10 minutes by default.

***

• <b>🤔 What are the hardware requirements for running WestBroadcast Streamer?</b>
<br>
<br>
-> WestBroadcast Streamer should work on almost any machine, as long as you're using Python 3.10 or a newer version.
<br>
The decoder uses very few CPU and RAM resources. Give it a try and see if it works properly!
<br>
<br>
As for the sound card, it goes without saying that a high-quality one is recommended if you want to use the decoder for serious purposes, such as feeding audio to an FM transmitter.

***

If you can't find the answer to your question or problem in this section, [open an "issue" with as much detail as possible, by clicking here.](https://github.com/LucasGallone/WestBroadcast-Streamer/issues)