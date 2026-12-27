# Matrix (Conduit) operations

Self-hosted Matrix homeserver: **Conduit** at `https://conduit.kudofools.dev` (deployment lives in the `matrix-conduit` repo, Flux wiring in `clusters/default/matrix-conduit.yaml`). Element Web at `https://element.kudofools.dev`.

Reference: [Conduit configuration](https://docs.conduit.rs/configuration.html), Conduit admin source.

## Admin room

- The **first registered user** on the server is the admin.
- The admin room is a room with `@conduit:conduit.kudofools.dev`; its alias is `#admins:conduit.kudofools.dev`. **Membership in that room = admin.**
- Admin commands are sent as chat messages; the bot replies in the room. Format:
  ```
  @conduit:conduit.kudofools.dev: <command> [args]
  ```
  (in practice a bare `reset-password <user>` message in the room works — the bot treats messages there as commands).

Useful commands:

| Command | Purpose |
|---|---|
| `help` | List all commands |
| `list-local-users` | List local accounts |
| `reset-password <username>` | Generate a new random password for the user and reply with it; also **reactivates** a deactivated account |
| `create-user <username> [password]` | Create an account; password is generated and printed if omitted; no device is created |
| `deactivate-user <@user:server>` | Deactivate an account |
| `allow-registration true\|false` | Temporarily toggle registration without a restart |
| `show-config` | Print the effective config |

## Recover a forgotten password (still logged in)

1. In Element, open the admin room (room with the `@conduit` bot).
2. Send:
   ```
   reset-password <yourusername>
   ```
3. The bot replies `Successfully reset the password for user @you:conduit.kudofools.dev: <new-password>`.
4. Log in with that password, then optionally set your own in Element → Settings → Account → **Change password** (enter the generated one as the current password).

## Locked out entirely (emergency password)

If you cannot access the admin room (lost session, not the first user, etc.):

1. Add to the `[global]` section of the Conduit config (`conduit-config` ConfigMap in the `matrix-conduit` repo, `clusters/default/configmap.yaml`):
   ```toml
   emergency_password = "<long-random-password>"
   ```
2. Push / restart Conduit, then log in as `@conduit:conduit.kudofools.dev` with that password.
3. From there: run `reset-password <yourusername>` or invite your account back into the admin room.
4. **Remove the `emergency_password` afterwards and restart.**

## Notes

- `allow_registration = true` with a registration token in this deployment; the admin bot commands above bypass registration entirely.
- Conduit stores data in RocksDB on the `conduit-data-pvc` volume; media retention is configured in the `conduit-config` ConfigMap.
- Password reset via email is not configured (no SMTP); use the admin room or the emergency password.
