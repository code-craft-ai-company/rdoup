# RDOUP

**R**emote **d**esktop **o**f **u**nusual **p**ortability: a remote desktop client written in [Loup](https://code-craft.ai),
with a window drawn by Loup UI. It runs on Linux, macOS and Windows, and connects to Linux, macOS and Windows.

| To reach | RDOUP speaks | Type |
|---|---|---|
| Windows, or Linux with xrdp | Remote Desktop (RDP), with TLS and Network Level Authentication | `rdp://alex@office-pc` |
| Linux | VNC (RFB 3.3 to 3.8) | `vnc://10.0.0.7:5901` |
| macOS | VNC with Apple's sign-in, which is what Screen Sharing speaks | `vnc://alex@mac.local` |

What passes between the two computers, besides the screen, the keyboard and the mouse:

| | Remote Desktop | VNC |
|---|---|---|
| Copied text | Yes | Yes |
| Copied pictures | With RDOUP on Linux | No |
| Sound of the remote computer | On Windows and macOS, and in a separate Linux program | No |
| A folder of yours, as a drive on the remote computer | Yes | No |

Everything is Loup: the protocols, TLS, the decompression, the old ciphers that the protocols insist on, and the calls to
the operating system's sockets. There is no C in this repository. The code is meant to be read, too, as an example of
how a real Loup program is put together.

## Build and run

You need Loup 1.36 or later and the source tree of the Loup toolchain next to this repository, as `../loup`, for the
packages `loup.ui` and `loup.crypto`.

Take the source tree from Loup's main branch, of 24 December 2026 (`8778251e`) or later. With an older one RDOUP works,
but long texts leave their place on a screen with small dots, and with the Loup UI of 1.36.1 the memory it uses grows
fast.

On Linux (a Wayland desktop):

```bash
loup build .
```

```bash
./rdoup vnc://10.0.0.7
```

On macOS, build `platforms/macos`; on Windows, `platforms/windows`:

```bash
loup build platforms/macos
```

Loup does not notice when a file outside the folder it builds has changed. When you change the source, build these with
`--no-cache`.

The usual Linux program is silent, because the one with sound needs PipeWire to start. To build that one takes the
development files of PipeWire 1.4 or later:

```bash
loup build platforms/linux-sound
```

The window keeps a list of your computers. *New connection* adds one, a click shows it, and *Connect* signs in; a double
click does too once the password is typed. *Settings* has the colours (light, dark, or like the desktop), the size of a
Windows screen, sound, and the clipboard. An address after the program's name opens that computer without saving it.

![RDOUP's main window](docs/window.png)

RDOUP keeps the list, the settings and the certificates you trust in text files, in `~/.config/rdoup` on Linux. It never
keeps a password.

With a connection, Ctrl+Alt+Home disconnects and Ctrl+Alt+End sends
Ctrl+Alt+Delete. Text copied on one side can be pasted on the other.

To copy files, name a folder to share when you add or edit a Windows connection. The remote computer shows it as a drive called
RDOUP.

On the computer you connect to, turn on:

- Windows (Pro or Enterprise): Settings, System, Remote Desktop.
- macOS: System Settings, General, Sharing, Screen Sharing.
- Linux: a VNC server such as TigerVNC, or xrdp.

## Tests

```bash
LOUPPATH=../loup/source/packages loup test --strict src
```

The tests check the protocol code against published examples (the specifications' own, NIST's) and against data made by
other programs. `src/probe_linux.lphc` is a second program: it connects without a window and saves the remote screen as
a picture, which shows whether a server and RDOUP understand each other.

## Where things are

Read `src/base` first; the rest builds on it.

The program is compiled to machine code, so its modules are `.lphc` files with `@mode(host.native)`. The tests are `.lpscr`
files, because `loup test` runs only those.

| Folder | What it holds |
|---|---|
| `src/base` | What a session is (`session.lphc`), the remote screen, pointer shapes, byte readers and writers, text encodings, compression, PNG pictures, and what a session may ask of this computer |
| `src/vnc` | VNC: the session, the sign-ins, the ZRLE pictures, key names |
| `src/rdp` | Remote Desktop: the session, the opening messages, NTLM and CredSSP, two kinds of compressed pictures, pointer shapes, the clipboard, sound, the shared folder, licences |
| `src/tls` | A client for TLS 1.3 and 1.2, for Remote Desktop |
| `src/legacy` | MD4, MD5, SHA-1, DES and RC4. Broken, and required by the two protocols. Not for anything else |
| `src/link` | Sockets: one module over a table of calls, and a table for each operating system |
| `src/files` | The files of a shared folder, in the same way |
| `src/app` | The window: the list of connections, its pages and its look, the settings, the keyboard, the pointer, the clipboard, the speaker, fitting the remote screen, remembered certificates and licences |
| `src/main_*.lphc` | The program for each operating system |

A session (`base.session.RemoteSession`) never touches the network. It is given the bytes that arrived and asked for the
bytes to send, so that a test can play the server, and `app.connection` can join any session to any link.

## Safety

- **VNC is not encrypted.** Its passwords are weakly protected and the screen is not protected at all. Use it on a
  network you trust, or through an SSH tunnel.
- **Remote Desktop is encrypted.** RDOUP shows a new computer's certificate fingerprint and asks before it sends the
  password; it remembers the answer, and warns when the certificate changes. It refuses Remote Desktop's old encryption.
- **The remote computer may read, change and delete everything in a folder that you share**, and nothing outside it: RDOUP
  follows no link that leads out. Share a folder made for the purpose, and only with a computer you trust.
- RDOUP's cryptography is young and has not been reviewed. Its AES uses tables, so that a program on the same computer
  might learn something from its timing.

## What has been tried

| | |
|---|---|
| RDOUP on Linux | Built, run, and used against the servers below |
| RDOUP on Windows | Built on Linux and used under Wine, against the same servers. Not yet tried on Windows itself |
| RDOUP on macOS | Compiles for Apple silicon. Not yet run |
| VNC | TigerVNC, with and without a password |
| Apple's sign-in | wayvnc, which offers the same one. Not yet tried with a Mac |
| Clipboard | Text both ways with TigerVNC and xrdp, pictures both ways with xrdp. Through xrdp only pictures of up to a megabyte, uncompressed, got across, and that was so with the FreeRDP client as well. VNC itself carries only Western European characters |
| Remote Desktop | xrdp (TLS 1.2 and 1.3), and FreeRDP's shadow server (Network Level Authentication). Not yet tried with Windows |
| Sound | From xrdp, with RDOUP on Linux and under Wine |
| Shared folder | From xrdp, with RDOUP on Linux and under Wine |
| Licences | A small server written for the test, which the FreeRDP client understands too. Not yet tried with a real licence server |

What it cannot do:

- **Show several monitors in several windows.** Loup UI opens one window on Windows and macOS. A VNC server with several
  monitors shows them side by side in that one; Remote Desktop gets one monitor of the window's size.
- **Copy pictures on Windows and macOS.** Loup UI passes on nothing but text there. On Linux, a picture copied on the
  remote computer has to fit in half a megabyte as a PNG file: most screens do, large photographs do not.
- **Copy and paste files.** Use a shared folder instead.
- **Send sound**, such as a microphone's, to the remote computer.

## Licence

RDOUP is under the [MIT licence](LICENSE). The Loup toolchain and its packages, which RDOUP is built with, have a licence of
their own.
