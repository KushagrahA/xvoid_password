# Vault — Secure Offline Password Manager

A fully offline, enterprise-grade password manager built with **Tauri v2** (Rust backend) and **React** (frontend). All cryptography runs natively in Rust — no JavaScript crypto, no network access, no telemetry.

## Security Model

| Layer | Implementation |
|---|---|
| **Encryption** | AES-256-GCM (`aes-gcm` crate) |
| **Key Derivation** | Argon2id — 64MB memory, 3 iterations, 4 parallel lanes |
| **Memory Safety** | `zeroize` + `secrecy` crates — all secrets zeroed on drop |
| **Storage** | Binary `.vlt` file — `[salt_len][salt][nonce‖ciphertext‖tag]` |
| **IPC** | Passwords returned one-at-a-time, never in bulk |
| **Auto-lock** | Configurable idle timeout (default 5 min), wipes all secrets |
| **Clipboard** | Auto-clears after 30 seconds |
| **Screenshot** | `contentProtected: true` — OS-level screen capture blocking |
| **Network** | Fully offline — no outbound requests allowed |

## Prerequisites

1. **Node.js** (v18+): [https://nodejs.org](https://nodejs.org)
2. **Rust** (latest stable): [https://rustup.rs](https://rustup.rs)
3. **Visual Studio C++ Build Tools**: Required by Tauri on Windows
   - Install via [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
   - Select "Desktop development with C++"
4. **WebView2**: Pre-installed on Windows 10/11. If missing: [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)

## Setup

```bash
# Clone / navigate to the project
cd d:\Desktop\password

# Install JavaScript dependencies
npm install

# Run in development mode (compiles Rust + starts Vite dev server)
npm run tauri dev

# Build production binary
npm run tauri build
```

## Project Structure

```
password/
├── src/                          # React frontend
│   ├── App.jsx                   # Root component + state machine
│   ├── main.jsx                  # React entry point
│   ├── index.css                 # Tailwind + animations
│   └── components/
│       ├── Titlebar.jsx          # Custom frameless titlebar
│       ├── Sidebar.jsx           # Navigation
│       ├── LockScreen.jsx        # Master password unlock
│       ├── SetupScreen.jsx       # First-run vault creation
│       ├── EntryList.jsx         # Entry grid + search
│       ├── EntryCard.jsx         # Single entry display
│       ├── EntryForm.jsx         # Add/Edit modal
│       ├── PasswordGenerator.jsx # Generator with strength meter
│       ├── Settings.jsx          # Config + export
│       ├── Toast.jsx             # Notifications
│       └── EmptyState.jsx        # Empty vault illustration
├── src-tauri/                    # Rust backend
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   └── src/
│       ├── main.rs               # Entry point
│       ├── lib.rs                # Tauri builder + auto-lock task
│       ├── crypto.rs             # Argon2id + AES-256-GCM
│       ├── vault.rs              # File I/O + backups
│       ├── state.rs              # AppState + Entry types
│       └── commands.rs           # All IPC command handlers
├── package.json
├── vite.config.js
├── tailwind.config.js
└── index.html
```

## Data Location

- **Vault file**: `%APPDATA%\Vault\vault.vlt`
- **Auto-backups**: `%APPDATA%\Vault\backups\` (last 10 kept)

## Scripts

| Command | Description |
|---|---|
| `npm run tauri dev` | Development mode with hot reload |
| `npm run tauri build` | Production build (creates installer in `src-tauri/target/release/bundle/`) |
| `npm run dev` | Frontend-only dev server (no Rust) |
| `npm run build` | Frontend-only production build |

## Tech Stack

- **Backend**: Rust + Tauri v2
- **Frontend**: React 18 + Vite 5 + Tailwind CSS 3
- **Animations**: Framer Motion
- **Crypto**: `aes-gcm`, `argon2`, `zeroize`, `secrecy` (all Rust)
