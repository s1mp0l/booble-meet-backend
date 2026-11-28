# Booble Meet Backend

Node.js signaling server for [Booble Meet](https://github.com/s1mp0l/booble-meet), a WebRTC video meeting app (live demo of the frontend: https://booble-meet.vercel.app). It creates conference rooms, issues signed join tokens and relays WebRTC offers, answers and ICE candidates between peers over Socket.IO.

## Features

- `POST /conference/create` – create a room for a username and get a signed JWT link token
- `POST /conference/join/:roomId` – join an existing room
- `POST /validate-token` – validate a token
- Socket.IO signaling: `newOffer`, `newAnswer`, `iceToServer`, connect/disconnect handling per room

## Tech stack

Node.js, Express, Socket.IO, jsonwebtoken, uuid, dotenv, cors.

## Run locally

```bash
yarn install
cp .env.example .env   # PORT, CLIENT_URL, LINK_SECRET
yarn dev               # nodemon; or `yarn start`
```

Defaults to port 3001. Run the [frontend](https://github.com/s1mp0l/booble-meet) pointing at it.
