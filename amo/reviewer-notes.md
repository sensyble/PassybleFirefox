# Notes for AMO reviewers (paste into "Notes to Reviewer")

Passyble is a password manager. The add-on fills passwords, 2FA codes, cards and addresses, in one of two modes the
user picks in the setup guide:

1. **The Passyble app on this computer**: everything goes over native messaging to `com.sensyble.pass` (the
   desktop app's native host). The add-on keeps no vault.
2. **The vault in this browser**: the vault code (Rust, compiled to WebAssembly: `src/wasm/`) keeps an encrypted
   vault in the add-on's IndexedDB; the key is in `storage.session` only while unlocked.

How to test without the desktop app: install, pick **Create a vault** in the setup guide, set a master password,
save a login on any sign-in page from the "Save login to Passyble?" prompt, then use the field menu to fill it.

Generated code: only `src/wasm/pass_wasm_bg.wasm`, `src/wasm/pass_wasm.js` (wasm-bindgen glue) and
`src/wasm/pass_wasm_kdf.wasm`. The uploaded source zip has the Rust crates and `BUILDING.md` with the exact tool
versions and commands. Every other file is hand-written JavaScript, not minified or bundled.

Network: no analytics, no ads, no crash reports, no remote code. In app mode the add-on sends nothing itself (the
desktop app does all network work). With the vault in this browser:

1. **Without an account**: only the public minimum-version list, every few hours, from
   https://account.passyble.com/api/app-versions (`src/background/app-versions.js`: `credentials: "omit"`, no
   referrer, nothing about the user, device or vault). This is why `data_collection_permissions.required` is
   `["none"]`.
2. **Breach checks** (off by default, a switch in the settings; `src/background/local/breach-watch.js`): while the
   vault is unlocked, `GET https://api.pwnedpasswords.com/range/<first 5 characters of a password's SHA-1>` with
   `Add-Padding: true`, no credentials and no referrer, at most one every 2 seconds. The answer is compared locally.
3. **Sign in** (optional, a click on Sign in; Firefox first asks for the optional `authenticationInfo` and
   `personallyIdentifyingInfo`, and without them the add-on gets no token): OAuth with PKCE at account.passyble.com in
   an `identity.launchWebAuthFlow` window, then token refresh and revoke (`src/background/account.js`). The add-on
   keeps the token and the account's e-mail address. Everything below needs this sign-in.
4. **Passyble password** (opening a vault linked to the account, `src/background/account-keys.js`): the password and
   the Secret Key never leave the browser. The add-on derives keys from them locally (Argon2id) and sends the e-mail
   address, a signature over a server nonce and a device name; the service answers with the account key wrapped for
   this device, which is unwrapped locally. A new browser can instead be approved from another device by number
   matching (`/v1/account-key/requests`).
5. **Teams and Family shared vaults** (`src/background/teams/`): the member's public keys, invite answers, key
   confirmations (fingerprints) and device approvals go to account.passyble.com. The shared vault files are
   end-to-end encrypted: the vault key is wrapped for each member's public key (HPKE) and the members list is
   signed (Ed25519), so Sensyble cannot read them. The add-on downloads a file, merges the user's edits in the
   WebAssembly and uploads the re-encrypted file (with `If-Match`) to the Passyble Cloud storage address the account
   service names (`/v1/cloud/devices`, HTTPS only). A shared vault can hold anything its members saved, cards
   included, but only ever inside that encrypted file.
6. **Send links** (`src/background/teams/send-client.js`): a text the user types is sealed in the add-on; only the
   ciphertext and its expiry and view limits go to account.passyble.com (`/v1/sends`). The key stays in the link's
   `#` fragment, which browsers never send.

So the only data Sensyble can read is what sign-in needs (the e-mail address and tokens) and the metadata of
shared vaults and sends. That is why the optional categories are `authenticationInfo` and
`personallyIdentifyingInfo`; `financialAndPaymentInfo` was dropped in 0.1.4, since card data never leaves the browser
except inside an end-to-end encrypted shared vault file. Google Drive sync is done by the desktop app, not the
add-on.

Dynamic imports: `src/content/bridge.js` and `src/content/loader.js` call
`import(browser.runtime.getURL('src/content/...'))` with a fixed path inside the add-on (web-ext lint reports
`UNSAFE_VAR_ASSIGNMENT` for that); no remote code is loaded.

Permissions: `nativeMessaging` (the desktop app), `<all_urls>` (filling on every site), `storage`, `scripting`,
`contextMenus`, `clipboardWrite` (copy, then clear after 45 s), `alarms`, `idle`, `identity` (sign-in windows),
`privacy` (offer to turn off Firefox's own password saving), `unlimitedStorage` (the vault in IndexedDB must not be
evicted), `activeTab`, `webRequest` and `webRequestBlocking` (only `onAuthRequired`, to offer saved logins when a site
asks for HTTP basic or digest sign-in, and `onErrorOccurred`, to close that window when the request ends:
`src/background/http-auth.js`; credentials are given only after the user picks a login and clicks Sign in). Optional:
`notifications`, asked for when the user turns on the breach checks.

## Changes in 0.2.0

New permissions `webRequest` and `webRequestBlocking` (HTTP sign-in prompts, see above) and optional `notifications`.
New network request, only when the user turns it on: the breach checks (Network, 2).

## Changes in 0.1.4

The vault code (WebAssembly) no longer lets a vault copy sealed with a replaced key change the vault: what such a
copy holds is kept as "(conflict)" copies that are not filled or offered until the user accepts them. The vault
search marks such a copy "Unverified copy" with no fill or copy, and the popup can keep it (exactly as shown) or
delete it. `data_collection_permissions.optional` no longer lists `financialAndPaymentInfo`, which nothing asked
for. No new permissions and no new network requests.
