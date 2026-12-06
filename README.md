# UwU Mic - PC app (Windows)

Receives the phone's microphone and plays it into an audio device. Pair it with the UwU Mic phone app.

## Virtual microphone (automatic)
Apps like Discord and games need a "microphone" device. Windows has no built-in way to make one, so UwU Mic uses the free
VB-Cable driver and sets it up for you the first time you open the app (and again if you press Connect while it is missing):
1. downloads VB-Cable from the official site (vb-audio.com),
2. checks the installer's digital signature (it only continues if it is valid and from VB-Audio),
3. starts the installer with administrator permission (Windows shows its own permission prompt),
4. notices the new device and uses it automatically.
UwU Mic itself shows no questions or buttons for this. Only Windows' own prompts appear: the administrator permission (UAC) and
the driver confirmation (tick "Always trust software from VB-Audio Software" so it never asks again). If CABLE does not show up
afterwards, restart Windows once. The app tries the automatic setup on up to 3 launches; pressing Connect always tries again.
If something goes wrong, the reason is shown at the bottom of the window and every step is written to
`%APPDATA%\\UwUMicClient.log` (Win+R, paste that path). Send that file when asking for help.
VB-Cable is donationware by VB-Audio: please consider supporting them (vb-audio.com/Cable).

**Optional - bundle the driver into your own build (no download):** download the official VB-Cable zip yourself
(vb-audio.com/Cable), save it next to uwumic_client.py as `vbcable.zip`, then build (GitHub Actions and build_exe.bat both pick it
up automatically). Keep that repo private and do not hand the exe to other people unless VB-Audio agrees to it.
The driver itself is not bundled by default because it must be signed by its author and its licence requires an agreement
for redistribution.

## Audio output (automatic)
Windows lists the virtual microphone several times (WASAPI, MME, DirectSound and WDM-KS). UwU Mic tries them best first and
moves on to the next one if one cannot start, and re-reads the device list on every Connect and every retry (a freshly installed
driver can take a little while to show up properly). The log (`%APPDATA%\\UwUMicClient.log`) lists the outputs it found and which
one worked.

## Noise cancellation (RNNoise)
The **Noise cancellation** checkbox (on by default) runs the received voice through RNNoise, a small neural network made to
remove background noise (fans, hiss, room noise, a lot of keyboard clatter) from speech. It runs on the PC, so every phone behaves
the same and the phone stays cool. Tick **Play on speaker (test)** and switch noise cancellation on and off to hear the difference.
It is tuned for voices: it can make music or whistling sound odd, and it will not remove every click while you are talking.
If it cannot start (for example on Windows on ARM), the box unticks itself, the status says why, and your voice keeps working unprocessed.
The GitHub build also tests it inside the finished exe (`UwUMicClient.exe --selftest result.txt`): look at the "Self-test noise
cancellation" step of the build, or download the `selftest-result` file. "RESULT: OK" means it really works in that exe.

## The window
A 90s audio-rack look with two themes: **dark** (cyan / green / coral, glowing LCD displays) and **light** (cream paper with thick
outlines and hard shadows). Switch with LIGHT | DARK in the header; the choice is remembered. Layout: header with the connection
state, recessed LCD displays for the phone's IP and port, a big chamfered Connect / Disconnect button, Noise suppression and Play
on speaker options with a reminder to choose "CABLE Output" as the microphone, a volume fader with a 10-segment peak meter and a
dBFS readout, Mute / Unmute and a changeable Hotkey, and a footer with the status, packets per second and ping (how fast the phone
accepted the connection). It is drawn by the app itself (no extra files), scales with Windows display scaling, and uses
Consolas / Segoe UI / Bahnschrift (Windows 10+), falling back to default fonts if one is missing.

## Windows says it is a virus (false alarm)
Windows Defender often flags new, unsigned programs made with PyInstaller (typical names: "Trojan:Win32/Wacatac.B!ml" or
anything ending in "!ml", which means a guess by machine learning, not a known virus). To keep UwU Mic from being deleted:
1. Windows Security > Virus & threat protection > Protection history: open the entry and choose Actions > Allow on device
   (or Restore). Note the threat name and send it with any question.
2. Windows Security > Virus & threat protection > Manage settings > Exclusions > Add an exclusion > Folder: pick the folder you
   unzipped UwU Mic into.
3. Optional, helps everyone: send the file to Microsoft at https://www.microsoft.com/en-us/wdsi/filesubmission
   (choose "Software developer", say it is a false positive).
