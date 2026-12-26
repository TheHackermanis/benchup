# Running and fixing app tests

Guidance for working on the `benchup-app` test suite efficiently. Compiling is
the slow part, so aim to learn as much as possible from each build.

## Running

```sh
BENCHUP_DATA_DIR="$(mktemp -d)" \
  cargo test --profile dev-desktop -p benchup-app --lib > /tmp/benchup-test.log 2>&1
grep -E '^test result|FAILED|panicked at|^error' -A3 /tmp/benchup-test.log
```

- Always set `BENCHUP_DATA_DIR` to a temporary folder. Tests otherwise overwrite
  the real autosave and preferences.
- Use `--profile dev-desktop` for native test runs. The default profile turns off
  incremental compilation for `benchup-app` to work around a WebAssembly linker
  problem. On one Mac, rebuilds took 17–63 seconds instead of over 2.5 minutes,
  after a first build of about 5.5 minutes.
- Run the whole suite. It takes about 15 seconds once compiled, so filtering
  saves little and hides other failures.
- Write output to a file and search the file. Piping cargo through `head` or
  `grep` discards details that then need another run.
- Do not edit sources while a build is running; the build may mix old and new code.

## Diagnosing failures

1. Run the suite once and list every failure, including unrelated ones. Report
   any that are left unfixed.
2. Read the code and tests behind all of them before editing, then batch the
   fixes into one rebuild.
3. Decide whether the app or the test is wrong before changing an expectation.
   `git log -S'<text>'` shows whether the app changed deliberately. Do not
   assume a test is stale because others were.
4. If debug output is needed, print everything relevant at once, such as every
   visible text with its position and clip rectangle. Remove it afterwards.

## UI test pitfalls

- **Missing UI text** often means an earlier click missed. The failure lists the
  texts that were visible instead.
- **Hidden UI text** means the label was painted outside its visible area, where a
  click would miss. The sidebar can outgrow the test window; increase `h.size.y`.
- **Repeated labels:** `text_position` returns the first match and
  `menu_text_position` the topmost one. Use the latter for popups and menus.
- **Popups** may need an extra `h.frame(...)` after the click that opens them.
- **Sections:** clicking an open section's header closes it. The test harness has
  its own section layout, which differs from the app's defaults.
- **Tool rail groups:** hover to open the flyout. Clicking applies the remembered
  tool, which edits the model when solids are selected.
- **Modifier keys:** `Harness::new()` always simulates Windows, so shortcuts behave
  the same on every machine. Call `h.ctx.set_os(...)` to test macOS. Tests that
  create their own `egui::Context` must set the system themselves.
- **Translations:** a test stops at its first mismatch, so compare all of its
  expected strings with `assets/i18n/` together.
- **Saved preferences:** pass the struct itself to `eframe::set_value`. Converting
  it through `serde_json::Value` turns unset options into values the app cannot
  read back.
- **Modified state:** `BenchUpApp::with_document` marks a non-default document as
  modified. Reset `app.project.modified` when a test checks for unwanted edits.
