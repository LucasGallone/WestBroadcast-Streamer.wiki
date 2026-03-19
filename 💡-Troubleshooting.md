• <b>🤔 All my sources have the “UNREACHABLE" status. What should I do?</b>
<br>
<br>
-> This problem can have several causes:
<br>
<br>
1 - First, check that FFmpeg, which is included in the repository along with FFprobe, is present in the decoder's root directory.
<br>
2 - Make sure your firewall isn't blocking outgoing connections from Python.
<br>
3 - If the source is an IP stream, verify that the link is valid using a standard audio player, such as VLC or Foobar2000.
<br>
<br>
• <b>🤔 I hear crackling or brief interruptions in the audio.</b>
<br>
<br>
-> This may indicate that your sound card is having trouble handling the current buffer size.
<br>
<br>
On the main page, in the "Audio Output / Loss & Recovery" section, increase the "Output Buffer (ms)" value and see if the problem goes away.
<br>
It is recommended to use a value of at least 1000 ms.
<br>
<br>
• <b>🤔 The current song title isn't showing up on my IP Stream source.</b>
<br>
<br>
-> Make sure the IP stream you're connected to is sending "Currently Playing" metadata. Not all streams send this type of data.
<br>
<br>
If you notice that the IP stream is sending this type of metadata and it appears in a standard player, feel free to open an "issue" and include the link to the stream in question, so I can investigate.
<br>
<br>
• <b>🤔 I can no longer log in to the web interface after three failed attempts.</b>
<br>
<br>
-> This is completely normal.
<br>
It's a security measure that temporarily blocks access to the interface for 90 seconds after three failed login attempts, to prevent unauthorized access.
<br>
<br>
Please wait for 90 seconds, then try logging in again.
<br>
<br>
• <b>🤔 I forgot my account password! What should I do?</b>
<br>
<br>
-> Don't panic. You can find and change your password by opening the config.json file in the root directory of your decoding using Notepad.
<br>
Obviously, this requires access to the host machine. You cannot reset your password through the interface.
<br>
<br>
• <b>🤔 What are the hardware requirements for running WestBroadcast Streamer?</b>
<br>
<br>
-> WestBroadcast Streamer should work on almost any computer, as long as you're using Python 3.10 or a newer version.
<br>
The decoder uses very few CPU and RAM resources. Give it a try and see if it works properly!
<br>
<br>
As for the sound card, it goes without saying that a high-quality one is recommended if you want to use the decoder for professional purposes, such as feeding audio to an FM transmitter.