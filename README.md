# Site inspection

A phone app for building site inspections. Take numbered photos, log cracks and other observations by room, or use Walk and talk to describe each room out loud. It exports a numbered photograph log and an Observations list as plain text to paste into a report, plus a zip of the photos.

Open it in Chrome on Android and choose Install (or Add to Home screen) to use it like an app. It works without signal once it has been opened.

## Where data goes

- Inspections and photos are kept in the browser on the phone only.
- Use my location and address suggestions send the location and typed address to OpenStreetMap's Photon lookup service (photon.komoot.io).
- Write observations with Claude sends the voice notes (rooms, words and photograph numbers, not photos or addresses) to Anthropic, using the Claude API key saved in Settings. It is billed to that key. Without a key, Add as plain notes still works.

## Files

`index.html` is the whole app. `sw.js` keeps it working offline. `manifest.webmanifest` and the icons make it installable.
