# docs-site

Documentation lives at https://docs.arshadshah.com/extforge/.

The documentation site moved to [arshad-shah/docs](https://github.com/arshad-shah/docs). What is left here is the generated reference pages, which that repo copies with `pnpm sync extforge`:

- `src/content/docs/reference/config/`: `pnpm docs:gen:config` (config schema)
- `src/content/docs/reference/errors/`: `pnpm docs:gen:errors` (error catalogue)
- `src/content/docs/reference/plugins/`: `pnpm docs:gen:plugins` (plugin API)

Re-run `pnpm docs:gen` and commit the output when the source changes. CI fails if it drifts. Hand-written pages are edited in the docs repo.
