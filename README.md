# Transfermarkt API Client

A lightweight Node.js client for the JSON API that [Transfermarkt](https://www.transfermarkt.com/) uses on its own website, plus a small Express server that exposes the client over HTTP. It fetches data on players, clubs, competitions, matches, referees, coaches and stadiums, with in-memory caching to avoid repeated requests.

This repository is a fork of [wcarmesini/transfermarkt_api_client](https://github.com/wcarmesini/transfermarkt_api_client) by Wilson Valentim Carmesini. The fork adds the HTTP server (`server.js`) and a Railway/Nixpacks deployment config (`nixpacks.toml`); the client library in `src/` comes from the upstream project.

> **Note:** the underlying API (`https://tmapi-alpha.transfermarkt.technology/`) is not publicly documented or intended for external use. Endpoints and responses may change at any time without notice.

## Features

- Service functions for players, clubs, competitions, games, referees, coaches, stadiums and quick search
- Response caching with `node-cache` (default TTL: 5 minutes, keyed by endpoint)
- `axios` instance with a 5 second timeout; failed requests are logged and return `null`
- REST server built on Express with `helmet` security headers and CORS enabled

## Requirements

- Node.js with ES module support (the project uses `"type": "module"` and top-level `await`)

## Installation

```bash
npm install
```

## Running the HTTP server

```bash
npm start        # node server.js
```

The server listens on the port given in the `PORT` environment variable (default `3000`).

| Route | Description |
| --- | --- |
| `GET /` | API name, version and endpoint list |
| `GET /health` | Health check |
| `GET /player/:id` | Player profile |
| `GET /club/:id` | Club information |
| `GET /competition/:code` | Competition table (see known issues) |
| `GET /game/:id` | Game details |
| `GET /referee/:id` | Referee profile |
| `GET /coach/:id` | Coach profile |
| `GET /stadium/:id` | Stadium information |

Numeric IDs are validated (`400` on a non-numeric ID); `404` is returned when the upstream API yields no data. Examples: `/player/28003` (Lionel Messi), `/club/4`, `/competition/GB1`.

## Using the client as a library

All service functions are exported from `src/services/index.js`:

```javascript
import { playerProfile, clubInfo, competitionTable } from './src/services/index.js';

const profile = await playerProfile(28003);
const club = await clubInfo(4);
const table = await competitionTable('GB1');
```

`example.js` contains a runnable sample:

```bash
node example.js
```

### Available functions

| Module | Functions |
| --- | --- |
| `src/services/player.js` | `playerProfile`, `playersInfo`, `playerGallery`, `playerPerformance`, `playerInjuries`, `playerMarketValueHistory`, `playerNationalCarrer`, `playerTransferHistory`, `playersPerformance` |
| `src/services/club.js` | `clubInfo`, `clubsInfo`, `clubSquad`, `clubStadium`, `clubTransferHistory` |
| `src/services/competition.js` | `competitionInfo`, `competitionTable`, `competitionsInfo` |
| `src/services/game.js` | `game`, `gameLiveDetail` |
| `src/services/coach.js` | `coachProfile`, `coachesInfo` |
| `src/services/referee.js` | `refereeProfile`, `refereesInfo` |
| `src/services/stadium.js` | `stadiumInfo` |
| `src/services/general.js` | `searchTransfermarkt`, `attributes` |

The `*sInfo` functions take an array of numeric IDs and throw if the argument is not an array of numbers. `src/tmapi.js` also exports the low-level `fetchTm(endpoint)` helper and the configured `tmapi` axios instance.

### Caching and error handling

Responses are cached for 5 minutes. To change the TTL, edit `stdTTL` in `src/tmapi.js`:

```javascript
const cache = new NodeCache({ stdTTL: 300 });
```

When a request fails, `fetchTm` logs the error and resolves with `null`, so check the result before using it.

## Deployment

`nixpacks.toml` configures a Nixpacks build (as used by Railway): `npm install` for the build step and `npm start` to run the server, with `NODE_ENV=production`.

## Known issues

- `server.js` calls `competitionTable(null, code)` while the function takes the code as its only argument, so `GET /competition/:code` currently requests `competition/null/table` upstream. Call `competitionTable(code)` directly, or fix the argument in `server.js`.
- Requests are sent with `Accept-Language: pt-BR` (set in `src/tmapi.js`), which affects the language of localized fields.
- There are no automated tests; `npm test` is a placeholder.

## License

This project is licensed under the MIT License. See [LICENSE.txt](LICENSE.txt) for details.

## Author

Original project: **Wilson Valentim Carmesini** ([@wcarmesini](https://github.com/wcarmesini))

Fork (HTTP server and deployment config): [@exababy](https://github.com/exababy)

## References

- [Transfermarkt](https://www.transfermarkt.com/)
- [Axios](https://github.com/axios/axios)
- [node-cache](https://www.npmjs.com/package/node-cache)
