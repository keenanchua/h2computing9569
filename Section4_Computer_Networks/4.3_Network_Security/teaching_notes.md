# Unit 4.3 — Teaching Notes

## Suggested pacing (~3 periods of 1hr)

1. **Period 1:** Malware types (worm vs virus) and DoS/DDoS attacks — use news-style scenarios
   (Exercise 1 style) as classification practice.
2. **Period 2:** Firewall/IDS/IPS — their specific limitations, using the "layered defence, no
   single tool is complete" framing.
3. **Period 3:** Encryption, digital signatures, authentication — the "confidentiality vs
   authenticity/integrity vs access control" three-way distinction; consolidation and
   self-assessment.

## Common student misconceptions

- **Worm/virus conflation.** Students often use these terms interchangeably in casual speech; drill
  the specific distinguishing feature (self-replicating and spreads independently vs requires
  attachment to a file/program and user action).
- **"Firewall = complete security."** Reinforce specific, statable limitations rather than a vague
  "firewalls aren't perfect" — the exam rewards precise reasoning like self-assessment Q3's
  disguised-traffic scenario.
- **IDS/IPS confusion.** The names are easy to mix up — anchor it as "Detection *only alerts*;
  Prevention *actually blocks*" as a fixed verbal hook.
- **Encryption vs digital signature vs authentication — treating all three as generically "security
  stuff."** These protect three genuinely different things (confidentiality; authenticity/integrity;
  identity/access) — self-assessment Q5's three-part scenario is designed exactly to force this
  distinction, and is a strong template for revision.

## Board-work tips

- Build a simple table on the board mapping each mechanism to the specific question it answers:
  firewall → "should this traffic be let through at all?"; IDS → "does this look suspicious?"; IPS →
  "should this be actively blocked right now?"; encryption → "can only the intended recipient read
  this?"; digital signature → "did this really come from who it claims, unaltered?"; authentication
  → "are you really who you say you are?" Keep this table visible throughout the unit.
- Use the Caesar cipher exercise as a concrete, hands-on anchor for the otherwise abstract concept of
  encryption — but explicitly flag its simplicity/insecurity so students don't walk away thinking
  real encryption works this way.

## Assessment/delivery notes

- This unit closes the entire syllabus — a strong final lesson connects back across all four
  sections: Section 1's algorithms/structures, Section 2's programming/testing discipline, Section
  3's database/PDPA content, and Section 4's networking/web-app/security content, showing how a
  single real system (e.g. the school portal used as a running example across Unit 4.2's exercises)
  draws on all of them together.
- Exam questions in this unit are almost always scenario-based rather than pure definition recall —
  prioritise practice with realistic scenarios (as in the self-assessment questions here) over rote
  memorisation of definitions alone.
