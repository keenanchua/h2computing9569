# Unit 3.4 — Lab Exercises

These are discussion/writing exercises rather than coding tasks — treat each as a timed short-essay
practice (aim for structured paragraphs, not bullet lists, when writing your real exam answers).

---

### Exercise 1 (Guided) — Structuring a discussion answer

**Scenario:** A retail company uses facial recognition cameras in its stores to identify repeat
shoplifters, but the system also captures and analyses the faces of all customers, including those
never suspected of any wrongdoing.

Using the four-part structure from the tutorial (identify issue → explain impact/mechanism →
consider multiple perspectives → reasoned conclusion), write a short paragraph discussing this
scenario.

<details><summary>Sample answer (model structure, not the only valid answer)</summary>

The core issue here is privacy: the system collects biometric data (facial images) from every
customer, not just suspected shoplifters, meaning innocent individuals' data is captured and
processed without specific suspicion or, likely, explicit consent. From the retailer's perspective,
this technology reduces theft-related losses and can be framed as protecting the business and,
indirectly, keeping prices lower for all customers. From the customer's perspective, however, being
subjected to biometric surveillance without clear knowledge or consent raises concerns about how
long this data is kept, who else might access it, and whether it could be misused (e.g. shared with
third parties or used for purposes beyond loss prevention) — concerns directly relevant to
PDPA-style obligations around purpose limitation and consent. On balance, while the business
interest is legitimate, a proportionate approach — such as limiting data retention, being
transparent with customers via clear signage, and processing only against a specific watchlist
rather than storing all faces — would better balance security needs against individual privacy.
</details>

---

### Exercise 2 — Distinguish ethical from legal

For each scenario, state whether the issue described is primarily ethical, legal, or both, and
justify briefly: (a) a company complies with all PDPA requirements but sells anonymised user
browsing habits to advertisers without users realising this is happening; (b) a programmer copies a
competitor's source code and sells it as their own product.

<details><summary>Sample answer</summary>

(a) Primarily ethical (though it may also raise legal questions depending on exact anonymisation and
disclosure practices) — the company may be technically compliant with the letter of data protection
law, but arguably fails the spirit of transparency and informed consent that users would reasonably
expect, especially if the practice isn't clearly disclosed. (b) Both — copying and reselling
another's source code without permission is typically both illegal (violating copyright/intellectual
property law) and unethical (dishonest misrepresentation of authorship), making this a case where
legal and ethical issues clearly overlap.
</details>

---

### Exercise 3 — Multiple perspectives

**Scenario:** An AI-based hiring tool is found to rank candidates from certain postal codes lower on
average, correlating with lower-income neighbourhoods, even though postal code isn't an explicit
input to the model.

Identify at least two distinct stakeholders affected by this scenario and explain the issue from
each perspective.

<details><summary>Sample answer</summary>

Job applicants from affected neighbourhoods: they may be unfairly disadvantaged in hiring outcomes
due to a pattern the AI learned indirectly (e.g. via correlated features like address-adjacent data,
even without postal code as a direct input) — a form of algorithmic bias that perpetuates existing
socioeconomic inequality. The hiring company: it may have adopted the tool believing it to be
objective and efficient, and now faces reputational and possibly legal risk (depending on local
anti-discrimination law) once the bias is discovered, alongside the practical cost of redesigning or
replacing the system.
</details>

---

### Exercise 4 (Independent) — Write your own extended answer

Choose one issue area from the tutorial (digital divide, automation and employment, cybercrime, or
bias in algorithms) and write a full extended-response answer (150–200 words) to the question:
"Discuss the social and economic implications of this issue, considering the perspectives of at
least two different stakeholders."

*(No solution provided — self-check exercise. Compare your structure against Exercise 1's model:
issue identification, mechanism/impact, multiple perspectives, reasoned conclusion.)*

---

### Exercise 5 (Independent, harder) — Cross-topic scenario

**Scenario:** A school builds a mobile app (Unit 4.2) storing student attendance and health
declarations in an SQL database (Unit 3.3), and later a staff member's laptop containing an
unencrypted local copy of this database is stolen.

Write an extended answer discussing: what went wrong from a data protection perspective, what PDPA
principles are relevant, and what technical and organisational measures could have prevented or
mitigated the impact of this incident.

*(No solution provided — deliberately cross-topic exercise tying together Units 3.3's PDPA content,
Unit 3.4's ethics/impact content, and Unit 4.3's security concepts, mirroring how real exam
scenarios sometimes span multiple units.)*
