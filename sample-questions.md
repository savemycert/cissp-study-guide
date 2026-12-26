# CISSP Sample Questions with Answers

20 worked practice questions for the **ISC2 Certified Information Systems Security Professional (CISSP)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CISSP practice questions](https://www.savemycert.com/practice/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide) on SaveMyCert.

## Question 1

*Security Governance and Risk Management*

**What is the status of the ISC2 Code of Ethics for a person who holds the CISSP?** Choose one.

- **a.** A condition of keeping the certification
- **b.** A voluntary guide that members may adopt
- **c.** A legal duty enforced by national regulators
- **d.** A duty that applies in security job roles

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The Code's preamble says strict adherence to the Code is a condition of certification, so it binds every holder for as long as they hold the credential.
- **b** ❌ The Code is not optional. ISC2 calls its canons mandatory and makes adherence a condition of certification.
- **c** ❌ The Code is enforced by ISC2 through its ethics complaint process, not by any government regulator.
- **d** ❌ The Code binds the certified person, not a job title. It applies whatever role the holder is working in.

**The concept.** The ISC2 Code of Ethics binds every certified member: adherence is a condition of certification.

**Why this is correct.** The preamble ends: strict adherence to this Code is a condition of certification. That makes it mandatory for every holder, whatever their job. It is not a law, so regulators do not enforce it; ISC2 does, through its complaint procedure, and a knowing violation can cost the member the certification.

**How to reason it out**

1. Recall the last sentence of the Code's preamble.
2. Note who enforces the Code: ISC2, not a government.
3. Note that it binds the certified person in every role, not only in security jobs.

> **Exam tip:** Hold the credential, follow the Code: adherence is a condition of certification.

</details>

📖 Learn this topic: [CISSP Professional Ethics: The ISC2 Code, Organizational Ethics and AI Ethics](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-professional-ethics-and-ai-ethics/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 2

*Security Governance and Risk Management*

**A CISSP mentors new analysts and helps a local chapter review its study material. Which ISC2 canon does this activity MOST directly support?** Choose one.

- **a.** Provide diligent and competent service to principals
- **b.** Advance and protect the profession
- **c.** Protect society, the common good and the infrastructure
- **d.** Act honorably, honestly, justly, responsibly and legally

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The third canon concerns service to employers and clients. Mentoring and chapter work serve the profession, not a principal.
- **b** ✅ Mentoring newcomers and improving the profession's shared material is the work the fourth canon describes.
- **c** ❌ The first canon concerns public safety and trust. The activity helps people indirectly, but its direct aim is the profession.
- **d** ❌ The second canon governs how the member behaves in any activity. It does not name building up the profession as its purpose.

**The concept.** The four canons and what each one covers.

**Why this is correct.** The fourth canon, advance and protect the profession, covers raising others into the field and improving its body of knowledge. The second canon describes the manner of all conduct, the third names service to principals, and the first names society and infrastructure; none of them is about growing the profession.

**How to reason it out**

1. Ask who benefits directly: the profession and those entering it.
2. Match that beneficiary to the canon that names it.
3. Set aside canons whose beneficiary is society or a principal.

> **Exam tip:** Mentoring, teaching and improving the field's material serve the fourth canon.

</details>

📖 Learn this topic: [CISSP Professional Ethics: The ISC2 Code, Organizational Ethics and AI Ethics](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-professional-ethics-and-ai-ethics/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 3

*Security Governance and Risk Management*

**A contractor opens a payroll file he is not cleared to see but changes nothing. Which security property was violated?** Choose one.

- **a.** Confidentiality
- **b.** Integrity
- **c.** Non-repudiation
- **d.** Authenticity

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Confidentiality preserves authorized restrictions on access and disclosure. Someone without clearance reading the file is unauthorized disclosure.
- **b** ❌ Integrity is lost when data is improperly modified or destroyed. The contractor changed nothing, so the data is still accurate and complete.
- **c** ❌ Non-repudiation is proof that a party sent or received information, so neither can deny it. No one is denying an action here; the file was read by someone not cleared to see it.
- **d** ❌ Authenticity is about data or a source being genuine and verifiable. The file is still the genuine payroll file; the problem is who read it.

**The concept.** Confidentiality: preserving authorized restrictions on access to and disclosure of information.

**Why this is correct.** Reading data without authorization is a disclosure, and disclosure is the opposite of confidentiality. Nothing was altered, so integrity holds, and authorized users still have the file, so availability holds.

**How to reason it out**

1. Ask what happened to the data: it was read, not changed or made unusable.
2. Unauthorized reading is disclosure.
3. Disclosure violates confidentiality.

> **Exam tip:** Read by the wrong person = confidentiality; changed = integrity; unusable = availability.

</details>

📖 Learn this topic: [CISSP Security Concepts: CIA Triad, Authenticity and Non-Repudiation](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-cia-triad-security-concepts/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 4

*Asset Security*

**What is the main purpose of classifying an organization's information?** Choose one.

- **a.** To apply one common baseline of security controls to the organization's assets
- **b.** To protect each asset in proportion to its value and sensitivity
- **c.** To record which department created and maintains each information asset
- **d.** To decide which employees should be granted a formal security clearance

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A single baseline for everything is what classification exists to avoid: it over-protects low-value data and may under-protect the most sensitive.
- **b** ✅ Classification groups information by the harm its loss would cause, so the organization can spend more protection where the harm is greater and less where it is small.
- **c** ❌ Recording origin and maintenance is inventory and ownership work. A classification level says how much protection the information needs, not where it came from.
- **d** ❌ Clearances are personnel decisions. Classification labels the information; access then depends on clearance and need to know, which are separate controls.

**The concept.** Information classification exists so that protection matches the value and sensitivity of the information.

**Why this is correct.** Classification sorts information into levels defined by the impact of its disclosure, alteration or loss. Each level then carries handling and control requirements, so the organization protects valuable information strongly and avoids paying for heavy controls on information that does not need them. Recording who created data, applying one baseline everywhere, or granting clearances are different activities.

**How to reason it out**

1. Ask what decision a classification level enables.
2. Recognise that levels map to required controls.
3. Rule out answers that describe inventory, uniform baselines or personnel clearance.

> **Exam tip:** Classify to protect in proportion: more value, more control.

</details>

📖 Learn this topic: [CISSP Data Classification and Asset Classification: Levels, Owners, FIPS 199 and Criticality](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-data-classification-asset-classification/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 5

*Asset Security*

**A data owner is choosing a classification level for a new dataset. Which factor should carry the MOST weight in that decision?** Choose one.

- **a.** The extra cost of storing the dataset under a higher level's required controls
- **b.** The number of employees who currently need to read the data for their work
- **c.** The harm the organization would suffer if the data were disclosed or altered
- **d.** The classification level of the platform on which the dataset will be stored

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Cost matters when choosing controls, but letting it set the level would under-classify valuable data simply because protecting it is expensive.
- **b** ❌ How many people need the data affects access design, not how sensitive the data is. Widely used data can still be highly sensitive.
- **c** ✅ Classification levels are defined by impact: the damage that unauthorized disclosure, alteration or loss would cause. That is the core criterion.
- **d** ❌ This reverses the logic: a platform takes its level from the data it holds, so the data must be classified on its own merits first.

**The concept.** Classification criteria centre on the impact of compromise: value, sensitivity, criticality and legal obligations.

**Why this is correct.** Owners classify by asking what harm the organization would suffer if the data were disclosed, modified or unavailable, along with its value and any legal or contractual obligations. Storage cost, audience size and the hosting platform are real considerations elsewhere, but none measures the data's sensitivity. Using them would produce levels that do not reflect risk.

**How to reason it out**

1. Identify what a classification level is supposed to express.
2. Separate factors that describe sensitivity from those that describe cost or usage.
3. Remember that systems inherit levels from data, not the reverse.

> **Exam tip:** Classify by impact of compromise, not by cost, audience or platform.

</details>

📖 Learn this topic: [CISSP Data Classification and Asset Classification: Levels, Owners, FIPS 199 and Criticality](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-data-classification-asset-classification/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 6

*Asset Security*

**Which NIST SP 800-88 sanitization category uses logical techniques to protect data against simple, non-invasive recovery?** Choose one.

- **a.** Purge
- **b.** Destroy
- **c.** Clear
- **d.** Dispose

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Purge goes further: it makes recovery infeasible even with state-of-the-art laboratory techniques.
- **b** ❌ Destroy makes the media physically unusable (shredding, disintegration, incineration); it is not a logical technique.
- **c** ✅ Clear applies logical techniques, such as overwriting through the normal read/write interface, against simple, non-invasive recovery tools.
- **d** ❌ Disposal means discarding media without any sanitization, so it protects against nothing.

**The concept.** NIST SP 800-88 defines three sanitization categories: Clear, Purge and Destroy.

**Why this is correct.** Clear is the lightest category: logical techniques applied to user-addressable storage, enough against keyboard-level recovery tools but not against a laboratory. Purge resists laboratory attacks while leaving the media reusable, and Destroy makes the media unusable.

**How to reason it out**

1. Note the threat named: simple, non-invasive recovery.
2. Match it to the lightest sanitization category.
3. That category is Clear.

> **Exam tip:** Clear = simple tools; Purge = laboratory; Destroy = media gone.

</details>

📖 Learn this topic: [CISSP Information and Asset Handling: Marking, Media Sanitization and Encryption](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-asset-handling-media-sanitization-encryption/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 7

*Security Architecture and Engineering*

**A team is starting to build a new payment API. At which point does its first threat model deliver the MOST value?** Choose one.

- **a.** During system testing, once a working build is available to examine
- **b.** Just before production release, as part of the final security sign-off review
- **c.** While the architecture is being designed, before the components are built
- **d.** After go-live, when monitoring data shows how the API is really used

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Testing finds implementation defects in a build. Design flaws found here force rework of components that are already written, so the model arrives late.
- **b** ❌ A pre-release review can catch some issues, but design weaknesses found at sign-off either delay launch or ship as accepted risk.
- **c** ✅ Design-stage threat modeling finds architectural flaws (missing trust boundaries, unauthenticated flows) when changing them costs only a redesign, not rework of built code.
- **d** ❌ Operational data helps refine an existing model, but starting there means the system was designed with no view of its threats at all.

**The concept.** Threat modeling is a design activity: it is started as early as the architecture exists and revisited as the design changes.

**Why this is correct.** The cost of fixing a security flaw rises with every phase it survives. A threat model built from the architecture (components, data flows, trust boundaries) lets the team change the design before code exists. Testing, release sign-off and operations all have their own security activities, but none of them is the right first moment for threat modeling.

**How to reason it out**

1. Recognise that threat modeling analyses the design, not a running build.
2. Ask when a design flaw is cheapest to correct.
3. Pick the earliest phase in which the architecture can be modelled.

> **Exam tip:** Threat model when the design is drawn, then keep the model current as the design changes.

</details>

📖 Learn this topic: [CISSP Secure Design Principles: Least Privilege, Defense in Depth, Zero Trust, SASE and More](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-design-principles/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 8

*Security Architecture and Engineering*

**An internal HR application was threat modelled at design time. Two months later, the team adds an API that lets an external payroll partner submit data directly. The application owner asks the security architect what to do before the API goes live. What should the architect recommend?** Choose one.

- **a.** Add the partner API threat to the risk register for the next annual review
- **b.** Update the threat model for the new data flows and the new trust boundary
- **c.** Run an authenticated vulnerability scan against the new data API endpoints
- **d.** Commission a penetration test of the partner API before it is released

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Waiting for an annual review lets a changed design go live without any analysis of its new threats.
- **b** ✅ The API adds an external party and a new trust boundary, which changes the architecture the original model described. Revisiting the model is what finds design-level threats such as partner spoofing or tampering.
- **c** ❌ A scan finds known implementation weaknesses in what is deployed. It does not ask whether the design handles a new external party correctly.
- **d** ❌ A penetration test is useful later, but it samples a built system. Without an updated model, testers and designers have not agreed which threats the design must resist.

**The concept.** A threat model is a living artefact: significant design changes, especially new trust boundaries or external parties, trigger an update.

**Why this is correct.** Threat modeling is iterative. The original model is no longer accurate once an external partner can send data across a new trust boundary. Scanning and penetration testing are valid assurance activities, but they verify an implementation; they do not replace analysing the changed design. Deferring to an annual review leaves the new exposure unanalysed at launch.

**How to reason it out**

1. Identify what changed: a new external party and a new trust boundary.
2. Ask which activity analyses the design rather than the build.
3. Place scans and penetration tests later in the assurance sequence.
4. Reject deferral, which ships the change without analysis.

> **Exam tip:** New trust boundary, new data flow, new party: update the threat model before you test the build.

</details>

📖 Learn this topic: [CISSP Secure Design Principles: Least Privilege, Defense in Depth, Zero Trust, SASE and More](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-design-principles/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 9

*Security Architecture and Engineering*

**Under the Bell-LaPadula model, which rule prevents a subject cleared for Secret from reading a Top Secret object?** Choose one.

- **a.** Simple security property
- **b.** Discretionary security property
- **c.** Star (*) property
- **d.** Simple integrity axiom

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The simple security property is "no read up": a subject may read only objects whose label its clearance dominates.
- **b** ❌ The discretionary property checks the access matrix (need-to-know permissions); it is not the label comparison that blocks reading up.
- **c** ❌ The star property governs writing (no write down), not reading.
- **d** ❌ The simple integrity axiom is a Biba integrity rule (no read down), not a Bell-LaPadula confidentiality rule.

**The concept.** Bell-LaPadula protects confidentiality with mandatory read and write rules based on labels.

**Why this is correct.** Reading a higher-classified object is "read up", which the simple security property forbids. The star property is the write rule, and the integrity axioms belong to Biba.

**How to reason it out**

1. Identify the operation: a read.
2. Compare levels: Secret reading Top Secret is reading up.
3. The Bell-LaPadula read rule is the simple security property.

> **Exam tip:** Bell-LaPadula: simple security = no read up.

</details>

📖 Learn this topic: [CISSP Security Models: Bell-LaPadula, Biba, the Star Properties, Clark-Wilson and Brewer-Nash](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-models-bell-lapadula-biba/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 10

*Communication and Network Security*

**At which OSI layer does a router choose a path for a packet based on its destination IP address?** Choose one.

- **a.** Transport
- **b.** Session
- **c.** Data link
- **d.** Network

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The transport layer handles end-to-end delivery with ports (TCP/UDP); routers do not use it to forward.
- **b** ❌ The session layer sets up and manages dialogues between applications; it plays no part in routing.
- **c** ❌ The data link layer moves frames between neighbours using MAC addresses; switches work here, not routers choosing IP paths.
- **d** ✅ The network layer (Layer 3) handles logical IP addressing and path selection, which is exactly what a router does.

**The concept.** Routing by IP address is a Layer 3 (network layer) function.

**Why this is correct.** Routers read the destination IP address and pick the next hop, which is the network layer's job in the OSI model (the internet layer in TCP/IP). Switches work at the data link layer with MAC addresses, ports belong to the transport layer, and the session layer manages application dialogues.

**How to reason it out**

1. Identify the address used: an IP address.
2. IP addressing and path selection belong to OSI Layer 3.
3. Rule out the layers that use MAC addresses, ports or sessions.

> **Exam tip:** Router = Layer 3 (IP); switch = Layer 2 (MAC); ports = Layer 4.

</details>

📖 Learn this topic: [CISSP Secure Network Architecture: OSI, Secure Protocols, Segmentation, Zero Trust and SDN](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-network-architecture-design/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 11

*Communication and Network Security*

**IPv6 defines no broadcast addresses. Which address type does it use to reach every node on the local link?** Choose one.

- **a.** Link-local unicast
- **b.** Anycast
- **c.** Multicast
- **d.** Global unicast

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A link-local unicast address is scoped to the link but still identifies one interface, not all nodes.
- **b** ❌ Anycast delivers to the nearest one of several nodes sharing an address, not to every node.
- **c** ✅ IPv6 replaces broadcast with multicast; the all-nodes multicast group (ff02::1) reaches every node on the link.
- **d** ❌ A global unicast address identifies a single interface, so it reaches one node only.

**The concept.** IPv6 has unicast, multicast and anycast; multicast takes over broadcast's job.

**Why this is correct.** IPv6 dropped broadcast. Functions that used broadcast in IPv4 (such as ARP) use multicast groups instead, for example neighbour discovery and the all-nodes group ff02::1. Anycast reaches the nearest of a group, and unicast addresses, global or link-local, identify one interface.

**How to reason it out**

1. Note the need: reach all nodes on one link.
2. IPv6 has no broadcast, so a group address is needed.
3. A group that every node joins is multicast, not anycast.

> **Exam tip:** IPv6: unicast, multicast, anycast; no broadcast.

</details>

📖 Learn this topic: [CISSP Secure Network Architecture: OSI, Secure Protocols, Segmentation, Zero Trust and SDN](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-network-architecture-design/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 12

*Communication and Network Security*

**In an 802.1X deployment, which component relays a connecting device's EAP messages to the RADIUS server and opens the port only after an accept?** Choose one.

- **a.** Supplicant
- **b.** Authentication server
- **c.** Posture agent
- **d.** Authenticator

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ The supplicant is the software on the connecting device that presents credentials; it does not control the port.
- **b** ❌ The authentication server (RADIUS) makes the decision but sits behind the authenticator; it does not open the port itself.
- **c** ❌ A posture agent reports endpoint health to a NAC policy server; it is not one of the three 802.1X roles.
- **d** ✅ The authenticator (the switch or access point) passes EAP between the device and the RADIUS server and keeps the port closed to normal traffic until the server returns an accept.

**The concept.** 802.1X has three roles: supplicant (device), authenticator (switch or access point) and authentication server (RADIUS).

**Why this is correct.** The authenticator is the enforcement point: before authentication it lets only EAP over LAN through, relays EAP to the RADIUS server, and opens the controlled port when the server accepts. The server decides; the supplicant asks.

**How to reason it out**

1. Identify the three 802.1X roles.
2. Ask which one sits between the device and the RADIUS server.
3. That relay is also the device that controls the port: the authenticator.

> **Exam tip:** Supplicant asks, authenticator enforces, authentication server decides.

</details>

📖 Learn this topic: [CISSP Secure Network Components: Power, Transmission Media, NAC and Endpoint Security](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-network-components-nac-transmission-media/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 13

*Identity and Access Management (IAM)*

**An organization checks each quarter whether everyone who can open a shared research folder still needs that access. Which access management activity is this?** Choose one.

- **a.** Revoking access
- **b.** Provisioning access
- **c.** Controlling access
- **d.** Reviewing access

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Revoking removes access; it may follow a review, but the quarterly check of need is the review itself.
- **b** ❌ Provisioning grants access in the first place, after a request is approved; it does not re-examine access already granted.
- **c** ❌ Controlling is the run-time enforcement of the granted rights each time the folder is opened, not a periodic check of need.
- **d** ✅ Reviewing periodically confirms that existing access is still needed and appropriate, so excess access can be removed.

**The concept.** Managing access to any asset runs through provision, control, review and revoke.

**Why this is correct.** The quarterly check asks whether access granted earlier is still needed, which is the review activity. Provisioning creates the access, control enforces it on every use, and revocation removes it, often as the outcome of a review that finds access no longer needed.

**How to reason it out**

1. Identify what the activity looks at: access that already exists.
2. Identify its purpose: confirming continued need.
3. Match it to the lifecycle: that is review, which may then trigger revocation.

> **Exam tip:** Provision grants, control enforces, review re-confirms need, revoke removes.

</details>

📖 Learn this topic: [CISSP Physical and Logical Access to Assets: Provision, Control, Review and Revoke](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-physical-logical-access-to-assets/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 14

*Identity and Access Management (IAM)*

**A network administrator resigns. Offboarding disabled the directory account and collected the building badge. Which remaining access presents the GREATEST risk?** Choose one.

- **a.** The shared enable password on core routers that the administrator used
- **b.** A badge record kept in the access control system for the returned badge
- **c.** Single sign-on access to the ticketing tool through the identity provider
- **d.** Membership in directory groups that grant access to network file shares

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A shared secret is not tied to the disabled account, so it keeps working for anyone who knows it until it is changed.
- **b** ❌ The physical badge is back in the organization's hands, so the record alone gives no way into the building.
- **c** ❌ Single sign-on depends on the disabled directory account, so the ticketing tool is no longer reachable that way.
- **d** ❌ Group rights are exercised through the directory account, which is already disabled, so the membership grants nothing.

**The concept.** Revocation has to reach every credential a person knows or holds, not only the accounts tied to their identity.

**Why this is correct.** Disabling the directory account removes everything that authenticates through it: group memberships and single sign-on stop working, and the collected badge cannot be presented. A shared password known to the administrator is independent of any account, so it remains usable until it is changed, and it opens core network devices.

**How to reason it out**

1. List the access paths that depend on the disabled account.
2. List the paths that do not: shared or local secrets the person knows.
3. Weigh what each surviving path opens.
4. The shared router password survives and reaches critical systems.

> **Exam tip:** Disabling an account does not revoke a shared secret: change every shared credential the leaver knew.

</details>

📖 Learn this topic: [CISSP Physical and Logical Access to Assets: Provision, Control, Review and Revoke](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-physical-logical-access-to-assets/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 15

*Identity and Access Management (IAM)*

**A user types a username at a login prompt but has not yet entered a password. Which access control step has taken place?** Choose one.

- **a.** Authentication of the claim
- **b.** Accounting of the activity
- **c.** Authorization of the request
- **d.** Identification of the user

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Authentication proves the claim, for example with the password that has not been entered yet.
- **b** ❌ Accounting records what the identity does once it is in; no activity has happened yet.
- **c** ❌ Authorization decides what an authenticated identity may do; it comes after the claim is proved.
- **d** ✅ Typing a username claims an identity; nothing has been proved yet.

**The concept.** Access control runs in order: identification, authentication, authorization, then accounting.

**Why this is correct.** Identification is the claim (a username, an account number, a badge ID). Authentication is the proof of that claim. A username alone is only the claim, so the step is identification; authentication starts when the password, token or biometric is checked.

**How to reason it out**

1. Ask whether the user has claimed or proved an identity.
2. A username is a claim with no proof attached.
3. Claiming an identity is identification.

> **Exam tip:** Identification claims, authentication proves, authorization permits, accounting records.

</details>

📖 Learn this topic: [CISSP Identification and Authentication Strategy: AAA, Proofing, Sessions, SSO, Federation, Vaults and Passwordless](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-identification-authentication-sso-passwordless/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 16

*Security Assessment and Testing*

**Which activity is a systematic, independent evaluation of controls against defined criteria that ends in a formal opinion?** Choose one.

- **a.** A security audit
- **b.** A vulnerability assessment
- **c.** A penetration test
- **d.** A security assessment

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An audit is independent and systematic, measures controls against defined criteria (a standard, regulation or contract) and ends in a formal opinion or attestation.
- **b** ❌ A vulnerability assessment identifies and ranks weaknesses; it gives no formal opinion on whether controls meet criteria.
- **c** ❌ A penetration test exercises defences by attempting to exploit them; it reports what an attacker could achieve, not an opinion against defined criteria.
- **d** ❌ An assessment reviews posture broadly and gives management recommendations, but it is not the independent, criteria-based evaluation that ends in a formal opinion.

**The concept.** Tests, assessments and audits answer different questions and are planned differently.

**Why this is correct.** An audit is the only one of the four that is independent, measured against defined criteria and closed with a formal opinion. A security assessment is broader than a test and gives recommendations, which makes it the tempting choice, but it does not attest against criteria. Penetration tests and vulnerability assessments are tests of specific controls.

**How to reason it out**

1. Note the three defining features in the question: independent, against criteria, formal opinion.
2. Tests (penetration, vulnerability) check whether controls work.
3. Assessments review posture and recommend.
4. Only an audit ends in a criteria-based opinion.

> **Exam tip:** Test = does it work; assessment = how are we doing; audit = independent opinion against criteria.

</details>

📖 Learn this topic: [CISSP Assessment, Test and Audit Strategies: Internal, External, Third-Party and Location](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-assessment-test-audit-strategies/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 17

*Security Assessment and Testing*

**A network discovery scan reports one port on a server as filtered. What does that state mean?** Choose one.

- **a.** The scanner matched the service to a known vulnerability
- **b.** An application on the server accepts connections on the port
- **c.** No usable reply came back; a firewall may be blocking the probe
- **d.** The server replied, but no application is listening on it

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A discovery scan only maps hosts, ports and services. Matching services to known flaws is the job of a vulnerability scan.
- **b** ❌ That describes an open port: the scanner got a positive response from a listening service.
- **c** ✅ Filtered means the scanner cannot tell whether the port is open because something, usually a firewall, dropped the probe or answered with an ICMP unreachable message.
- **d** ❌ That describes a closed port: the host answered (for example with a reset) and nothing listens there.

**The concept.** Discovery scans report each port as open, closed or filtered.

**Why this is correct.** Open means a service answered; closed means the host answered but nothing listens; filtered means the probe got no usable answer, typically because a firewall or filter dropped it, so the true state is unknown. None of the three states says anything about vulnerabilities, which is what a vulnerability scan adds.

**How to reason it out**

1. Recall the three port states a discovery scan reports.
2. Filtered is the state where the scanner cannot see past an obstacle.
3. Discovery maps exposure; it does not match flaws.

> **Exam tip:** Open answers, closed refuses, filtered is silent behind a filter.

</details>

📖 Learn this topic: [CISSP Security Controls Testing: Vulnerability Scans, Penetration Tests, Log Reviews and Code Testing](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-controls-testing-penetration-testing/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 18

*Security Operations*

**Why does an investigator calculate a cryptographic hash of a drive and of its forensic image?** Choose one.

- **a.** To recover deleted files from unallocated space
- **b.** To encrypt the image against unauthorised reading
- **c.** To compress the image for long-term evidence storage
- **d.** To show the image is an exact, unaltered copy

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Recovering deleted files is file carving, an analysis step. A hash says nothing about which files exist; it only fingerprints the data.
- **b** ❌ Hashing is one-way and does not encrypt anything. Protecting the image's confidentiality is a separate control, such as encryption and locked storage.
- **c** ❌ A hash is a short fixed-length digest; the image cannot be rebuilt from it, so it is not compression. Storage size is not why investigators hash evidence.
- **d** ✅ Matching hash values show the image is bit-for-bit identical to the source. Recomputing the hash later and getting the same value shows the image has not changed since acquisition.

**The concept.** Hash values prove the integrity of digital evidence: that a copy matches its source and has not changed since.

**Why this is correct.** Investigators hash the source drive and the image at acquisition. Equal values show the image is an exact copy. The values are written into the case records, so anyone can rehash the image later and show it is unchanged. Hashing neither encrypts, compresses nor recovers data.

**How to reason it out**

1. Ask what a hash produces: a fixed-length fingerprint of the data.
2. Any change to the data changes the fingerprint.
3. So matching fingerprints prove the copy is exact and unaltered.

> **Exam tip:** Hash at acquisition, rehash later: matching values prove integrity.

</details>

📖 Learn this topic: [CISSP Investigations: Digital Forensics, Evidence Handling and Artifacts](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-investigations-digital-forensics-evidence/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 19

*Security Operations*

**Which intrusion detection method can flag a zero-day attack?** Choose one.

- **a.** Reputation lookups against known-bad IP addresses
- **b.** Anomaly detection against a learned traffic baseline
- **c.** Hash comparison against a list of known malware files
- **d.** Signature matching against the vendor's rule set

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Reputation lists only cover infrastructure already seen in earlier attacks; a new attack can come from a clean address.
- **b** ✅ Anomaly detection flags behaviour that departs from normal, so it can catch an attack nobody has written a signature for.
- **c** ❌ A hash list matches only exact, already-catalogued files; a new exploit or a recompiled sample does not match.
- **d** ❌ Signatures describe attacks that are already known, so a never-seen attack has no signature to match.

**The concept.** IDPS detection methods: signature (known patterns), anomaly or behaviour (deviation from a baseline), and stateful protocol analysis.

**Why this is correct.** A zero-day attack has no published signature, hash or reputation entry. Anomaly-based detection compares activity with a learned baseline of normal behaviour, so it can raise an alert on unusual activity even when the attack itself is unknown. The price is a higher false-positive rate than signature matching.

**How to reason it out**

1. Note that a zero-day attack is, by definition, not yet catalogued.
2. Eliminate every method that matches against a list of known attacks, files or addresses.
3. Choose the method that compares behaviour with a baseline of normal activity.

> **Exam tip:** Signatures find the known; anomaly detection can find the unknown, at the cost of more false positives.

</details>

📖 Learn this topic: [CISSP Logging and Monitoring: IDPS, SIEM, SOAR, DLP, Log Management, Threat Intelligence and UEBA](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-logging-monitoring-siem-soar-ueba/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

## Question 20

*Software Development Security*

**Which NIST SSDF practice group covers safeguarding code repositories from tampering and preserving each release's integrity?** Choose one.

- **a.** Respond to Vulnerabilities
- **b.** Protect the Software
- **c.** Produce Well-Secured Software
- **d.** Prepare the Organization

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Respond to Vulnerabilities (RV) identifies, fixes and analyses vulnerabilities in released software.
- **b** ✅ Protect the Software (PS) keeps all forms of code from unauthorized access and tampering, gives a way to verify release integrity and archives each release.
- **c** ❌ Produce Well-Secured Software (PW) covers design, secure coding, review and testing so the software has few vulnerabilities.
- **d** ❌ Prepare the Organization (PO) defines security requirements, roles, training and toolchains; it does not itself secure the code and releases.

**The concept.** NIST SP 800-218 groups its practices into four groups: PO, PS, PW and RV.

**Why this is correct.** Protect the Software is the group about the software itself as an asset: storing code securely, providing integrity verification (for example signing and hashes) and archiving each release with its provenance. Produce Well-Secured Software is the tempting twin, but it is about building software with few vulnerabilities, not guarding the code against tampering.

**How to reason it out**

1. Identify the asset being protected: the code and its releases.
2. Separate building secure software (PW) from protecting the software (PS).
3. PO prepares people and process; RV handles flaws after release.
4. Choose Protect the Software.

> **Exam tip:** SSDF: PO prepares, PS protects the code, PW produces secure software, RV responds to flaws.

</details>

📖 Learn this topic: [CISSP Secure SDLC: Methodologies, DevSecOps, Maturity Models, SSDF and SBOM](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-sdlc-ssdf-sbom-devsecops-maturity-models/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)

---

[← Back to the CISSP study guide](README.md)
