# Privacy policy — Personal Cloud Bridge

_Last updated 2026-12-11._

Personal Cloud Bridge is a personal tool operated by its developer (GitHub user `SebE585`) for the developer's own use only. For questions, open an issue on this repository.

## What the tool can access

With the user's consent, given on Google's sign-in screen, the tool uses the following Google API permissions. This table lists every permission the tool requests and what it is used for.

| Permission (scope) | Used for | Since |
|---|---|---|
| `https://www.googleapis.com/auth/drive.file` | Creating and reading back the encrypted backup files and folders that the tool itself created in the user's Google Drive. It gives no access to any other file in the Drive. | 2026-12-11 |
| `https://www.googleapis.com/auth/photoslibrary.readonly.appcreateddata` | Read-only: listing the albums and media items that the tool itself created in the user's Google Photos library. It gives no access to the user's other photos, videos or albums. | 2026-12-11 |

The tool does not access e-mail, contacts, calendar, or any other Google data, and never reads Google Photos content it did not create itself. If a new permission is ever needed, this table is updated before the permission is requested.

## What is collected, stored and shared

- The tool runs on the user's own computers. Files are encrypted there, with keys that never leave the user's machines, and only then uploaded to the user's own Google Drive.
- The authorization token issued by Google is stored only in a local configuration file on the user's machine.
- **No data, file name, token or usage statistic is sent to the developer or to any third party.** There are no analytics, no advertising and no cookies.
- The developer does not sell, share or transfer Google user data.

## Limited Use

The use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Retention and deletion

Backups stay in the user's Drive until the user deletes them. Access can be revoked at any time at <https://myaccount.google.com/permissions>, and the encrypted files can be deleted directly from Google Drive.

## Changes

This policy is updated when the tool's behavior changes. The date at the top shows the last change.
