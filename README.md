# Bribery Game

Bribery is a multiplayer party game where players write prompts, submit creative bribes, and vote on the bribes they receive. A game runs in a browser and supports live play between three or more connected players.

## Features

- Create and join a lobby with a short game code or shareable game link.
- Play rounds with prompts, bribe submissions, voting, appreciation, and a scoreboard.
- Set optional timers for round phases.
- Reconnect to an active game and continue with saved drafts.
- Run the Angular client and ASP.NET Core SignalR API together in one Docker container.

Game rules and the feature briefing are documented in [docs/FUNCTIONAL_BRIEFING.md](docs/FUNCTIONAL_BRIEFING.md).

## Run with Docker

You need Docker Desktop or another Docker Engine installation. From the repository root:

```bash
docker build -t bribery-game .
docker run --rm -p 8080:80 --name bribery-game bribery-game
```

Open <http://localhost:8080>. Stop the container with `Ctrl+C`.

Game rooms, scores, drafts, and uploaded media are held in memory. Stopping or restarting the API clears them. This setup is intended for local evaluation; a public deployment needs an operator to provide and maintain the hosting environment.

## Development

### Requirements

- .NET 10 SDK
- Node.js 20 or later and npm
- Docker, if using the combined run instructions above

### Build and test the backend

Run these commands from the repository root:

```bash
dotnet build src/backend/BriberyGame.slnx
dotnet test src/backend/BriberyGame.slnx
```

### Build and test the frontend

```bash
cd src/frontend/bribery-game-client
npm ci
npm run build
npm run test:run
```

The repository also includes browser checks that use the real API. Run these from `src/frontend/bribery-game-client`:

```bash
npm run inspect:ui
npm run verify:ui
```

`inspect:ui` captures desktop and mobile landing-page states. `verify:ui` also plays a four-player game through the main round flow. Both write reports and screenshots to `output/playwright/ui-verification/` at the repository root.

## Repository layout

- `src/backend/BriberyGame.Api` — ASP.NET Core API, SignalR hub, game rules, and in-memory game state.
- `src/backend/BriberyGame.Api.Tests` — backend tests.
- `src/frontend/bribery-game-client` — Angular browser client and browser verification harness.
- `docs/FUNCTIONAL_BRIEFING.md` — player-facing behavior and game rules.
- `Dockerfile` — combined production-shaped container build.

## License

Project code is licensed under the GNU General Public License, version 3 or any later version (SPDX: `GPL-3.0-or-later`). See [LICENSE](LICENSE).

Artwork by Erin Pretorius is separately reserved: it is not covered by the GPL, and the artwork may not be reused separately from this project without permission. See [ARTWORK-LICENSE.txt](ARTWORK-LICENSE.txt). The bundled Fredoka font is under the SIL Open Font License; its license text is in [src/frontend/bribery-game-client/public/fonts/fredoka/OFL.txt](src/frontend/bribery-game-client/public/fonts/fredoka/OFL.txt). Other third-party materials, if any, keep their own licenses.

Contributions are welcome. By submitting a contribution, you agree that it may be distributed under the same license as this project.
