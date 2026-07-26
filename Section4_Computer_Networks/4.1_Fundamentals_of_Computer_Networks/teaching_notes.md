# Unit 4.1 — Teaching Notes

## Suggested pacing (~5 periods of 1hr)

1. **Period 1:** LAN/WAN/intranet/internet structure — use the school's own network as a live,
   relatable example (their own school likely has a LAN, possibly VPN/WAN links to other campuses).
2. **Period 2:** IP addressing and DNS — a live `nslookup`/`ping` demo (if permitted by school IT
   policy) makes this concrete rather than abstract.
3. **Period 3:** Protocols and packet-switching — the "why do we need agreed rules" framing works
   well as a discussion starter (e.g. what if every phone manufacturer used a different charging
   plug — draw the protocol analogy explicitly).
4. **Period 4:** Client-server architecture — connect explicitly forward to Unit 4.2 (the web app the
   students will build is a live example of this architecture).
5. **Period 5:** Socket programming — hands-on server/client pair exercises (Exercise 1–3);
   consolidation.

## Common student misconceptions

- **DNS is confused with the actual internet addressing system.** Students sometimes say "DNS is
  how computers are addressed" — correct this: IP addresses are the addressing system; DNS is a
  translation/lookup service on top of it.
- **Packet-switching as "sending the whole file at once but through pieces of wire."** The key
  conceptual leap is that packets are routed *independently* and may take *different paths* — not
  just that data is chunked.
- **Encode/decode errors in socket programming.** Almost every student will hit a `TypeError` from
  forgetting `.encode()`/`.decode()` at least once — treat this as an expected, useful debugging
  experience rather than something to avoid entirely; the error message itself teaches the
  string-vs-bytes distinction effectively.
- **"Iterative" being confused with "slow" or "bad."** Students sometimes think iterative servers
  are simply an inferior design rather than understanding it's a specific, simpler architecture with
  a real trade-off (simplicity vs concurrent client handling) — self-assessment Q5 targets this
  directly.

## Board-work tips

- Draw the DNS lookup → IP connection → HTTP request/response sequence as a numbered step-by-step
  diagram on the board before introducing any code — students should be able to narrate this
  sequence from memory before typing a single line of socket code.
- For socket programming, run the server and client live side-by-side (two terminal windows visible
  simultaneously, e.g. via a split screen or projector) so students see the accept/connect handshake
  happening in real time.

## Assessment/delivery notes

- This unit is the conceptual foundation for Unit 4.2's web application work — do not compress it
  just to get to the "more exciting" Flask content; a shaky grasp of client-server architecture here
  causes confusion later when debugging why a Flask app isn't responding as expected.
- Given-server-write-client (and vice versa) questions like self-assessment Q4 are a recurring
  9569-style question format — prioritise fluency with both directions of this pairing exercise.
