# Personal Cloud Bridge

Personal Cloud Bridge is a **personal set of command-line tools** that lets the developer manage their **own** files and photos in their **own** Google account from their own computers. It is not a public service, is not offered to other people, and has no website, user accounts or mobile app.

The only account that signs in is the developer's own Google account.

## What it does

| Capability | Google permission (scope) | Status |
|---|---|---|
| Copy files to the developer's own Google Drive as an off-site backup, **encrypted on the developer's machine before upload** | `https://www.googleapis.com/auth/drive.file` (only files and folders the tool created itself) | In use |
| Read back the albums the tool itself created in the developer's Google Photos (read-only) | `https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata` (only content the tool created itself) | Being tested |

No other permission is requested today. Any new capability will be added to this table, together with its permission, **before** it is requested.

## Data

The tool runs on the developer's own computers. The developer receives no data from it: nothing is sent to any server operated by the developer. See the [privacy policy](PRIVACY.md) and the [terms of service](TERMS.md).

## Contact

Open an issue on this repository.

_Last updated 2026-12-11._
