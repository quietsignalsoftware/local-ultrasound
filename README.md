# Local Ultrasound

A music player for the files you already own. Plays from your phone or a network share, casts to Chromecast and UPnP, and never asks for an account.

**Download it from [quietsignalsoftware.com/apps/local-ultrasound](https://quietsignalsoftware.com/apps/local-ultrasound)**, or
from [Releases](https://github.com/quietsignalsoftware/local-ultrasound/releases) here.

## What this repository is

Release binaries only. The source is not published here. This repo exists so the download files
have a permanent address that does not change when the website does.

## Checking what you downloaded

Every release file is listed with its SHA-256 checksum, so you can confirm the file you got is the
file that was published.

| File | SHA-256 |
|---|---|
| `LocalUltrasound-0.7.0-android.apk` | `499207bb524ad92f5b9028ba2a5af0fd5cfbec7a18fa79834fc42b05c9604504` |

On Windows:

```powershell
Get-FileHash .\LocalUltrasound-0.7.0-android.apk -Algorithm SHA256
```

On macOS or Linux:

```sh
shasum -a 256 LocalUltrasound-0.7.0-android.apk
```

## Installing on Android

Android warns that it does not install apps from this source. That is normal for any app that did
not come from the Play Store, and it is not a judgement about this one. Tap Settings, turn on
"Allow from this source", go back, and tap Install.

## Reporting a problem

Open an issue here, or use the form at
[quietsignalsoftware.com/support](https://quietsignalsoftware.com/support). Support is best-effort.

---

Published by Quiet Signal Software. Provided as is, with no warranty of any kind.