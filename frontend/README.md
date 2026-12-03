# Hotel Management — Mobile Client

Expo / React Native client for rooms, reservations, guests, services and billing.

## Run

Install dependencies from this directory and configure `.env.local` using the example file.

```bash
npm install
npx expo start
```

Set `EXPO_PUBLIC_API_URL` to the backend address. Use the host machine's LAN IP on a physical device, or the deployed API if appropriate.

```bash
npx tsc --noEmit
npm run lint
```

See the [project README](../README.md) for backend, database and deployment setup.
