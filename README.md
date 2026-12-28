# MoKidSafe

A prototype child-safety app. A parent sees their child on a map, sets safe zones, and gets an alert when the child presses SOS.

## What it does

- **Location:** the child's phone sends its position in the background, and the parent's app shows it on a map.
- **Safe zones:** the parent draws a zone and the app stores it.
- **SOS:** one press on the child's phone raises an alert on the parent's.
- **Accounts:** sign-up and login through Clerk, with user records kept in step by a webhook.

## How it is built

| Part | Tools |
|---|---|
| `client/` | Expo 52, React Native, TypeScript, NativeWind, expo-location, expo-task-manager, react-native-maps, Clerk |
| `server/` | Node.js, Express, TypeScript, Socket.IO, MongoDB with Mongoose, Svix, Swagger |

## Run it locally

You need Node.js 18 or later, a MongoDB database and a Clerk application.

```bash
git clone https://github.com/vincedotcode/mokidsafe.git
cd mokidsafe/server
cp .env.example .env    # then fill it in
npm install
npm run dev
```

In a second terminal:

```bash
cd mokidsafe/client
npm install
npm start
```

Use a real phone. Background location does not work properly in a simulator.

## Status and limits

This is a prototype and must not be used to protect a real child.

- The server sends location and SOS messages to every connected client. A real version needs one private channel per family and a check on who is connecting.
- There are no automated tests.

## Contact

Vince Erkadoo · [vincedotcode.com](https://www.vincedotcode.com) · [LinkedIn](https://www.linkedin.com/in/vinceerkadoo)
