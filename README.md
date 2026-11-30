# Photon Bridge

**Data through light.** An experimental screen-to-camera optical modem developed by **Mare Nubius Inc.**

Target: 8 Mbps useful throughput (not yet demonstrated). Binary and eight-colour modulation, manual perspective alignment, CRC32 and repeated packets. No file data is sent over the network by the app. CRC is not authentication or encryption.

## Try it

Open the GitHub Pages deployment on two devices using HTTPS. Start at 40 × 20, binary, 5 Hz. Select Transmit on one and Receive on the other. Open the camera, match settings, and tap marker centres in sender order: top-left, top-right, bottom-right, bottom-left. Keep devices steady. Reset transfer before a new file.

## Deploy

Under Settings → Pages choose Deploy from a branch, main, / (root). Enable HTTPS.

## Safety and limitations

Rapidly changing patterns may trigger photosensitive reactions. Avoid use if susceptible. Physical camera performance is unverified. Manual alignment, CPU decoding, no FEC or automatic tracking.

## Attribution and licence

Copyright © 2026 Mare Nubius Inc. Released under the MIT License. Retain the copyright and permission notice in copies or substantial portions. Please credit Photon Bridge by Mare Nubius Inc. in derivative projects; visible credit is appreciated, not an additional MIT condition.