To make it look less suspicious the app: registers its hotkey with Windows' RegisterHotKey instead of watching every keystroke,
ships as a folder instead of a self-unpacking single exe, has proper file details, and leaves out unused audio-file code.
A code-signing certificate is the only complete fix; unsigned apps will always get extra scrutiny.
It does two things that scanners watch for: it downloads and starts the VB-Cable installer (with Windows' permission prompt), and
it asks PowerShell to check that installer's signature.

## Resource use
Audio is cheap here: playing the stream costs about 0.13% of one CPU core and the noise-suppression wrapper about 0.15% (the
RNNoise maths itself is extra, a small amount). Most of the work used to be the window redrawing itself, so it now adapts:
60 ms refresh while you talk, 150 ms when idle, once a second when hidden in the tray or minimised (nothing is drawn then), and
the peak meter redraws only its own small area at most 10 times a second. Typical memory is dominated by Python itself
(about 9 MB), numpy (about 15 MB), Tk and the other modules the app needs (about 10 MB more). Switching noise suppression off and
closing the window to the tray gives the lowest use.

## Start-up
The packaged app shows a small "UwU Mic - starting" picture the instant it is launched (before Python has even loaded), builds the
window while it is hidden, and swaps the picture for the finished window (no blank white window). The slow steps (scanning the
Windows audio devices, creating the tray icon, registering the hotkey, loading numpy) run after the window is on screen, and rarely
needed code (the VB-Cable downloader and installer helpers) is only loaded when it is used.
How long each stage took on your PC is written to `%APPDATA%\\UwUMicClient.log`, e.g. "startup: window shown at 1450 ms after
launch". The first launch after downloading or updating can be slower because antivirus software scans the new files; adding the
folder to Defender's exclusions (see the virus section) removes that delay.

## Tray icon
The X button in the title bar hides UwU Mic to the notification area (next to the clock; click the ^ arrow if you do not see it)
and it keeps running, so your microphone stays connected. Left click the tray icon to bring the window back. Right click it for:
Connect, Disconnect, Mute / Unmute and Exit. Exit really quits (the only way to fully close it). Connect from the tray needs an IP
address to be typed in the window already; otherwise it just opens the window. Starting UwU Mic a second time shows a message
instead of opening a second copy. If Windows cannot create the tray icon, the X button simply closes the app as usual.

## Use
1. Phone: open UwU Mic and tap Start. Note the IP and port it shows.
2. PC: open UwUMicClient.exe, type the phone's IP and port, press Connect. There is nothing else to choose.
3. Press Connect. In Discord/OBS/games choose "CABLE Output" as the microphone.
**Everything is automatic:** the app finds the virtual microphone and picks the right audio device by itself (no menus).
In Discord, OBS or a game, choose "CABLE Output" as the microphone.
**Play on speaker (test):** off by default. Tick it to also hear the received voice on your Windows default speakers or
headphones, to check that sound is arriving. Untick to stop. Tip: use headphones, or the phone mic will pick up the speaker and echo.
If you still hear yourself without ticking it, Windows may be monitoring the cable: Sound settings > Recording >
"CABLE Output" > Properties > Listen tab > untick "Listen to this device".

One button connects and disconnects. The bar is the loudness meter and the volume slider in one: the bright fill is how loud the
phone is, the hexagon handle is the volume (0-100%). Mute moves the handle to 0 and empties the meter. A global changeable hotkey
(click the hotkey button, then press the keys you want while the window is open) toggles mute.
If Windows SmartScreen warns about an unknown publisher: More info > Run anyway.

## How to build the EXE

### Option A - GitHub (nothing to install)
1. Create a free account at github.com and a new repository (e.g. "uwumic-pc").
2. Upload everything in this folder, including the `.github` folder, and Commit.
3. Open the **Actions** tab > **Build Windows app** > **Run workflow** (it also runs on every upload).
4. When it turns green, open the run and download the **UwUMicClient-exe** artifact. Unzip it to get UwUMicClient.exe.

### Option B - On your PC
1. Install Python 3.9+ from python.org (tick "Add Python to PATH").
2. Double-click `build_exe.bat`. When it finishes, your program is `dist\UwUMicClient.exe`.

### Run without building an EXE
Double-click `run.bat` (installs the requirements and starts the app).

## Protocol (for reference)
TCP. Server sends "UWUM" + sampleRate (int32 big-endian) + channels (1) + bits (16),
then raw little-endian PCM16 mono.
