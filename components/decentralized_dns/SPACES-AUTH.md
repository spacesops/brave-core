# Spaces gated access — `members@bitvocation` / `paul@bitvocation`

Design notes for proving a Spaces identity to a Spaces-hosted site without
putting an `nsec` in Brave. Hostname resolution and the `.alt` origin mapping
are in `SPACES-PROTOCOL.md`. Name syntax is in `spaces-names.md`.

This is a design log, not implemented.

## Scenario

- **Site:** `members@bitvocation`, served on a remote host running the Spaces
  nginx fork (same `ngx_http_validate_spaces_host` + `server_name` vhosts as
  the local tree). The vhost exists. Users type and see
  `http://members@bitvocation/`. Brave loads
  `http://members--bitvocation.alt/` so the handle has its own origin, and
  sends `Host: members@bitvocation`.
- **Visitor:** `paul@bitvocation`, who holds a login key in a LAN
  [Bunker46](https://bunker46.github.io/) instance reachable from the Brave
  machine.
- **Policy (either):**
  - any visitor with a currently valid Spaces handle, or
  - only handles whose space is in a list the site maintains, e.g.
    `@bitvocation`, `@ungovernable`.

The site must establish three things before serving content:

1. **Possession** — the visitor can sign with a key bound to
   `paul@bitvocation`.
2. **Validity** — the handle is still a real Spaces name (certificate chain
   / anchors), not transferred or expired.
3. **Policy** — the handle is allowed on this vhost.

A bare `X-User: paul@bitvocation` header is a claim, not proof. Anyone can
send it. RFC 6648 also deprecates new `X-` headers. Use a signed HTTP
authentication scheme instead.

## Roles

| Piece | Job |
|---|---|
| **Brave** | Resolve the site handle to an IP, isolate origins on `.alt`, send `Host: members@bitvocation`. On `401`, get a bunker signature and retry. No `nsec` in the browser. |
| **Bunker46** | Hold Paul’s login `nsec`. Speak [NIP-46](https://github.com/nostr-protocol/nips/blob/master/46.md). Sign a [NIP-98](https://github.com/nostr-protocol/nips/blob/master/98.md) `kind 27235` event. |
| **nginx (this vhost)** | Pick the site from `Host: members@bitvocation`. Optionally `auth_request` to a verifier. Does not speak NIP-46 and does not talk to Bunker46. |
| **Verifier (localhost beside nginx)** | Check `Authorization: Nostr`, map `pubkey` → `paul@bitvocation`, apply this vhost’s allow-list. |

The Bunker46 **browser extension** (`window.nostr`) cannot satisfy a
first-navigation `401`. Brave must intercept that itself.

SeedSigner / other air-gapped QR signers are deferred. Brave should still
expose a narrow “sign this `kind 27235` event” interface so a QR backend can
replace the bunker later.

## Keys

The certificate alone is not enough: it is public (relays already serve it).
Authentication needs a fresh signature over the site’s challenge.

Do **not** put the handle **ownership** key in Bunker46 if it can be avoided.
That key transfers the handle and updates the zone.

Preferred split:

- **Ownership key** — offline / later SeedSigner. Used to publish zone
  records.
- **Login key** — the `nsec` in Bunker46. Published on
  `paul@bitvocation` as a zone record (e.g. `auth-key` / Nostr pubkey). The
  verifier checks signatures against that record. Replacing the record
  revokes the login key without moving the handle.

A short-lived delegation signed by the ownership key is an alternative if
the zone cannot hold an arbitrary key record. Confirm the record type
against libveritas before relying on it.

## Bunker46 constraints (verified in `dsbaars/bunker46`)

- Pairing: `bunker://<signer-pubkey>?relay=wss://…&secret=…` (secret is
  single-use, ~10 minutes) or `nostrconnect://`.
- Transport is `kind 24133` over **Nostr relays**, NIP-44 encrypted. Brave
  does not open a WebSocket to the bunker HTTP port.
- Implemented RPCs: `connect`, `sign_event`, `ping`, `get_public_key`,
  nip04/nip44, `switch_relays`. There is no `sign_spaces` method. Use
  `sign_event` of a NIP-98 event.
- Permissions are default-deny and **per event kind**. A new connection can
  sign notes (`0`, `1`, `3`, `4`, `7`) and **cannot** sign `kind 27235` until
  the operator grants `sign_event:27235` in the dashboard.
- Client `perms` on `connect` are recorded as pending. They grant nothing
  until approved.
- After a kind is granted, later `sign_event` calls are signed automatically
  and logged. Per-visit consent belongs in Brave.
- Marketing mentions `auth_url` challenges; the RPC handler does not send
  them.
- `get_public_key` is not permission-gated once connected.
- `SafeRelayUrlSchema` allows only `wss://` and rejects localhost / RFC1918
  IPs. A LAN bunker still works through public relays (ciphertext only). A
  LAN relay must be advertised as a hostname (`wss://nostr.example.lan`),
  not `wss://192.168.x.x`.

Request only `sign_event:27235`. Do not ask for nip04/nip44 decrypt.

## Flow

```
0. Once:
   Paul imports the login nsec into Bunker46.
   Brave settings: paste bunker://, connect, request sign_event:27235.
   Bunker46 dashboard: approve that kind for the "Brave Spaces" connection.
   Brave calls get_public_key and binds that hex key to paul@bitvocation
   (manual for the demo; later a zone auth-key record).

1. User types http://members@bitvocation/
   Brave loads http://members--bitvocation.alt/
   Request: GET /   Host: members@bitvocation

2. nginx matches server_name members@bitvocation;
   auth_request has no Authorization → 401
   WWW-Authenticate: Nostr realm="members@bitvocation",
                     accept="@bitvocation @ungovernable"

3. Brave filters bound handles by accept → paul@bitvocation
   Prompt: "Sign in to members@bitvocation as paul@bitvocation?"
   sign_event of a kind 27235 event via the bunker

4. Retry:
   Authorization: Nostr <base64(signed kind 27235 event)>
   Host: members@bitvocation

5. Verifier:
   NIP-98 checks → pubkey maps to paul@bitvocation → handle still valid
   → space ∈ {@bitvocation, @ungovernable}
   200 + session cookie, or 403
```

### NIP-98 event

```json
{
  "kind": 27235,
  "content": "",
  "created_at": 1761300000,
  "tags": [
    ["u", "http://members@bitvocation/"],
    ["method", "GET"],
    ["space", "paul@bitvocation"],
    ["audience", "members@bitvocation"]
  ]
}
```

NIP-98 requires `u` to equal the absolute request URL. nginx and `Host` use
the **handle**, not `.alt`. Brave must sign

`http://members@bitvocation/` + path + query

not `http://members--bitvocation.alt/`. The verifier rebuilds the same
string from `$host` + `$request_uri`.

`space` and `audience` are optional extras the server MAY require so it does
not have to reverse-lookup every pubkey and so a signature cannot be replayed
onto another handle that happens to share a path.

NIP-98 suggests a 60s `created_at` window. Over public relays plus a bunker
hop, use **2–5 minutes** on the server.

After success, set an `HttpOnly; SameSite=Strict` host-only session cookie on
`members--bitvocation.alt` so the bunker is not hit on every subresource.
Re-verify handle validity on a schedule.

## Brave

A Spaces signer service, not the wallet keyring and not the Bunker46
extension.

**Pairing (once per profile)**

1. User pastes a `bunker://` URI from the Bunker46 connection page.
2. Brave generates a disposable client keypair (deleted on disconnect).
3. `connect` with the URI secret, `perms=sign_event:27235`, and metadata
   `{ name: "Brave Spaces", url: "brave://settings/web3" }`.
4. `get_public_key`, then `switch_relays`.
5. Bind that pubkey to `paul@bitvocation`.
6. If `sign_event:27235` is still pending, show “waiting for bunker
   approval” rather than hanging.

Bunker46 binds each connection to one `nsec`. Use a dedicated “Brave Spaces”
connection on the login key. Several bunker sessions can be added later (one
per handle).

**On 401 from a Spaces site**

- Parse `WWW-Authenticate`. Continue only for `Nostr` (optionally alias
  `Spaces`).
- Filter bound handles by `accept`. If the user has none, do not prompt and
  do not send an identity.
- Prompt once per site + handle. Remember “always allow this handle on this
  site”; make it revocable.
- Build the kind 27235 event (`u` = handle URL), `sign_event`, retry.
- Timeouts: ~60s the first time (permission may still be pending), ~15s
  after. Surface bunker errors such as
  `Permission denied for sign_event kind:27235`.
- After a session cookie is set, do not sign again until it expires or the
  user signs out.

**Stored in Brave:** client keypair, bunker pointer (signer pubkey + relays),
user pubkey ↔ handle map, per-site consent.

**Not stored:** any `nsec`, the ownership key.

## nginx (`members@bitvocation`)

Stock nginx rejects `@` in `Host`. The Spaces fork accepts `@space` and
`name@space` in `ngx_http_validate_spaces_host` and routes with ordinary
`server_name`. Unknown handles hit `default_server` and return **444**.

Open sites (`void@space`, `retro@space`) stay unchanged. Gated sites opt in
per handle. No further patches in `ngx_http_request.c` are required.

```nginx
# conf/spaces/members@bitvocation.conf
server {
    listen       80;
    server_name  members@bitvocation;

    auth_request /_spaces_auth;
    error_page 401 = @challenge;

    location = /_spaces_auth {
        internal;
        proxy_pass http://127.0.0.1:9090/verify;
        proxy_pass_request_body off;
        proxy_set_header Content-Length "";
        proxy_set_header Authorization $http_authorization;
        proxy_set_header Host $host;
        proxy_set_header X-Original-URI $request_uri;
        proxy_set_header X-Original-Method $request_method;
    }

    location @challenge {
        add_header WWW-Authenticate 'Nostr realm="members@bitvocation", accept="@bitvocation @ungovernable"' always;
        return 401;
    }

    root /var/www/members-bitvocation;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

`$host` is already the site identity. The verifier uses it as audience.

Verifier checks, in order:

1. No `Authorization: Nostr` → 401 + `WWW-Authenticate`.
2. Base64-decode the event.
3. `kind == 27235`, `created_at` fresh, `u` equals
   `http://$host$request_uri`, `method` matches, Schnorr `sig` matches
   `pubkey`.
4. Resolve `pubkey` → handle (prefer the `space` tag, then confirm that
   handle’s zone lists this pubkey).
5. Verify the handle’s Spaces certificate (stronger than Observed trust).
6. Policy: any valid handle, or space ∈ `{@bitvocation, @ungovernable}`.
7. 200 + session cookie, or **403** (signed in but not allowed). Do not use
   401 for a policy miss.

Example verifier config:

```yaml
audience: members@bitvocation
accept_spaces: ["@bitvocation", "@ungovernable"]  # or: any
nip98_max_age: 180s
session_ttl: 1h
reverify_after: 24h
```

## Bunker46 operator checklist

1. Import Paul’s **login** `nsec`.
2. Relays: public `wss://` both the bunker and Brave can reach, or a LAN
   relay with a hostname.
3. Create a connection named “Brave Spaces”, generate `bunker://`, paste
   into Brave within 10 minutes.
4. Grant **only** `sign_event:27235`.
5. Signing log should show `sign_event kind:27235` on each login.
6. Revoke that connection to cut Brave off without touching the `nsec`.
7. Protect the dashboard with TOTP or WebAuthn.

## HTTPS

This nginx currently listens on port 80 only. A NIP-98 gate over plaintext
is a LAN / demo only: a path attacker can relay the challenge, steal the
session cookie, and read the body. The bunker being on the LAN does not
protect the content connection.

Proper gating needs HTTPS, ideally with the TLS key bound to a record in
`members@bitvocation`’s zone (DANE-like). Then the signed event can include
a channel binding. Tracked separately from this design.

## First demo (minimal)

1. Remote nginx already has `server_name members@bitvocation;`. Add
   `auth_request` as above.
2. Verifier on that host: NIP-98 + hard-map Paul’s pubkey →
   `paul@bitvocation` + allow `@bitvocation` only. Skip full cert-chain
   verification at first.
3. Public relays + existing Bunker46; grant `sign_event:27235`.
4. Brave: settings field for `bunker://`, 401 intercept, one consent prompt,
   retry with `Authorization: Nostr` and `u` = `http://members@bitvocation/…`.

Zone `auth-key` records, multi-space allow-lists, and libveritas cert
verification are the next layer on the same header.
