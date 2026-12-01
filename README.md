If you like my work, consider buying me a coffee.

<a href="https://ko-fi.com/ajmartin_dev"><img height="36" src="https://storage.ko-fi.com/cdn/kofi6.png?v=6" alt="Buy Me a Coffee at ko-fi.com" /></a>

# MMM-NoteBridgeDisplay

A [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror) module that
connects to a [Note Bridge Android app ↗](https://play.google.com/store/apps/details?id=com.notebridge&hl=en_US)
(Supabase-backed) account and displays one specific note on your mirror.

> **Requirement:** this module depends on the
> [Note Bridge Android app ↗](https://play.google.com/store/apps/details?id=com.notebridge&hl=en_US)
> from the Google Play Store. Install it, create your account and notes there,
> and use the same account (and encryption secret, if you set one) with this module.
>
> You can also create and edit notes and checklists from any browser with the Note Bridge
> web app at [Note Bridge Website ↗](https://notebridge.ajmartin.dev) (sign in with the same account and
> encryption secret). Notes edited there appear on the mirror like any other edit.

Note-bridge account credentials are stored **encrypted** in `config.js`
(AES-256-GCM, key derived via PBKDF2 from a passphrase you keep out of the
repo, e.g. in an environment variable). Decryption only ever happens in the
Node.js `node_helper` process on the server side — plaintext credentials are
never sent to the browser/front-end.

## Screenshots

The module running on a MagicMirror instance (default colors):

![MMM-NoteBridgeDisplay on MagicMirror](docs/screenshots/live.png)

Mockups of different `titleColor` / `listColor` / `backgroundColor` combinations:

| Default | Ocean |
| --- | --- |
| ![Default](docs/screenshots/mock-default.png) | ![Ocean](docs/screenshots/mock-ocean.png) |
| `titleColor: "#ffffff"`, `listColor: "#aaaaaa"` | `titleColor: "#ffd166"`, `listColor: "#e0f2ff"`, `backgroundColor: "#0b3954"` |

| Forest | Sunset |
| --- | --- |
| ![Forest](docs/screenshots/mock-forest.png) | ![Sunset](docs/screenshots/mock-sunset.png) |
| `titleColor: "#f4f1de"`, `listColor: "#b7e4c7"`, `backgroundColor: "#1b4332"` | `titleColor: "#fff3b0"`, `listColor: "#ffe5d9"`, `backgroundColor: "#9d0208"` |

## Installation

```sh
cd ~/MagicMirror/modules
git clone https://github.com/voldsom2102/MMM-NoteBridgeDisplay.git
cd MMM-NoteBridgeDisplay
npm install --ignore-scripts
```

## Update

```sh
cd ~/MagicMirror/modules/MMM-NoteBridgeDisplay
git pull
npm install --ignore-scripts
```

## Encrypting your credentials

1. Choose a strong passphrase. This passphrase is **not** stored anywhere in
   this module — you must supply it at runtime via an environment variable
   (default name: `NOTEBRIDGE_PASSPHRASE`).
2. Run the encryption helper and follow the prompts:

   ```sh
   NOTEBRIDGE_PASSPHRASE="a strong secret passphrase" node scripts/encrypt-credentials.js
   ```

3. The script prints config entries without an enclosing object. Copy them into
   the module's config block in `config.js` (see below).
4. Make sure the same `NOTEBRIDGE_PASSPHRASE` value is available in the
   environment that actually runs MagicMirror (shell profile, systemd unit
   `Environment=` line, pm2 ecosystem file, `.env` loaded before start, etc).
   Never commit the passphrase itself to git.

## Configuration

The Supabase URL and anon key are built into the module and are not user
configurable. The note-bridge login credentials and the note encryption secret
(the one set in the [note-bridge Android app](https://play.google.com/store/apps/details?id=com.notebridge&hl=en_US)) are stored encrypted in the module
config. `scripts/encrypt-credentials.js` prompts for all three and prints the
`auth` and `noteEncryptionSecret` values to paste in.

Add the module to the `modules` array in your MagicMirror `config.js`:

```js
{
	module: "MMM-NoteBridgeDisplay",
	position: "top_right",
	config: {
		// Paste the entries printed by scripts/encrypt-credentials.js:
		auth: {
			email: { salt: "...", iv: "...", authTag: "...", ciphertext: "..." },
			password: { salt: "...", iv: "...", authTag: "...", ciphertext: "..." }
		},
		passphraseEnv: "NOTEBRIDGE_PASSPHRASE", // env var holding the decryption passphrase
		noteId: "", // UUID of the note to display, OR
		noteTitle: "", // match by exact title if noteId is not set
		updateInterval: 5 * 60 * 1000, // how often to re-fetch the note, ms
		showTitle: true,
		showLastUpdated: true,
    maxWidth: "400px",
    titleColor: "#ffffff",
    listColor: "#ffffff",
    backgroundColor: "#202020",
	}
},
```

### Config options

| Option                 | Type    | Default                   | Description                                                                 |
| ---------------------- | ------- | ------------------------- | --------------------------------------------------------------------------- |
| `noteEncryptionSecret` | object  | `null`                    | Encrypted Note Bridge encryption secret; only needed for encrypted notes.   |
| `auth`                 | object  | `null`                    | Encrypted `{ email, password }` credential payloads (see above).            |
| `passphraseEnv`        | string  | `"NOTEBRIDGE_PASSPHRASE"` | Name of the environment variable holding the decryption passphrase.        |
| `noteId`               | string  | `""`                      | UUID of the note to display. Takes priority over `noteTitle` if both set.  |
| `noteTitle`            | string  | `""`                      | Exact title of the note to display, used if `noteId` is not set.           |
| `updateInterval`       | number  | `300000`                  | Milliseconds between note refreshes (minimum enforced: 15000).             |
| `showTitle`            | boolean | `true`                    | Show the note title above its content.                                     |
| `showLastUpdated`      | boolean | `true`                    | Show the note's last-updated timestamp.                                    |
| `maxWidth`             | string  | `"400px"`                 | CSS max-width applied to the module wrapper.                               |
| `titleColor`           | string  | `""`                      | Color of the note title, using a CSS color name or hex value.               |
| `listColor`            | string  | `""`                      | Color of the note content/list, using a CSS color name or hex value.        |
| `backgroundColor`      | string  | `""`                      | Background color of the module, using a CSS color name or hex value.       |
| `animationSpeed`       | number  | `750`                     | Animation duration in milliseconds when the displayed note changes.         |

The module configuration is also described in [`config.schema.json`](config.schema.json).

## How it works

- The front-end module (`MMM-NoteBridgeDisplay.js`) receives encrypted
  credential payloads in its configuration but never decrypts them. It displays
  the note text sent by the server-side helper.
- `node_helper.js` runs server-side, decrypts the configured credentials with
  the passphrase from the environment, signs in to Supabase as the
  note-bridge user (`auth.signInWithPassword`), and queries the `notes` table
  for the configured note. Encrypted note titles and contents are decrypted
  there with `noteEncryptionSecret` before the note is sent to the front end.
  This means access is governed by the same row-level-security policies as
  the mobile/web app — the module can only ever read notes belonging to that
  account.
- The note is re-fetched on `updateInterval` so edits made elsewhere show up
  on the mirror.

## Security notes

- Credentials are encrypted with AES-256-GCM; the key is derived from your
  passphrase using PBKDF2 (210,000 iterations, SHA-256) with a random salt
  per secret.
- The passphrase is never written to disk by this module and must be
  supplied via environment variable at runtime.
- The note-bridge encryption secret is read only by the server-side helper
  (stored encrypted in the module config); it is distinct from the credential passphrase.
- Rotate credentials by re-running `scripts/encrypt-credentials.js` and
  updating `config.js`.
- This module intentionally does not support the Supabase service-role key,
  to avoid bypassing row-level security.

## Development

```sh
npm test
node --run lint
```

Runs unit tests for the encryption/decryption helpers in `lib/crypto.js` and
checks the JavaScript files with ESLint.

## Code of Conduct

We are committed to making participation in this project welcoming and
respectful. Please review the [Code of Conduct](CODE_OF_CONDUCT.md) before
participating in discussions or contributing.

## License

MIT
