# RDOUP

**R**emote **d**esktop **o**f **u**nusual **p**ortability: a remote desktop client written in [Loup](https://code-craft.ai),
with a window drawn by Loup UI. It runs on Linux, macOS and Windows, and connects to Linux, macOS and Windows.

| To reach | RDOUP speaks | Type |
|---|---|---|
| Windows, or Linux with xrdp | Remote Desktop (RDP), with TLS and Network Level Authentication | `rdp://alex@office-pc` |
| Linux | VNC (RFB 3.3 to 3.8) | `vnc://10.0.0.7:5901` |
| macOS | VNC with Apple's sign-in, which is what Screen Sharing speaks | `vnc://alex@mac.local` |

Everything is Loup: the protocols, TLS, the decompression, the old ciphers that the protocols insist on, and the calls to
the operating system's sockets. There is no C in this repository. The code is meant to be read, too, as an example of
how a real Loup program is put together.

## Build and run

You need Loup 1.36 or later and the source tree of the Loup toolchain next to this repository, as `../loup`, for the
packages `loup.ui` and `loup.crypto`.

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

The address is optional; the window asks for it. With a connection, Ctrl+Alt+Home disconnects and Ctrl+Alt+End sends
Ctrl+Alt+Delete. Text copied on one side can be pasted on the other.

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

| Folder | What it holds |
|---|---|
| `src/base` | What a session is (`session.loup`), the remote screen, pointer shapes, byte readers and writers, text encodings, Inflate |
| `src/vnc` | VNC: the session, the sign-ins, the ZRLE pictures, key names |
| `src/rdp` | Remote Desktop: the session, the opening messages, NTLM and CredSSP, two kinds of compressed pictures, pointer shapes, the clipboard |
| `src/tls` | A client for TLS 1.3 and 1.2, for Remote Desktop |
| `src/legacy` | MD4, MD5, DES and RC4. Broken, and required by the two protocols. Not for anything else |
| `src/link` | Sockets: one module over a table of calls, and a table for each operating system |
| `src/app` | The window: the form, the keyboard, the pointer, the clipboard, fitting the remote screen, remembered certificates |
| `src/main_*.lphc` | The program for each operating system |

A session (`base.session.RemoteSession`) never touches the network. It is given the bytes that arrived and asked for the
bytes to send, so that a test can play the server, and `app.connection` can join any session to any link.

## Safety

- **VNC is not encrypted.** Its passwords are weakly protected and the screen is not protected at all. Use it on a
  network you trust, or through an SSH tunnel.
- **Remote Desktop is encrypted.** RDOUP shows a new computer's certificate fingerprint and asks before it sends the
  password; it remembers the answer, and warns when the certificate changes. It refuses Remote Desktop's old encryption.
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
| Clipboard text | Both ways with TigerVNC and xrdp. VNC itself carries only Western European characters |
| Remote Desktop | xrdp (TLS), and FreeRDP's shadow server (Network Level Authentication). Not yet tried with Windows |

Not there yet: sound, copying files and pictures, several monitors,
and Remote Desktop licences (a Windows server with the Remote Desktop Services role may ask for one).

## Licence

RDOUP is under the [MIT licence](LICENSE). The Loup toolchain and its packages, which RDOUP is built with, have a licence of
their own.
