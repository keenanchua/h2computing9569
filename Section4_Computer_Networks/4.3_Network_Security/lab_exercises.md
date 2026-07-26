# Unit 4.3 — Lab Exercises

This unit is mostly conceptual/scenario-based rather than code-heavy, matching how it's actually
assessed. One coding exercise (simple encryption demo) is included to connect the concept to
something hands-on.

---

### Exercise 1 (Guided) — Classify the threat

For each scenario, state whether it describes a worm, a virus, or a DoS attack, and justify:

(a) A malicious file spreads only when employees email an infected spreadsheet attachment to each
other and open it.
(b) An infected computer automatically scans the network and infects other vulnerable machines
without any user needing to do anything.
(c) A company's website becomes unreachable after receiving a massive, sudden surge of requests
from thousands of different IP addresses simultaneously.

<details><summary>Solution</summary>

(a) Virus — it requires the infected file to be shared and opened (user action) to spread.
(b) Worm — it self-replicates and spreads across the network automatically, without needing another
program or user action.
(c) (Distributed) Denial of Service attack — the surge of requests from many sources is designed to
overwhelm the server, preventing legitimate access; the "many different IP addresses" detail
specifically indicates it's distributed (DDoS).
</details>

---

### Exercise 2 — Firewall vs IDS vs IPS

A company experiences an attack where malicious traffic was allowed straight through their
firewall because it was disguised as normal web traffic on an allowed port, and no alert was raised
until real damage had already occurred. Explain what type of security system, in addition to the
firewall, would have provided earlier warning, and what additional system would have been needed to
automatically stop it rather than just alert.

<details><summary>Solution</summary>

An Intrusion Detection System (IDS) would have monitored traffic patterns for suspicious behaviour
even if it passed the firewall's port-based rules, and raised an alert once suspicious activity was
detected — addressing the "no alert was raised" gap. However, an IDS alone only detects and alerts;
it does not block traffic automatically. To automatically stop the malicious traffic in real time
(rather than relying on a human to respond to the alert), an Intrusion Prevention System (IPS)
would be needed, since it can actively block detected malicious traffic as part of its function.
</details>

---

### Exercise 3 — Match the mechanism to the security goal

Match each scenario to the primary security mechanism (encryption, digital signature, or
authentication) that addresses it:

(a) Ensuring only the account owner can log in, even if someone else knows the username.
(b) Ensuring a downloaded software update genuinely came from the real publisher and wasn't tampered
with.
(c) Ensuring that even if a message is intercepted during transmission, its contents cannot be read.

<details><summary>Solution</summary>

(a) Authentication (e.g. requiring a password, and ideally multi-factor authentication).
(b) Digital signature (verifies authenticity of the sender and integrity of the content).
(c) Encryption (protects the confidentiality of the message's content).
</details>

---

### Exercise 4 — Simple encryption demo (coding)

Implement a basic Caesar-cipher-style encryption/decryption pair in Python (reusing Unit 3.2's
character-encoding skills) to demonstrate the *concept* of encryption (this is a simplified teaching
demonstration, not a secure real-world encryption scheme).

<details><summary>Solution</summary>

```python
def encrypt(message, shift):
    result = ""
    for char in message:
        if char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            result += chr((ord(char) - base + shift) % 26 + base)
        else:
            result += char
    return result

def decrypt(ciphertext, shift):
    return encrypt(ciphertext, -shift)

message = "Meet at midnight"
encrypted = encrypt(message, 5)
decrypted = decrypt(encrypted, 5)
print("Original: ", message)
print("Encrypted:", encrypted)
print("Decrypted:", decrypted)
```
Discussion: this demonstrates the *concept* of turning readable plaintext into unreadable ciphertext
and back with a shared key (the shift value) — but a Caesar cipher is trivially breakable and is not
representative of real, secure encryption algorithms used in practice.
</details>

---

### Exercise 5 (Independent, harder) — Design a layered security scenario

A school wants to protect its online student portal (built using the skills from Unit 4.2) which
stores personal data (Unit 3.3/PDPA) including grades and contact details. Propose a layered set of
security measures covering: threat protection (firewall/IDS/IPS), data protection (encryption), and
access control (authentication), explaining what each measure specifically protects against in this
scenario.

*(No solution provided — self-check design exercise, deliberately combining Units 3.3, 3.4, 4.2 and
4.3 into one applied scenario, similar in spirit to how a real exam question might integrate
multiple units.)*
