# Discord token manager

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6)

A desktop manager for Discord account tokens. Import lists in whatever shape
they arrive, keep them in groups, check which ones are still alive through
their proxies, and open an account in Chrome when you need the real client.
Local JSON storage, logs with masked secrets, no cloud anything.

I had tokens spread across seperate txt files and three different checkers.
This put them in one place.

![screenshot](img/accounts.png)

## Organising

- Import understands token, email:password:token, token:proxy and a few more
  shapes, with dedup and a dry run report before anything is stored
- Groups, tags and a scope filter; the table shows masked tokens and status
  chips instead of raw credentials
- The account card keeps email and password editable, shows task history and
  tails the log for that account
- Tokens and proxy credentials are masked at write time, so the app log and
  any trace you copy out never contain raw secrets
- Storage is plain JSON under `%AppData%\ProfileDesk`; export writes the
  selected accounts back out

## Validating

A check hits users/@me through the account's proxy and maps the answer to a
status. fetch_stats adds guilds, sendable channels and friends. Checks run
over a selection or the whole list on a worker pool, results persist.

Proxies are manual per account or drawn from a pool, HTTP and SOCKS5. Pool
lines get synthesized sticky sessions so a rotating residential provider keeps
one exit IP across runs; three consecutive failures mark a line dead.

## Chrome browsing

Open in Chrome unpacks the account's profile zip, relays the authenticated
proxy through GOST, injects the token over CDP and watches for rotation: if
Discord issues a new token during the session, ProfileDesk stores it back. One
session at a time, profiles are archives and two browsers on one archive end
badly.

## Tasks

Worker pool over a selection, live trace, retry for failed runs. The send
action posts to the channels an account can write in: it computes effective
permissions from roles and category overwrites, shuffles channels, waits
random delays, backs off on 429 and aborts on captcha. Texts come from your
message or from template pools with a shuffled bag draw. A daily cap per
account and a cooldown between send runs are optional; natural mode reads the
channel and shows typing before posting.

## Warnings

> Always go through a private proxy per account. Shared exit IPs and public
> proxy lists are how accounts get deauthorized.
>
> Captcha in any answer means the account is flagged. Stop there, retries
> finish it.
>
> Sends touch every guild the account is in unless you set a guild filter.
> Scope the runs, especially on fresh accounts.

## Install

Self-contained zips on the Releases page, unpack and run `ProfileDesk.exe`.

From source:

    dotnet build src/ProfileDesk.sln
    src\ProfileDesk.App\bin\Debug\net8.0-windows\ProfileDesk.exe

Windows 10/11 x64. .NET 8 when building. Chrome and GOST are optional, only
for browsing.

## First run

1. Settings tab: chrome.exe and gost.exe paths (Detect helps with Chrome)
2. Proxies tab: add lines, one per proxy
3. Accounts tab: Import, paste, Analyze, Import
4. Select and Check; double click a row for the account card

## Known issues

- A token rotated by a manual login elsewhere shows as Invalid until you
  update it, the app only catches rotations in its own sessions
- Residential gateways intermittently answer CONNECT with 400, the client
  retries three times before giving up on a run
- Natural mode adds a second or two per send, that is the point of it

## License

MIT
