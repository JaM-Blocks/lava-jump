# Лавовый прыжок v1.1.0

Play through 15 levels. Move with A/D or the arrow keys and jump with Space. On touchscreens use the arrow and jump buttons.

Static browser game. Open dist/index.html or run
`python3 -m http.server 8000 --directory dist` and visit http://localhost:8000.
Use the controls shown in the game. Run `node tests/files.mjs` to verify the release.
Netlify publishes dist/ from main without a build command.

## Language and narration

Tap EN or RU to open the language picker. You can switch during play.
Read aloud uses the browser's speech engine after a gesture and starts off.
The game remembers both settings locally. Use `?lang=en&read=1` or
`?lang=ru&read=0` to override them on launch.

Run `python3 -m http.server 8000 --directory dist` from the repository root.
At http://localhost:8000, start a round, change language, and check that
the current round continues. Check the prompts with Read aloud on and off.
