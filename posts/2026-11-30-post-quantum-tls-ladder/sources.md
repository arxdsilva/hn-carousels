# Sources

- **Structure:** ladder (Monday default)
- **Angle:** good: a CDN that negotiates hybrid post-quantum TLS (the CDN-to-origin hop can stay classical), better: OpenSSL 3.5+ on your own origin with strict certificate checks (SSH and internal traffic unchanged), best: hybrid key exchange on TLS, SSH and internal links (needs an inventory of every encrypted path).
- **HN thread:** https://news.ycombinator.com/item?id=50693569 (328 points, 174 comments, #8 on the front page, 2026-11-30 07:03 America/Edmonton)
- **Article:** [Post-quantum encryption adoption](https://radar.cloudflare.com/post-quantum) by Cloudflare Radar (radar.cloudflare.com). The page returned HTTP 403 to every fetch, so no fact comes from it directly.
- **Image:** none (the page couldn't be fetched); slide 1 uses a number panel.

## Facts used
- 28.7% of origins support post-quantum key exchange: quoted from the Radar page by a developer in the discussion, not read directly.
- Radar's page has a domain lookup at the bottom; it reported ycombinator.com:443 using X25519MLKEM768 (discussion).
- Many Cloudflare customers run Flexible mode (plain HTTP to the origin) or Full without strict certificate checks (discussion).
- Hybrid over pure ML-KEM: several developers argued lattice schemes are less well understood than ECC and factoring, and that non-hybrid migration is a mistake (discussion).
- One developer disabled non-hybrid key exchange on a site with ~400 daily users and saw no negotiation problems except from bots (discussion; not used in the slides).

## General knowledge (not from the source)
- "Store now, decrypt later" as the reason to move before quantum computers exist.
- OpenSSL 3.5 offers X25519MLKEM768 by default; OpenSSH 10 defaults to mlkem768x25519-sha256; `openssl s_client -groups X25519MLKEM768` and `ssh -Q kex` as checks.
