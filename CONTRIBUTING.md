# Contributing

Issues and pull requests are welcome.

## Development setup

The project is a single static file. No installation or build step is required.

```bash
git clone https://github.com/dracsInfi19/phobos.git
cd phobos
npx serve .
```

Open the printed local URL in a browser with WebGL support.

## Where to make changes

All logic is in `index.html`.

| Task | Location |
| --- | --- |
| Add or change a board pin map | `BOARDS` object (`L` and `R` list the left and right header pins) |
| Add board electrical rules | `caps(board, pin)` function |
| Add a library mapping | `LIBS` object (header to library names) |
| Add a built-in header | `BUILTIN` array |
| Recognise a new pin API call | `parse()` function |
| Infer a new component type | `COMP` array (name regex to label) |
| Add or change a diagnostic | `diagnose()` function |
| Add a symptom checklist | `SYM` object |
| Add a board example sketch | `SAMPLE` object and the `<select id="board">` options |

### Adding a board

1. Add an entry to `BOARDS` with `name`, `L` and `R`.
2. Add a branch to `caps()` for the board's input-only, PWM, ADC and reserved pins.
3. Add an `<option>` to `#board` and a matching entry in `SAMPLE`.
4. Update the board table in `README.md` and add a line to `CHANGELOG.md`.

## Guidelines

- Keep the project dependency-free apart from three.js.
- Use technical, precise wording in diagnostics and documentation.
- Every diagnostic message should state the cause and at least one concrete fix.
- Test each board with the example sketch and with a mismatched wiring entry before opening a pull request.

## Pull requests

1. Create a branch from `main`.
2. Keep each pull request focused on one change.
3. Describe the change, the boards tested and, for rule changes, the datasheet or documentation reference.
