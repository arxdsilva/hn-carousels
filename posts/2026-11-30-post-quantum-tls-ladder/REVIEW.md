# Review before posting

- [ ] Number: 28.7% of origins support post-quantum key exchange. It comes from a developer quoting the Radar page (the page blocked every fetch here). Check it on radar.cloudflare.com/post-quantum before posting; it's on slide 1, the panel, linkedin.txt and x.txt.
- [ ] Slide 1 says "Your own server probably doesn't." That follows from the 28.7% figure; fine as a stance?
- [ ] General knowledge, not from the source: OpenSSL 3.5+ offers the hybrid (X25519MLKEM768) by default; OpenSSH 10 supports/defaults to mlkem768x25519-sha256. Double-check the version numbers.
- [ ] Tool names in the LinkedIn rule are general knowledge: Cloudflare Radar's domain lookup, `openssl s_client -groups X25519MLKEM768`, `ssh -Q kex`. Swap for what you'd actually use.
- [ ] "My rule: hybrid, never ML-KEM alone" in linkedin.txt is written in your voice. Confirm it's a rule you hold.
- [ ] linkedin.txt says "#8 on HackerNews this weekend". It was #8 at 07:03 Monday; adjust if you post later.
- [ ] No image: the source page returned 403, so slide 1 and linkedin.png use the dark panel.
- [ ] x_extra.txt post 1 (Apple account suspension) is a precondition stance ("no support ticket saves an app business on one account"). Agree?
- [ ] No companion blog post this run: the routine skips the blog when the article can't be fetched.
