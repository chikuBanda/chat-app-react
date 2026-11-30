# Chat app with video calls – web client

The React client for a one-to-one chat app with video calls. I built it to learn WebRTC and real-time messaging. The signalling server is in [chat-app-nestjs](https://github.com/chikuBanda/chat-app-nestjs).

## Features

- Sign-in with Firebase Auth (email/password or Google).
- Conversations and messages stored in Firestore.
- Push notifications with Firebase Cloud Messaging.
- Video calls over WebRTC: an incoming-call screen with a ringtone, accept or reject, then a peer-to-peer video connection.
- TURN servers fetched from the backend, so calls still connect behind NATs and firewalls.

Built with React, TypeScript, Vite, Tailwind and Socket.IO.

## How a call is set up

The two browsers exchange these messages through the signalling server:

1. `call`
2. `accept-call` or `reject-call`
3. `ready-for-offer`
4. `offer` and `answer`
5. `new-ice-candidate`

Once the connection is up, audio and video go directly between the browsers. The WebRTC code is in `src/stores/rtc.ts` and `src/components/chat/CallRoomComponent.tsx`.

## Run it

```bash
npm install
cp .env.example .env   # point it at your signalling server
npm run dev
```
