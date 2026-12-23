# Chasqui

A lightweight, open-source API client for developers who just want to test APIs without the bloat.

Built with Tauri, Rust, and Svelte. Fast, native, and doesn't phone home.

## Why?

Postman got heavy. Insomnia went weird. I just wanted something simple to send HTTP requests without signing up for an account or waiting 10 seconds for the app to load.

Chasqui is that. Nothing more.

## Features

- **HTTP requests** - GET, POST, PUT, PATCH, DELETE, etc.
- **Request body** - JSON, plain text, form-data, x-www-form-urlencoded
- **Authentication** - Bearer token, Basic auth, API key (header or query)
- **Environments** - Store variables and switch between dev/staging/prod
- **Workspaces** - Organize your projects separately
- **Collections** - Group requests into folders, drag & drop to reorder
- **Import** - Paste a curl command, or import Postman / Insomnia exports
- **Code generation** - Copy any request as curl, fetch, axios, Python, PHP, or Go
- **History** - See what you sent and when
- **Keyboard shortcuts** - Send, save, duplicate, and search without touching the mouse
- **Monaco editor** - Syntax highlighting for JSON bodies
- **Dark/Light mode** - Easy on the eyes

## Screenshot

![Chasqui showing a GET request with query params and a JSON response](docs/screenshot.png)

## Install

### Download

Grab the latest release from the [Releases](https://github.com/diegosalasmartinez/chasqui/releases) page.

- **macOS**: `.dmg` (Apple Silicon and Intel builds)
- **Windows**: `.msi` or `.exe`
- **Linux**: `.deb`, `.AppImage`, or `.rpm`

> **macOS**: builds are not signed with an Apple Developer certificate, so Gatekeeper
> will claim the app is "damaged". It isn't — clear the quarantine flag and it opens fine:
>
> ```bash
> xattr -cr /Applications/chasqui.app
> ```
>
> **Windows**: SmartScreen may warn about an unknown publisher — click "More info" → "Run anyway".

### Build from source

You'll need:
- [Node.js](https://nodejs.org/) 20+ (22 LTS recommended)
- [pnpm](https://pnpm.io/)
- [Rust](https://rustup.rs/)

```bash
# Clone the repo
git clone https://github.com/diegosalasmartinez/chasqui.git
cd chasqui

# Install dependencies
pnpm install

# Run in development
pnpm tauri dev

# Build for production
pnpm tauri build
```

The built app will be in `src-tauri/target/release/bundle/`.

## Development

```bash
# Start dev server with hot reload
pnpm tauri dev

# Type check
pnpm check

# Run frontend unit tests (Vitest)
pnpm test

# Run Rust integration tests
pnpm test:rust

# Build frontend only
pnpm build
```

## Releasing

Releases are tag-based. Bump the version in `package.json`, `src-tauri/Cargo.toml`
and `src-tauri/tauri.conf.json`, then:

```bash
git tag v0.1.0
git push origin v0.1.0
```

GitHub Actions builds the installers for all platforms and creates a **draft** release —
review it and hit publish.

## Testing

CI runs `pnpm check`, `pnpm test`, and the Rust tests on every pull request and push to `main`, and release builds start only after all three pass.

```bash
# Run frontend unit tests (Vitest)
pnpm test

# Run Rust integration tests (HTTP client)
pnpm test:rust

# Start echo server for manual testing
pnpm test:server
# Then open Chasqui and send requests to http://localhost:3456
```

The echo server returns all request details (headers, body, params) as JSON so you can verify everything is being sent correctly.

## Tech Stack

- **Frontend**: SvelteKit 2, TypeScript, Monaco Editor
- **Backend**: Tauri 2, Rust
- **HTTP**: reqwest
- **Storage**: tauri-plugin-store (local JSON files)

## Roadmap

Things I might add if there's interest:

- [ ] Request tabs
- [ ] Cookies management
- [ ] Request scripting (pre-request, tests)
- [ ] GraphQL support
- [ ] WebSocket testing
- [ ] Proxy settings

## Contributing

PRs welcome. Keep it simple.

## License

MIT — see [LICENSE](LICENSE).

---

*"Chasqui" were the messengers of the Inca Empire, known for their speed and reliability.*
