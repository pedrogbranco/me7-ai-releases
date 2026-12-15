# ME7 AI downloads

> **ME7 AI is now Motorlogik ME7.** It continues as part of Motorlogik, free map editors for Bosch engine computers: https://motorlogik.pedrobranco.pt. Downloads: https://github.com/pedrogbranco/motorlogik/releases. This repo is archived; the old ME7 AI installers stay here.

Installers for **ME7 AI**: a map editor, live logger, flash reader and diagnostic tool for Bosch ME7.5 engine computers, in one Windows app, with an AI that answers about the map in front of you.

**Product page:** https://me7ai.pedrobranco.pt

Get the installer from [Releases](../../releases).

## Test version: use at your own risk

ME7 AI is still being tested, especially reading the ECU and preparing files to flash. A wrong read or a wrong file can leave a car that won't start or damage an engine.

- Keep a full backup of your ECU, made with a proven tool.
- Try ME7 AI on a bench ECU first.
- Check every file in a second tool before you flash it.

ME7 AI comes with no warranty. You use it, and drive the result, at your own risk.

## Installing

Windows 10 or 11, 64-bit. The installer isn't code-signed yet, so Windows SmartScreen asks once: choose **More info**, then **Run anyway**. Each release lists the installer's SHA-256 so you can check your copy:

```powershell
Get-FileHash .\ME7-AI-Setup-0.1.5.exe -Algorithm SHA256
```

## Bundled tools

ME7 AI ships these free programs unchanged from their official releases:

- **ME7Sum 1.3.2** by nyetlabs, BSD licence. Source: https://github.com/nyetlabs/ME7Sum/tree/v1.3.2
- **me7-logger 0.1.3** (me7info, me7logger) by nyetlabs, GPL-3.0-or-later. Source: https://github.com/nyetlabs/me7-logger/tree/v0.1.3
- **xdfkit 0.1.7** by nyetlabs, LGPL-3.0. Reads XDF, WinOLS KP and CSV, A2L and DAMOS definitions. Source: https://github.com/nyetlabs/xdfkit/tree/v0.1.7

AI answers go through [KADO](https://kado.bound.pt), using your own Google Gemini account.

ME7 AI is not affiliated with Bosch, Audi or Volkswagen.
