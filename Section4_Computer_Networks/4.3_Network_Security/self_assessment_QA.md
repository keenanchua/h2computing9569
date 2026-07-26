# Unit 4.3 — Self-Assessment Questions

**Format note:** Original, exam-style questions matching 9569's learning outcomes and command-word
conventions. Not taken from real past papers.

---

**Q1 (AO1, 2 marks).** Distinguish between a worm and a virus.

<details><summary>Answer</summary>

A worm is self-replicating malware that spreads across a network automatically, without needing to
attach to another program or requiring user action. (1 mark) A virus attaches itself to a
legitimate program or file and spreads only when that infected program/file is run or shared,
typically requiring some user action to propagate. (1 mark)
</details>

---

**Q2 (AO1, 3 marks).** Explain the difference between an Intrusion Detection System (IDS) and an
Intrusion Prevention System (IPS), including one limitation of each.

<details><summary>Answer</summary>

An IDS monitors network/system activity for suspicious patterns and alerts administrators when a
potential intrusion is detected, but does not take action to stop it itself — its limitation is that
a timely response still depends on someone (or something else) acting on the alert. (1.5 marks) An
IPS similarly detects suspicious activity but takes automatic action to block or stop it in real
time — its limitation is that a false positive (incorrectly flagging legitimate traffic as
malicious) can disrupt normal use, since it acts automatically without human confirmation. (1.5
marks)
</details>

---

**Q3 (AO2, 3 marks).** A company's firewall is configured to block all traffic except on port 443
(used for secure web traffic). An attacker sends malicious data disguised as normal traffic on port
443, and it passes through undetected. Explain why the firewall did not stop this attack, and
suggest what type of system could help detect it.

<details><summary>Answer</summary>

A firewall's rules are typically based on criteria like port numbers, IP addresses, or protocols —
it generally does not deeply inspect the actual content of traffic it's configured to allow through,
so traffic disguised to look legitimate on an allowed port can pass through without being flagged.
(2 marks) An Intrusion Detection System (IDS), which monitors traffic patterns and content for
suspicious behaviour beyond simple port/IP rules, could help detect this kind of disguised attack
and alert administrators. (1 mark)
</details>

---

**Q4 (AO1, 3 marks).** Explain the difference between encryption and a digital signature, in terms
of what each protects.

<details><summary>Answer</summary>

Encryption transforms data into an unreadable form (ciphertext) so that its content remains
confidential — unreadable to anyone without the correct decryption key, even if intercepted. (1.5
marks) A digital signature verifies the authenticity and integrity of a message or document —
confirming it genuinely came from the claimed sender and has not been altered — but does not by
itself make the content unreadable to others. (1.5 marks)
</details>

---

**Q5 (AO2/AO3, 6 marks — extended).** An online banking system needs to ensure: (a) only the
account owner can access their account, (b) transaction data cannot be read if intercepted during
transmission, and (c) a transaction confirmation genuinely came from the bank and wasn't altered.
For each requirement, name the security mechanism that primarily addresses it, and briefly justify.

<details><summary>Answer</summary>

(a) Authentication — verifies the identity of the person attempting to access the account (e.g. via
password, and ideally multi-factor authentication combining a password with a one-time code), so
that only the genuine account owner is granted access. (2 marks)

(b) Encryption — transforms the transaction data into ciphertext during transmission, so that even
if intercepted, its content cannot be understood without the correct decryption key, protecting
confidentiality. (2 marks)

(c) Digital signature — verifies that the transaction confirmation genuinely originated from the
bank and has not been tampered with since being sent, protecting authenticity and integrity rather
than confidentiality. (2 marks)
</details>
