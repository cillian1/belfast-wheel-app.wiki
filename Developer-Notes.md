# Developer Notes

This page contains notes for developers working on the Belfast Wheel project.

## Codebase Structure

-   `src/game/`: The main game logic.
-   `src/wallet/`: The wallet and money management code.
-   `src/config.json`: The game's configuration, including stakes and odds.
-   `host.html`: The host page for managing the game and user balances.
-   `chat.html`: The chat page for the team.
-   `tools/`: Various tools for building, checking, and simulating the game.
-   `.github/workflows/`: The GitHub Actions workflows for CI/CD.

## Getting Started

1.  Clone the repository.
2.  Install the dependencies (if any).
3.  Run the game locally by opening `game/index.html` in your browser.

## Important Notes

-   The `game/index.html` file is a bundled file generated from the `src/` directory. Do not edit it directly. Run `node tools/bundle.mjs` to update it.
-   The project uses plain JavaScript with no frameworks.
-   Be mindful of performance, especially on older mobile devices.
