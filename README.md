# LE Auto Record

![LE Auto Record setup screen on an OpenPLi receiver: enable, save every watched programme, movie folder, EPG file splitting, 10-minute minimum, cleanup and free-space limits (lab render from the plugin's skin and defaults)](assets/le-auto-record-setup.png)

> **About the screenshots:** they were made in a lab from the plugin's own skin and default settings, with placeholder programme names, because a picture from the receiver would show a broadcaster's programme. The plugin itself is fully working and was tested on a real receiver, a VU+ Duo4K SE with OpenPLi 9.2.

LE Auto Record is a plugin for satellite and cable receivers running OpenPLi (Enigma2). It keeps what you watch: every programme you watch for at least 10 minutes is saved as a normal recording in the movie folder, one file per programme, without setting a timer. Change your mind after the film ends and it is still there, on the receiver's disk or on a NAS.

## Tech stack

| Layer | Technologies |
|---|---|
| Receiver platform | Enigma2 on OpenPLi, with its configuration and on-screen list screens |
| Plugin | Python, using the receiver's timeshift buffer, EPG and timers |
| Recording and storage | MPEG transport stream files, local disk or CIFS network share |

## Keep what you watch

![An evening of TV: News watched 30 minutes is kept, a 3-minute zap is dropped, a film and a documentary each become their own file at the EPG change (illustration with placeholder names)](assets/le-auto-record-evening.png)

The plugin builds on the receiver's timeshift buffer. While you watch, the buffer holds the programme; when the programme has been watched for at least the configured number of minutes (default 10) it is saved as a normal `.ts` recording with its programme information instead of being discarded when you change channel. Shorter stops are ignored, so zapping through channels leaves nothing behind. Two switches control it: Enable auto-record, and Save every watched programme.

## Split by programme

With the EPG splitting option on (the default), a new file starts when the programme changes, so an evening of viewing becomes one recording per programme instead of a single long file. The setting "Seconds before EPG end to rotate file" decides how early the next file is prepared, from 5 to 300 seconds (default 15). If the buffer restarts right at a programme boundary, the plugin waits for the guide to roll over and then arms for the new programme.

## Choose the destination

A folder selector sets where saved movies go, covering local disks and network folders. A watchdog writes a small test file into the movie folder and, if the folder is no longer writable, finds the mount in the receiver's mount list and remounts the share, so a NAS that dropped does not silently stop saving. The plugin also stops the receiver's automount from creating an extra `movie` subfolder at the root of a mounted share.

## Keep the disk under control

Cleanup is configured in the same screen: a cleanup check that runs every 15 minutes to 8 hours (off by default), deletion of leftover buffer files after a number of hours (0 keeps them), and a free-space limit in megabytes below which saving stops (0 turns the check off). These settings keep the buffer and the saved material from filling the disk unnoticed.

## Set up on the receiver

The setup screen follows the receiver's normal remote control: green or OK saves, red or Exit cancels, and yellow opens the About view. It is written for OpenPLi receivers; the documented tested setup is OpenPLi 9.2 on a VU+ Duo4K SE, and the destination must have free space and stay available.

---

Project repository: [le-auto-record](https://github.com/logicencoder/le-auto-record)

See [REPOS.md](REPOS.md) for the project links.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
