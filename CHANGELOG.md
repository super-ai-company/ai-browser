# Changelog

## 1.4.0 (2026-12-26)

- AI Browser now speaks English: the interface, menus, the aib command, error messages and the guide for agents. It follows your computer, and you can change it in Settings.
- Mac: checking again while an update was ready, then installing it, could bring the old version back. Fixed.
- When a site shows a human check and hides who is logged in, you are told to open the window and click it.
- Reading the receipt of an Ego script that was killed could occasionally fail. Fixed.
- On a very busy computer, an account opened by a program could stay on “Opening” forever. Fixed.

## 1.3.0 (2026-12-26)

- One environment can hold several sites: keep a project's TikTok, X, YouTube and others together, on the same proxy, all staying logged in.
- It can now tell who is logged in on 8 sites instead of 1: TikTok, X, YouTube, Reddit, Pinterest, Quora, Pantip and Facebook. Add any other site by its address.
- The start page has a button for each of your sites.
- When a page is too busy to answer, a click is no longer reported as failed. If it worked, you are told so; if that is unclear, you are told to look first and not click again, so nothing gets sent twice.
- Windows: on a busy computer, a tab you opened yourself could show a site the computer's own time zone. The page now loads only after the time zone of the exit is set.
- Agents are told where a click led and what it downloaded, even when the computer is busy.

## 1.2.1 (2026-12-25)

- Mac: videos on an external drive can now be uploaded. Before, the site only said that the upload failed.
- Leaves by itself after 3 minutes without use and takes no memory; the aib command opens it again. Change the time in Settings.
- Fixed an error when a script asked for help() in the installed program.

## 1.2.0 (2026-12-25)

- Choose a window size for each account: four desktop sizes, or an Android phone.
- Whether you or a program opens an account, it is the same browser and sites see the same.
- Fixed a fault in 1.1.0: in windows you opened yourself, background tasks of web pages did not run, so some sites got stuck.

## 1.1.0 (2026-12-25)

- The time zone and location that sites see now match the exit of the proxy. Before, sites saw the time zone of your computer.
- A new choice for the page language: follow the country of the exit.
- An account now shows what time sites see and which company runs its line.

## 1.0.1 (2026-12-25)

- On Windows, Settings no longer shows a stray error message the first time you open the app after an update.

## 1.0.0 (2026-12-25)

- First public version, for macOS and Windows.
- A separate browser for every account, on one fixed proxy. If the proxy drops, that account stops; it never moves over to your own network.
- Agents and scripts drive an account with one command, including dialogs, uploads and downloads.
- Saves a video as a TikTok draft and reads it back to make sure.
