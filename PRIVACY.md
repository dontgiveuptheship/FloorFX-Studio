# Floor FX — Privacy

Floor FX is a free overlay that runs on your own computer. It does not have accounts, ads,
analytics or a server, and it never sends your game data to the developer or anyone else on its own.

## What it uses and why
- **Game data from Pureplay** (players' names, holes, scores, shots, lies, putts), received through
  the Pureplay Accessory API **only after you approve Floor FX in Pureplay's pairing prompt**.
  It's used only to draw the floor effects, putt reads, sounds and lights you turned on.
- **Your settings** (layout, colors, sounds, logos, walkout songs, light setup) — saved in
  `settings.js` in your Floor FX folder and in the browser's local storage on your computer.
- **Pureplay pairing token** — kept in local storage on your computer so you don't have to approve
  Floor FX every time. It is never written to logs.

## Where it goes
- **Stays on your computer / home network.** The Remote and the Lights bridge talk to Floor FX
  only on your own network (through OBS's WebSocket server and the small lights program).
- **Problem log** (Studio → Problem log): if you turn it on, recent game events are saved to the
  `logs` folder on your computer (the newest 20 are kept). Pairing tokens are removed and, by
  default, player names are replaced. A log leaves your computer **only if you choose** to email it,
  and you can read it first. Emailed logs are used only to fix bugs and are deleted on request.
- **Game picture**: if you turn it on, OBS shows your own screen capture on your floor. Floor FX does
  not record or save it.

## Your choices
- Turn any feature off in Floor FX Studio. Delete `settings.js`, the `logs` folder and your
  browser's site data to remove everything Floor FX stored.
- Remove Floor FX's access at any time in Pureplay's app settings.
- Questions or deletion requests: jgrund@pm.me

Floor FX works with Pureplay but isn't made, approved or endorsed by Pureplay Golf.
