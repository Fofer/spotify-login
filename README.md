# spotify-login

A static page that finishes a Spotify login for a device on a home network.

Spotify only sends a login back to an HTTPS address, but the device that started the login lives at a
home-network address. So Spotify redirects here, and this page forwards the phone to the device at
`http://<device>:<port>/callback`, taking the address from the login's `state` parameter.

- It only forwards to private network addresses (10.x, 172.16–31.x, 192.168.x).
- It stores nothing and sends nothing anywhere else.
- The login code is useless on its own: the PKCE verifier needed to use it never leaves the device.

Published with GitHub Pages at https://fofer.github.io/spotify-login/. Every Spotify app used with it
must list that exact address under **Redirect URIs**. Used by TuneBox.
