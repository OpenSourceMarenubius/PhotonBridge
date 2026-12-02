# Photon Bridge

**Data through light.** An experimental screen-to-camera optical modem developed by **Mare Nubius Inc.**

Target: 8 Mbps useful throughput (not yet demonstrated). Binary and eight-colour modulation, automatic colour-coded fiducial tracking and perspective alignment, CRC32 and repeated packets. No file data is sent over the network by the app. CRC is not authentication or encryption.

## Try it

Open the GitHub Pages deployment on two devices using HTTPS. Start at 40 × 20, binary, 5 Hz. Select Transmit on one and Receive on the other. Open the camera, match settings, and keep all four coloured corner markers visible. Auto tracking is enabled by default and recalculates the perspective transform on each captured frame. If detection fails, disable Auto tracking and tap marker centres in sender order: top-left (red), top-right (green), bottom-right (blue), bottom-left (magenta). Update both devices to v0.2.0; older black-and-white markers are not automatically detected. Reset transfer before a new file.

## Deploy

Under Settings → Pages choose Deploy from a branch, main, / (root). Enable HTTPS.

## Safety and limitations

Rapidly changing patterns may trigger photosensitive reactions. Avoid use if susceptible. Physical camera performance is unverified. CPU decoding, no FEC, experimental automatic tracking. Strong perspective, blur, glare, small markers or colour distortion can prevent detection. The built-in digital self-test includes automatic marker detection; physical camera performance is unverified.

## Attribution and licence

Copyright © 2026 Mare Nubius Inc. Released under the MIT License. Retain the copyright and permission notice in copies or substantial portions. Please credit Photon Bridge by Mare Nubius Inc. in derivative projects; visible credit is appreciated, not an additional MIT condition.

## v0.2.2 camera acquisition

Default transmitter focus lead-in: 1 second (0, 3 and 6 seconds also available). Receiver meters the black and white calibration patches, adjusts exposure compensation where supported, and attempts automatic focus and exposure lock after stable CRC-valid reception. Lock now and Refocus / unlock provide manual overrides. Camera diagnostics distinguish reported manual settings from unavailable or unconfirmed controls. Physical camera validation is outstanding.

## v0.2.9 — Forward error correction

Both endpoints must select the same FEC mode and grid/modulation settings. Strong (default) uses interleaved extended Hamming (8,4), Balanced uses (16,11), and Off retains uncoded packets. The code covers the entire packet including its header and CRC. Each codeword corrects one bit error and detects two; larger errors may be miscorrected and are subject to packet CRC validation. Bit-plane interleaving distributes contiguous errors across codewords. This is not frame-erasure recovery or rolling-shutter correction. The nominal payload rate accounts for coding and packet header overhead but not repeated packets or frame losses. Physical camera performance is unverified. Synthetic tests recover a 24-consecutive-bit corruption in both modes and both modulations.

## v0.3.0 — Reed–Solomon and optical feedback groundwork

Current FEC modes replace Hamming: Strong (32 parity bytes per codeword, up to 16 unknown byte errors corrected), Balanced (16 parity bytes, up to 8), and Off. Both devices must use the same version, grid, modulation and FEC setting. Codewords are shortened to fit the available grid, partitioned into nearly equal lengths (maximum 255 bytes), and byte-interleaved. Full packet CRC and file CRC remain in place. Software tests passed 180 randomized codeword corrections at the designed error limit and 12 interleaved full-packet recovery cases. No physical camera validation yet.

Receive mode includes an optional experimental flashlight capability test (one 300 ms pulse, user initiated) and a display of missing packet IDs from a CRC-valid session. This is not yet a return-channel modem: sender-side optical reception, acknowledgement framing and selective retransmission remain to be implemented. Torch control is hardware/browser dependent; avoid directing light at eyes. Use the existing repeating broadcast until the return protocol is validated.
