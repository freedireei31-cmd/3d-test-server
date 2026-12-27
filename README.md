# Fruit Chits Club — realistic UI + voice-chat test build

This is a separate test build based on the supplied original project. It preserves the original game server and turn/hand logic.

## Changes in this build
- Dark walnut, warm-gold and green-felt visual direction.
- Multiplayer microphone controls with browser permission handling.
- WebRTC peer-to-peer audio negotiation relayed through the existing room WebSocket server.
- Microphone mute/unmute, push-to-talk mode (hold the Space key while the game is focused), per-player mute, and microphone device selection.
- Audio echo cancellation, noise suppression and automatic gain control where supported.

## Important test limitations
- Voice chat requires HTTPS (Render provides this) and browser microphone permission.
- This initial build uses public STUN only. Some mobile networks, carrier NATs and restrictive firewalls require a TURN relay service for reliable voice connections. Do not treat voice chat as production-ready until tested with two or more real devices on different networks and a TURN service is configured.
- The visual pass now uses a photorealistic 2D lounge/table background layer, warm walnut/gold styling, and retains the existing dynamic avatar/chit/gameplay layer. This is an intermediate hybrid presentation, not yet the complete photorealistic lobby and full set of photographed character/fruit assets shown in the approved concept.
- No live Render deployment was performed.

## Run
`npm install` then `npm start`.
