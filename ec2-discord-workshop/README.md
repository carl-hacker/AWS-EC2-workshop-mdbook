# EC2 Discord Bot Workshop — mdBook source

Install mdBook following https://rust-lang.github.io/mdBook/guide/installation.html.

From this directory:

```bash
mdbook serve --open
```

Or build the static website with `mdbook build` (output: `book/`). Edit chapters in `src/` and update `src/SUMMARY.md` to change navigation.

Instructor note: The linked repository was inspected on 28 November 2026. It includes `bot.py` with privileged intents enabled, but still uses a token placeholder. The token chapter handles this explicitly; if you update the repository to load dotenv, students can skip that edit. Rehearse the lab with your actual AWS account and region before presenting. No live AWS deployment or mdBook rendering was performed during preparation.
