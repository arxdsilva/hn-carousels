# Sources

- **Structure:** ladder (Monday default)
- **Angle:** good: auto-update every remote-access client (attackers can diff the patch), better: accept connections only from known partners (a compromised partner still gets in), best: no remote client running by default (someone has to start each session).
- **HN thread:** https://news.ycombinator.com/item?id=50793983 (140 points, 31 comments, #1 on the front page, 2026-12-07 07:02 America/Edmonton)
- **Article:** [Critical Vulnerability Chain in TeamViewer Clients (TV-2026-1017)](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) by TeamViewer (teamviewer.com)
- **Image:** none. The page's og:image is only the TeamViewer logo, so slide 1 and linkedin.png use the dark panel.

## Facts used
- CVSS 3.1 base score 10.0 (Critical); a chain that could let an attacker execute code on affected devices over a network; reported through TeamViewer's bug bounty; no indication of exploitation (bulletin).
- Fixed in 15.84.7 on desktop; technical details withheld until users update (bulletin).
- Server-side stopgap: affected versions only accept connections from partners that connected before (bulletin).
- TeamViewer recommends automatic updates and, if you can't update, stopping the TeamViewer apps and services; says the time from patch to first attacks keeps getting shorter (bulletin).
- An AI agent can diff across the update to find how the RCE works, so withholding details matters less (discussion).
- Use the browser version instead of installed apps (discussion; not used).

## General knowledge (not from the source)
- TeamViewer QuickSupport, Windows Quick Assist and Chrome Remote Desktop's one-time access code as on-demand support tools.
