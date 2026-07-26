# Unit 4.3 — Network Security

**Syllabus refs:** 4.3.1–4.3.3
**Learning outcome:** Understand computer network security in terms of threats, protection
mechanisms and secure access.

## 1. Threats: malware and DoS attacks (4.3.1)

- **Malware** is malicious software designed to damage, disrupt, or gain unauthorised access to a
  system. Two examples the syllabus names:
  - **Worms**: self-replicating malware that spreads across networks *without* needing to attach to
    another program or require user action to propagate — it can spread automatically once it
    infects a system connected to a network.
  - **Viruses**: malware that attaches itself to a legitimate program/file and spreads when that
    infected program/file is run or shared — typically requires some user action to propagate
    (e.g. opening an infected attachment).
- **Denial of Service (DoS) attack**: an attempt to overwhelm a server/network with excessive
  traffic or requests, so that it cannot respond to legitimate users' requests — effectively making
  a service unavailable. A **Distributed** DoS (DDoS) attack does this from many sources
  simultaneously, making it harder to block.

## 2. Protection mechanisms: firewall, IDS, IPS (4.3.2)

- **Firewall**: monitors and filters incoming/outgoing network traffic based on a set of rules
  (e.g. blocking traffic from a specific IP address, or on a specific port), acting as a barrier
  between a trusted internal network and an untrusted external network (like the internet).
  *Limitation*: a firewall generally can't detect malicious content hidden within traffic it's
  configured to allow through (e.g. an attack disguised as normal, permitted web traffic), and
  offers little protection against threats already inside the network.
- **Intrusion Detection System (IDS)**: monitors network traffic or system activity for suspicious
  patterns and *alerts* administrators when a potential intrusion is detected. *Limitation*: it only
  detects and alerts — it doesn't automatically block or stop the intrusion itself, so a timely
  human/automated response is still needed afterward.
- **Intrusion Prevention System (IPS)**: similar to an IDS but takes automatic action to *block* or
  stop detected malicious traffic in real time, not just alert. *Limitation*: because it actively
  blocks traffic automatically, a false positive (wrongly flagging legitimate traffic as malicious)
  can disrupt normal, legitimate use — a trade-off between security and availability.

## 3. Encryption, digital signatures, authentication (4.3.3)

- **Encryption**: transforms readable data (plaintext) into an unreadable form (ciphertext) using a
  key, so that even if data is intercepted during transmission or accessed without authorisation, it
  cannot be understood without the correct decryption key. Protects **confidentiality**.
- **Digital signature**: a cryptographic mechanism that verifies the authenticity and integrity of a
  message/document — confirming it genuinely came from the claimed sender and hasn't been altered
  since being signed. Protects **authenticity and integrity**.
- **Authentication**: the process of verifying that a user (or system) is genuinely who/what they
  claim to be before granting access — e.g. via passwords, biometrics, or multi-factor
  authentication (combining more than one verification method, such as a password plus a one-time
  code sent to a phone). Protects **access control**.

Together, these three mechanisms address different aspects of "is this data safe, genuine, and
accessed only by the right people?" — a common exam pattern is to give a scenario and ask which
specific mechanism(s) address it.

## Common pitfalls

- Confusing a worm (self-replicating, spreads without needing another program/user action) with a
  virus (attaches to a program/file, needs that file to be run/shared to spread).
- Describing IDS as if it blocks attacks — it only detects and alerts; IPS is the one that actively
  blocks.
- Thinking a firewall alone is a complete security solution — it has specific, statable limitations
  (can't inspect all allowed traffic deeply, doesn't stop insider threats).
- Confusing encryption (protects confidentiality of data content) with a digital signature (protects
  authenticity/integrity — proving who sent it and that it wasn't altered) — these solve different
  problems and are often used together, not interchangeably.
- Treating authentication and encryption as the same thing — authentication verifies *identity*;
  encryption protects *data content* from being read by unauthorised parties.
