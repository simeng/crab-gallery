# TODO

Remaining improvements from the code review. The first five findings
(remove-by-path, `fs_path` split, dir dedupe, preview 304s, constant-time key
compare) are already done — see AGENTS.md / git history.

## Performance / memory

- [ ] **Stream original files instead of buffering in RAM.** `render_image`'s
  original mode does `tokio::fs::read()` on the whole file — a 50 MB photo is
  fully loaded per request. Use `Body::from_file` (or a stream) with
  content-length/ETag so large files don't blow memory and clients can
  resume/cancel. Same for the ETag/304 path.
- [ ] **Cache MIME types / stop sniffing on every request.** `detect_file()`
  runs per original-mode request. The extension whitelist (jpg/jpeg/png) is
  already known — map from extension or cache the mime in `ImageFile`.
- [ ] **Cap the preview cache by bytes, not just entry count.** 1024 entries ×
  ~1920px JPEGs can be hundreds of MB. Also, `PreviewCache::get()` doesn't
  refresh LRU recency — only `insert()` does.
- [ ] **Avoid clone + re-sort of the full image list per view.**
  `render_view` copies and re-sorts `image_list` on every page render even
  though it's already kept sorted; just index into it (or binary-search by
  mtime).

## Robustness / ops

- [ ] **Don't panic on template render errors.** Handlers `.unwrap()` the
  `tera.render(...)` result — a syntax error in an on-disk template edit
  panics the handler. Return a 500 instead. Also: templates aren't hot-reloaded
  despite the comment implying edits are picked up live (only on restart).
- [ ] **Graceful shutdown + structured logging.** Everything is `eprintln!`/
  `println!`; no Ctrl-C handling. Add `tracing` and graceful drain so it can
  run as a service (systemd unit).
- [ ] **More tests.** Currently only 5 unit tests. Worth adding: route
  integration tests via `tower::ServiceExt::oneshot` (index/view/404s), upload
  path-dedup idempotency (the AGENTS.md-flagged regression risk), and
  watcher-event tests using notify with temp dirs.
- [ ] **CI.** A GitHub Actions job running `cargo fmt --check`,
  `cargo clippy -- -D warnings`, and `cargo test` (needs libvips system libs
  installed on the runner).

## Features / polish

- [ ] **Widen image format support.** libvips handles webp, AVIF, HEIF, GIF,
  TIFF fine; `is_supported_image_ext` is jpg/jpeg/png only. Widen it or make
  it a configurable list.
- [ ] **Paginate `/api/images` and hide internal paths.** It dumps every image
  as JSON. Consider pagination/limits; `ImageFile.path` (the `<dir>/<file>`
  key) is still exposed — decide whether that's acceptable for a local gallery.
- [ ] **Disambiguate same filenames across dirs.** `find_by_title` silently
  resolves to the first match. `/view/{*path}` is already a wildcard route, so
  match on the full relative key when present and fall back to title-only.
- [ ] **Strip metadata / EXIF from previews** (and optionally originals) via
  libvips — smaller files, better privacy. Consider caching more than one
  width tier for the index gallery thumbnails.