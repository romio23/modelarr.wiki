# Users and security

🇳🇱 Nederlands: [Gebruikers en beveiliging](NL-Gebruikers-en-beveiliging) · [Back to Home](Home)

## Users and access

Without accounts, anyone with access to the address can do everything (the app warns about that). First create your own
**administrator account** under Settings → Users; from that moment on everyone has to log in. After that you can add **guests**, for example acquaintances who may use your collection:
- **Administrator:** everything.
- **Guest (viewer):** view, search and filter the library, and (set per guest) download models and open them in the slicer. A guest cannot change
  or manage anything, and does not see notes, print log, favorites or the file paths on your disk. Without download permission a guest only sees the thumbnails.
  Guest downloads appear with their name in Activity → History.
- **Email address (optional):** you can store an email address with an account; logging in then also works with that address. The app does not send email itself (no mail server is configured).
- **Security:** passwords are stored encrypted (at least 8 characters), after 5 failed attempts logging in is blocked for 10 minutes (per address), the session cookie
  cannot be read by scripts and requests from other websites are refused. If you change a password or disable an account, the running session expires immediately.
  You cannot delete or demote the last administrator; "Delete all accounts" turns logging in off again.
- **Sharing on the internet:** only do that via HTTPS (for example your NAS's reverse proxy), because without HTTPS passwords travel unencrypted.
  Behind a reverse proxy all users show the same address, so the block after failed attempts then applies to everyone together.
- **Existing login:** a previously configured single login automatically becomes an administrator account on update. `AUTH_USER`/`AUTH_PASS` create an administrator at first start
  if there are no accounts yet. The API key (header `X-Api-Key`) grants administrator rights for integrations; signed download links keep working for 10 minutes without logging in.

## Safe by default

By default the app only indexes: renaming files or moving them to the trash must be turned on per root folder
(Settings → Media management, or `ALLOW_ORGANIZE=1`). The display name, notes and so on in the database can always be changed.
If you also mount your volume `:ro`, the app can do nothing at all to your files.
If the config folder (with the SQLite database) is on a network share (NFS/SMB), the app warns you: SQLite is unreliable there.
