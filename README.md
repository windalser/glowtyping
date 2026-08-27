# GlowTyping

**Enjoy typing in two languages.** A lightweight Windows utility that shows your
current keyboard layout as a soft, semi-transparent colored border around the
screen — so you never type in the wrong layout again.

Website & purchase: **[glowtyping.com](https://glowtyping.com)**

> This repository hosts the **official releases, checksums, and issue tracker**.
> It does not contain the source code.

---

## Download & install

1. Go to the [**Releases**](../../releases/latest) page and download
   `GlowTyping.exe`.
2. Put it anywhere you like (e.g. a `GlowTyping` folder of your own) and run it.
   There is no installer — it's a single executable.
3. On first run it creates a `config.toml` next to itself and adds a tray icon.
   That's it.

### "Windows protected your PC" (SmartScreen)

GlowTyping is **not yet code-signed**, so Windows SmartScreen may show a blue
warning the first time you run it. This is normal for small independent apps. If
you'd like to be sure the file is genuine before running it, verify the checksum
below. To run it: click **More info → Run anyway**.

### Verify your download (optional)

Each release lists the **SHA-256** checksum of `GlowTyping.exe`. To check it:

```powershell
Get-FileHash .\GlowTyping.exe -Algorithm SHA256
```

The output must match the checksum on the Releases page. You can also scan the
file yourself on [VirusTotal](https://www.virustotal.com/).

---

## Free trial

The full version works free for **14 days** — no card, no account. After that
you'll need a one-time **$6** key to keep the border running; your settings stay
exactly as they are. Buy a key at [glowtyping.com](https://glowtyping.com).

## Activating your key

After purchase you receive an email with a `license.key` file attached.

1. Save `license.key` in the **same folder** as `GlowTyping.exe`.
2. Restart the app.

Your trial turns into a permanent license. No account, nothing to type in. One
key works on up to **two** of your devices at the same time (say, your desktop
and your laptop). To move the license to a new device, release it on the old one
(tray menu) and activate the new one.

## Start with Windows

After its first run GlowTyping adds itself to your **startup apps**, so the
border is back automatically after every reboot. Don't want that? Untick
**Start with Windows** in the tray menu — GlowTyping will never turn it back on
by itself. You can also see and manage the entry in Task Manager → **Startup
apps**, like any other app; it's a standard per-user setting and needs no admin
rights.

---

## Where GlowTyping keeps its files

Your files live in the **same folder as the executable**:

| File          | What it is                                                        |
|---------------|-------------------------------------------------------------------|
| `GlowTyping.exe` | The app itself.                                                |
| `config.toml` | Your settings (border colors, width, transparency). Created on first run; edit it freely — changes apply live. |
| `license.key` | The key file you drop in after purchase.                          |
| `license.dat` | Created by the app after activation. Records that this device is activated (an anonymous device slot). Safe to keep; deleting it just means the app re-activates on next start. |
| `trial.dat`   | Local trial state (start date). Created during the free trial. |

Beyond the folder, GlowTyping keeps a few small **per-user registry values**: the
standard **Start with Windows** startup entry (manage it in the tray menu or Task
Manager → Startup apps), a marker remembering that startup was already set up
(so your "no" is respected), and a copy of the local trial state. That's the
complete list — nothing else touches the registry, and none of it contains
personal data.

### Uninstalling

First untick **Start with Windows** in the tray menu (otherwise Windows keeps a
harmless leftover startup entry pointing to the deleted file). Then:

- **On the free trial:** just delete the folder.
- **With a paid key:** **deactivate it first** — right-click the tray icon and
  choose **Deactivate this device**. This frees up the device slot on the license
  server, so you can later activate the same key on this PC again or on a different
  one. (One key allows two active devices at a time; deactivating returns a slot to
  the pool.) Then delete the folder.

---

## Configuration

GlowTyping reads a single `config.toml` next to the executable, created on first
run. Open it from the tray menu (**Edit config**) or in any text editor — changes
are applied **live**, with no restart.

```toml
border_width = 12   # border thickness, in pixels
opacity = 160       # transparency: 0 (invisible) … 255 (solid)
poll_ms = 300       # safety poll interval; updates are mainly event-driven

[colors]
uk = "#FFD000"      # Ukrainian layout → yellow border
ru = "#C00000"      # Russian layout → red border
# en = "#0050FF"    # uncomment to also show a border for English
```

- **Thickness & transparency.** `border_width` is the line thickness in pixels;
  `opacity` is `0`–`255` (lower = more see-through).
- **A color per language.** Each key under `[colors]` is a two-letter language
  code (ISO-639); the value is the border color as `#RRGGBB`. The color is chosen
  by the **actual layout**, so two layouts in the same Windows language group (for
  example Ukrainian and Russian) are told apart correctly and get different colors.
- **No border for a language.** Leave a language out of `[colors]`, or set it to
  `"none"`. A popular setup is to give your main language no border and highlight
  only the switch to the other one — e.g. omit `en` and set colors for `uk`/`ru`.

---

## System requirements

- Windows 10 or 11
- Any number of monitors

---

## Privacy

GlowTyping is a keyboard utility, so the most important promise comes first:

> **GlowTyping does not read, record, or transmit what you type.** It is not a
> keylogger, it does not re-encode or auto-switch your input, and it contains
> **no analytics, telemetry, or tracking** of any kind.

All it does is detect *which layout* is currently active (not the keys you press)
and draw a colored border. That detection happens entirely on your machine.

**GlowTyping talks to the internet on exactly two occasions**, and never otherwise:

**1. To activate and periodically validate your license.** It sends to the license
server **only**:

- your **license key**;
- an **anonymous hardware ID** — a random identifier Windows generated when it was
  installed (`MachineGuid`). It is not tied to your name, account, or anything
  personal, and it's only used to count how many devices a key is active on.

**2. When you click “Check for updates…” in the tray menu.** It reads the version
number of the latest public release from GitHub and compares it with your own —
the same public page your browser would open, and nothing is sent about you or
your machine. There is **no automatic or background check**: if you never click
that menu item, GlowTyping never contacts GitHub.

That's the complete list. In particular, GlowTyping does **not** send your
computer's name, your username, your files, your IP-based location, or anything
you type.

A few more details, for full honesty:

- **Offline-friendly.** Once a key is activated, the app keeps working even with
  no internet — forever. The license check never blocks you for being offline; it
  only ever reacts to an explicit "revoked" answer from the server.
- **Your purchase email** is handled by our payment provider,
  [Paddle](https://www.paddle.com/), solely to deliver your key and process
  refunds. GlowTyping itself never sees or stores it.
- **Nothing leaves your device during the trial** — the trial is tracked locally.

---

## Reporting a bug or asking a question

Open an issue on the [**Issues**](../../issues) tab — please include your Windows
version and a short description of what happened.

For anything you'd rather not post publicly — purchase, payment, or activation
problems — email **[support@glowtyping.com](mailto:support@glowtyping.com)**.

## Changelog

See [**Releases**](../../releases) — each release lists what changed.

---

*GlowTyping · Enjoy typing in two languages.*
