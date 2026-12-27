# LE Auto Record

![LE Auto Record setup screen on an OpenPLi receiver: enable, save every watched programme, movie folder, EPG file splitting, 10-minute minimum, cleanup and free-space limits (lab render from the plugin's skin and defaults)](assets/le-auto-record-setup.png)

LE Auto Record is a plugin for satellite and cable receivers running OpenPLi (Enigma2). It keeps what you watch. Every programme you watch for at least 10 minutes is saved as a normal recording in the movie folder, one file per programme, and you don't set any timer. When the film ends and you decide you want to keep it, it is already there, on the disk of the receiver or on a NAS.

> **About the screenshots:** they come from a lab, with invented programme names. The plugin itself is fully working and was tested on a real receiver, a VU+ Duo4K SE with OpenPLi 9.2.

## Tech stack

| Layer | Technologies |
|---|---|
| Receiver platform | Enigma2 on OpenPLi, with its configuration and on-screen list screens |
| Plugin | Python, using the receiver's timeshift buffer, EPG and timers |
| Recording and storage | MPEG transport stream files, local disk or CIFS network share |

## Automatic recording

![An evening of TV: News watched 30 minutes is kept, a 3-minute zap is dropped, a film and a documentary each become their own file at the EPG change (illustration with placeholder names)](assets/le-auto-record-evening.png)

The receiver already keeps the channel you watch in its timeshift buffer, and normally throws it away when you change the channel. The plugin saves it instead. Once you have watched a programme for the number of minutes you set (default 10), it becomes a normal `.ts` recording with its programme information.

Zapping leaves nothing behind, because shorter stops are ignored. Two switches control it: Enable auto-record, and Save every watched programme.

## One file per programme

You sit down at eight and get up at midnight. That should not be one four-hour file, so with the EPG splitting option on (the default) a new file starts when the programme changes, and you have one recording per programme.

"Seconds before EPG end to rotate file" says how early the next file is prepared, from 5 to 300 seconds (default 15). When the buffer restarts right on the border between two programmes, the plugin waits until the guide moves on and then gets ready for the new one.

## Where recordings are saved

In the folder selector you choose where the movies go, a local disk or a folder on the network.

A network share can drop, and you would find out only when the film is missing. So the plugin keeps checking that it can really save there, and when it can't, it connects the share again. The plugin also stops the automount of the receiver from making an extra `movie` subfolder at the root of a mounted share.

## Disk space

When everything you watch is saved, the disk fills up. Cleanup is in the same screen: how often it checks, from 15 minutes to 8 hours (off by default), after how many hours the leftover buffer files are deleted (0 keeps them), and how many megabytes have to stay free. Below that limit saving stops, and 0 turns the check off.

## Setup on the receiver

You set it up with the remote control like anything else on the receiver: green or OK saves, red or Exit cancels, yellow opens the About view. It is written for OpenPLi receivers, and the tested setup is OpenPLi 9.2 on a VU+ Duo4K SE. The destination needs free space and has to stay available.

---

Project repository: [le-auto-record](https://github.com/logicencoder/le-auto-record)

See [REPOS.md](REPOS.md) for the project links.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
