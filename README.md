# CISSP Study Guide: ISC2 Certified Information Systems Security Professional (CISSP)

A free, open study guide for the **ISC2 Certified Information Systems Security Professional (CISSP)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide) are a one-time paid upgrade.

> **Our CISSP content follows the outline that takes effect on 15 April 2027.** ISC2 bases the CISSP exam on a new outline from 15 April 2027 (same eight domains, new weights and some new topics such as AI ethics and AI threats). If you sit the exam before then, ISC2 says to use the current April 2024 outline, so check it on the ISC2 site as well. Source: [ISC2: 2027 CISSP Exam Outline Update](https://www.isc2.org/Insights/2026/11/cissp-exam-outline-update).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Security Governance and Risk Management](#domain-1-security-governance-and-risk-management)
  - [Domain 2: Asset Security](#domain-2-asset-security)
  - [Domain 3: Security Architecture and Engineering](#domain-3-security-architecture-and-engineering)
  - [Domain 4: Communication and Network Security](#domain-4-communication-and-network-security)
  - [Domain 5: Identity and Access Management (IAM)](#domain-5-identity-and-access-management-iam)
  - [Domain 6: Security Assessment and Testing](#domain-6-security-assessment-and-testing)
  - [Domain 7: Security Operations](#domain-7-security-operations)
  - [Domain 8: Software Development Security](#domain-8-software-development-security)
- [How to study for CISSP](#how-to-study-for-cissp)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CISSP |
| Level | Professional |
| Questions | 100–150 |
| Time limit | 180 min |
| Passing score | 700 / 1000 |
| Format | Adaptive (CAT), multiple choice & more |
| Exam fee | $749 |

Exam details change. Always confirm them in the official [CISSP Certification Exam Outline (ISC2; the outline effective 15 April 2027 is linked from this page)](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) from ISC2.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Security Governance and Risk Management](#domain-1-security-governance-and-risk-management) | 14% | 12 |
| 2 | [Asset Security](#domain-2-asset-security) | 12% | 6 |
| 3 | [Security Architecture and Engineering](#domain-3-security-architecture-and-engineering) | 13% | 10 |
| 4 | [Communication and Network Security](#domain-4-communication-and-network-security) | 13% | 3 |
| 5 | [Identity and Access Management (IAM)](#domain-5-identity-and-access-management-iam) | 13% | 6 |
| 6 | [Security Assessment and Testing](#domain-6-security-assessment-and-testing) | 11% | 5 |
| 7 | [Security Operations](#domain-7-security-operations) | 13% | 15 |
| 8 | [Software Development Security](#domain-8-software-development-security) | 11% | 5 |

That is 8 domains and 62 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

ISC2 publishes some weights with decimals (for example 17.3%). The figures here are rounded to add up to 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Security Governance and Risk Management

**Weight: 14%.** Professional ethics (including ethics in AI), security concepts, governance, legal, regulatory and privacy issues, investigation types, policy, business continuity requirements, personnel security, risk management, threat modeling, supply chain risk and security awareness programmes.

- [ ] **Understand, adhere to, and promote professional ethics**
  <br>ISC2 Code of Professional Ethics; Organizational code of ethics; Ethics in Artificial Intelligence (AI).
  - 📖 Lesson: [CISSP Professional Ethics: The ISC2 Code, Organizational Ethics and AI Ethics](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-professional-ethics-and-ai-ethics/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Strict adherence to the ISC2 Code is a condition of certification; ISC2, not a court or government body, enforces it, and knowing violations can lead to revocation.
  - Must know: The preamble asks members to adhere, and be seen to adhere, to the highest standards, so an undisclosed conflict can breach the Code even when no law or company rule is broken.
- [ ] **Understand and apply security concepts**
  <br>Confidentiality, integrity, availability, authenticity, and non-repudiation.
  - 📖 Lesson: [CISSP Security Concepts: CIA Triad, Authenticity and Non-Repudiation](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-cia-triad-security-concepts/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Read by the wrong party = confidentiality; improperly changed = integrity; unusable = availability; false source = authenticity; deniable = missing non-repudiation.
  - Must know: Integrity covers improper changes by authorized users too: separation of duties and dual control protect it where encryption cannot.
- [ ] **Evaluate, apply, and sustain security governance principles**
  <br>Alignment of the security function to business strategy, goals, mission, and objectives; Organizational processes (e.g., acquisitions, divestitures, governance committees); Organizational roles and responsibilities; Security control frameworks (e.g., International Organization for Standardization (ISO), National Institute of Standards and Technology (NIST), Control Objectives for Information and Related Technology (COBIT), Sherwood Applied Business Security Architecture (SABSA), Payment Card Industry Data Security Standard (PCI DSS), Federal Risk and Authorization Management Program (FedRAMP)); Due care and due diligence.
  - 📖 Lesson: [CISSP Security Governance Principles: Alignment, Roles, Frameworks and Due Care](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-governance-principles/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Security direction comes from the business mission and goals; threat data, frameworks and test results are inputs, not the strategy.
  - Must know: Strategic plans are long term (about five years), tactical plans about a year of projects and resources, operational plans the detailed day-to-day work.
- [ ] **Understand legal, regulatory, and compliance issues that pertain to information security in a holistic context**
  <br>Cybercrimes and data breaches; Licensing and Intellectual Property (IP) requirements; Import/export controls; Transborder data flow; Issues related to privacy (e.g., General Data Protection Regulation (GDPR), California Consumer Privacy Act, Personal Information Protection Law, Protection of Personal Information Act, The Health Insurance Portability and Accountability Act (HIPAA)); Contractual, legal, industry standards, and regulatory requirements.
  - 📖 Lesson: [CISSP Legal, Regulatory and Compliance Issues: Cybercrime, IP, Export Controls, Data Transfers and Privacy Laws](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-legal-regulatory-compliance-issues/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A computer can be the target of a crime, the tool used to commit it, or incidental because it only holds evidence; the Budapest Convention is the treaty for cross-border cybercrime cooperation and quick preservation of data.
  - Must know: Patents protect inventions in return for disclosure, copyright protects expression not ideas, trademarks protect brand identifiers, and trade secrets last only while secret and are lost to lawful reverse engineering.
- [ ] **Understand requirements for investigation types**
  <br>Scope named in the title (i.e., administrative, criminal, civil, regulatory). No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Investigation Types: Administrative, Criminal, Civil and Regulatory Requirements](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-investigation-types/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Classify an investigation by who starts it and its purpose: the organisation fixing an internal problem (administrative), the state punishing an offence (criminal), one party claiming against another (civil), or a regulator checking compliance (regulatory).
  - Must know: Administrative investigations have the least demanding evidence standard and end in internal outcomes such as process fixes and disciplinary action.
- [ ] **Develop, document, and implement security policy, standards, procedures, and guidelines**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Security Policies, Standards, Baselines, Procedures and Guidelines](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-policies-standards-procedures-guidelines/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Policy = management intent; standard = required technology or method; baseline = minimum settings for a platform; procedure = steps; guideline = advice.
  - Must know: Policies, standards, baselines and procedures are mandatory; only guidelines are discretionary, so departing from a guideline is not a violation.
- [ ] **Identify, analyze, assess, prioritize, and implement Business Continuity (BC) requirements**
  <br>Business Impact Analysis (BIA); External dependencies.
  - 📖 Lesson: [CISSP Business Impact Analysis and BC Requirements: MTD, RTO, RPO and External Dependencies](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-business-impact-analysis-bc-requirements/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A BIA ranks critical business processes by the impact of losing them over time and sets their MTD, RTO and RPO; it does not select controls, rank threats or write recovery procedures.
  - Must know: The BIA measures impact whatever the cause; likelihood belongs to the risk assessment and never lowers a process's criticality.
- [ ] **Contribute to and enforce personnel security policies and procedures**
  <br>Candidate screening and hiring; Employment agreements and policy driven requirements; Onboarding, transfers, and termination processes; Vendor, consultant, contractor agreements and controls (e.g., Service-Level Agreements (SLA)).
  - 📖 Lesson: [CISSP Personnel Security: Screening, Agreements, Onboarding, Termination and SLAs](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-personnel-security-policies/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Define the role first: the job description records security responsibilities, access needs and the sensitivity rating that sets screening depth.
  - Must know: Screening is proportional to risk, completed before access, and repeated when a person moves into a higher-risk role.
- [ ] **Understand and apply risk management concepts**
  <br>Threat and vulnerability identification; Risk analysis, assessment, and scope; Risk response and treatment (e.g., cybersecurity insurance, risk mitigation strategies); Applicable types of controls (e.g., preventive, detection, corrective); Control assessments (e.g., security and privacy); Continuous monitoring and measurement; Reporting (e.g., internal, external); Continuous improvement (e.g., maturity modeling); Risk frameworks (e.g., International Organization for Standardization (ISO), National Institute of Standards and Technology (NIST), Control Objectives for Information and Related Technology (COBIT), Sherwood Applied Business Security Architecture (SABSA), Payment Card Industry (PCI), The Health Insurance Portability and Accountability Act (HIPAA)).
  - 📖 Lesson: [CISSP Risk Management Concepts: Risk Analysis, Treatment, Controls and Frameworks](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-risk-management-concepts/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Risk needs a threat that can exploit a vulnerability in a valued asset; the threat agent is who could act, the vulnerability is the weakness they would use, and a CVSS score measures severity, not risk.
  - Must know: Start every risk assessment by setting its purpose, scope, assumptions and risk model; when a law or contract requires the assessment, its scope covers everything the obligation covers.
- [ ] **Understand and apply threat modeling concepts and methodologies**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Threat Modeling: STRIDE, PASTA, VAST, Trike, DREAD and LINDDUN](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-threat-modeling-methodologies/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: The four questions frame every method: What are we working on? What can go wrong? What are we going to do about it? Did we do a good enough job?
  - Must know: Threat modeling is proactive: the first model is drawn while the architecture is being decided, and revising the model is part of any change that adds flows, trust boundaries or components.
- [ ] **Apply Supply Chain Risk Management (SCRM) concepts**
  <br>Risks associated with the acquisition of products and services from suppliers and providers (e.g., product tampering, counterfeits, implants, reputational); Risk mitigations (e.g., third-party assessment and monitoring, minimum security requirements, service level requirements, silicon root of trust, physically unclonable function, Software Bill of Materials (SBOM)).
  - 📖 Lesson: [CISSP Supply Chain Risk Management: Counterfeits, Implants, SBOM and Roots of Trust](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-supply-chain-risk-management/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Counterfeits are non-genuine or remarked parts; tampering alters a genuine product in someone else's custody; implants add covert hardware or code to a genuine product; reputational risk is harm to the buyer's standing, with no defect needed.
  - Must know: Provenance is the main defence against counterfeits: buy from the manufacturer or authorised distributors with traceability. Functional tests, intact packaging and seller ratings do not prove authenticity.
- [ ] **Establish, maintain, and measure a security awareness, education, and training program**
  <br>Methods and techniques to increase awareness and training (e.g., security champions, gamification); Periodic content reviews to include emerging technologies and trends (e.g., cryptocurrency, Artificial Intelligence (AI), blockchain); Program effectiveness evaluation and stakeholder engagement.
  - 📖 Lesson: [CISSP Security Awareness, Training and Education Program: Methods, Content Reviews and Metrics](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-awareness-training-program/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Awareness focuses everyone's attention (what), training teaches a role a skill (how), education builds deep understanding (why).
  - Must know: Role-based training targets each audience's duties and is completed before the access or duty it prepares for (NIST SP 800-53 AT-3).

### Domain 2: Asset Security

**Weight: 12%.** Classifying information and assets, handling and provisioning them securely, managing the data lifecycle and asset management (end of life, end of support), and selecting data security controls such as DRM, DLP, CASB and CNAPP.

- [ ] **Identify and classify information and assets**
  <br>Data classification; Asset Classification.
  - 📖 Lesson: [CISSP Data Classification and Asset Classification: Levels, Owners, FIPS 199 and Criticality](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-data-classification-asset-classification/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Classification makes protection proportionate to impact, and it comes first: controls, provider reviews and labels all depend on a decided level.
  - Must know: A level is set by the impact of disclosure, alteration and loss, together with value, legal and contractual obligations and time; the cost of the controls it will need is handled afterwards, never by lowering the level.
- [ ] **Establish information and asset handling requirements**
  <br>Physical; Digital/electronic; Secure media destruction; Data encryption (e.g., at rest, in transit/motion).
  - 📖 Lesson: [CISSP Information and Asset Handling: Marking, Media Sanitization and Encryption](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-asset-handling-media-sanitization-encryption/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Handling rules follow the data, not the medium: extracts, copies, printouts and encrypted backups keep the source classification.
  - Must know: Mark every page, label media at its most sensitive content, and treat unlabelled media as the highest classification in use.
- [ ] **Provision information and assets securely**
  <br>Information and asset ownership; Asset inventory (e.g., tangible, intangible); Asset management.
  - 📖 Lesson: [CISSP Asset Ownership and Inventory: Owners, Custodians, Tangible and Intangible Assets and Secure Provisioning](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-asset-ownership-and-inventory/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: The owner is accountable for an asset and approves its use; tasks can be delegated to custodians or delegates, accountability cannot.
  - Must know: Custodians carry out the owner's decisions and report gaps back to the owner instead of changing requirements, budgets or classifications themselves.
- [ ] **Manage data lifecycle**
  <br>Data management policy; Data roles (i.e., owners, controllers, custodians, processors, users/subjects); Data collection; Data location; Data maintenance; Data retention; Data remanence; Data destruction.
  - 📖 Lesson: [CISSP Data Lifecycle Management: Data Roles, Retention, Legal Holds, Remanence and Destruction](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-data-lifecycle-retention-remanence/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A data management policy, approved by senior management, sets organization-wide rules for collection, maintenance, location, retention and destruction; schedules and procedures implement it.
  - Must know: Classification is assigned when data is created or collected; each lifecycle stage then has its own controls, such as encryption in transit and DLP at the share stage.
- [ ] **Ensure appropriate asset management**
  <br>Scope named in the title (e.g., End of Life (EOL), End of Support (EOS)). Asset management policy; Asset retention; Asset retirement.
  - 📖 Lesson: [CISSP Asset Management: End of Life, End of Support, Retention and Retirement](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-asset-management-eol-eos-retirement/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: End of life usually means a product is no longer sold; end of support means it is no longer fixed. Vendors define their own terms, so record the date security patches stop.
  - Must know: Past end of support, every newly found flaw stays open and may never be published, so a clean vulnerability scan can understate the risk.
- [ ] **Determine data security controls and compliance requirements**
  <br>Data states (e.g., in use, in transit, at rest); Scoping and tailoring; Standards and controls selection; Data protection methods (e.g., Digital Rights Management (DRM), Data Loss Prevention (DLP), Cloud Access Security Broker (CASB), Cloud-Native Application Protection Platform (CNAPP)).
  - 📖 Lesson: [CISSP Data Security Controls: Data States, Scoping and Tailoring, DRM, DLP, CASB and CNAPP](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-data-security-controls-dlp-drm-casb-cnapp/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A control protects data only in the state it was built for: storage encryption for at rest, TLS or VPNs for in transit, trusted execution environments or encrypting at capture for in use.
  - Must know: Encryption at rest, including transparent data encryption, stops stolen media, not over-privileged accounts the system lets in.

### Domain 3: Security Architecture and Engineering

**Weight: 13%.** Secure design principles, security models, control selection, system security capabilities (TPM, HSM), vulnerabilities across system types (OT/ICS, cloud, IoT, autonomous systems), cryptography including post-quantum, cryptanalytic and AI attacks, site and facility security, and the system lifecycle.

- [ ] **Research, implement, and manage engineering processes using secure design principles**
  <br>Threat modeling; Principle of Least privilege (PoLP); Defense in Depth (DiD); Secure defaults; Fail securely; Separation of Duties (SoD); Principles of keep it simple and small; Zero Trust (ZT); Privacy by design (e.g., privacy-enhancing technologies); Shared responsibility; Secure Access Service Edge (SASE); Well-architected framework; Rotation of duties; Two-person Integrity.
  - 📖 Lesson: [CISSP Secure Design Principles: Least Privilege, Defense in Depth, Zero Trust, SASE and More](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-design-principles/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Threat model while the architecture is being designed, and update the model whenever a new trust boundary, data flow or component appears; testing an implementation does not re-analyse a changed design.
  - Must know: Least privilege limits which actions, which resources and for how long; just-in-time elevation removes standing privilege, while stronger sign-in only protects the door to it.
- [ ] **Understand the fundamental concepts of security models**
  <br>Scope named in the title (e.g., Biba, Star, Bell-LaPadula). No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Security Models: Bell-LaPadula, Biba, the Star Properties, Clark-Wilson and Brewer-Nash](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-models-bell-lapadula-biba/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A state machine model proves security by induction: a secure initial state plus secure transitions keeps every reachable state secure, and one unanalysed transition voids the guarantee.
  - Must know: Label A dominates label B only when A's level is at least B's and A's categories include all of B's; the least upper bound takes the higher level and the union, the greatest lower bound the lower level and the intersection.
- [ ] **Select controls based upon systems security requirements**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Control Selection: Security Requirements, Baselines, Tailoring and Common Criteria](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-select-controls-system-security-requirements/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Requirements come first: derive them from business need, classification, law and contracts, and the risk assessment, then select controls that meet them, never from a product's feature list.
  - Must know: Functional requirements say what a control does; assurance requirements demand evidence that it works. Missing confidence is fixed with testing and independent evaluation, not more features.
- [ ] **Understand security capabilities of information systems**
  <br>Scope named in the title (e.g., memory protection, Trusted Platform Module (TPM), Hardware Security Module (HSM), encryption/decryption). No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Security Capabilities of Information Systems: Memory Protection, TPM and HSM](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-capabilities-tpm-hsm-memory-protection/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Each process has its own page tables, so the MMU isolates processes by mapping; page entries add read/write/execute and user/supervisor checks on every CPU access.
  - Must know: Kernel page-table isolation fixed Meltdown in software by unmapping kernel memory while user code runs; unmapped data cannot be read speculatively.
- [ ] **Assess and mitigate the vulnerabilities of security architectures, designs, and solution elements**
  <br>Client-based systems; Server-based systems; Database systems; Cryptographic systems; Operational Technology (OT) and Industrial Control Systems (ICS); Cloud-based systems (e.g., Software as a Service (SaaS), Infrastructure as a Service (IaaS), Platform as a Service (PaaS), Serverless, Function as a Service (FaaS)); Distributed systems; Internet of Things (IoT); Microservices and containerization; Embedded systems; High-Performance Computing systems; Edge computing systems; Virtualized systems; Supply chain risk; Autonomous systems; Quantum computing.
  - 📖 Lesson: [CISSP Architecture Vulnerabilities: Databases, OT/ICS, Cloud, Containers, IoT and Quantum](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-architecture-vulnerabilities/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Never trust the client: every security rule enforced in a browser or app must be enforced again on the server, and data cached on endpoints must be encrypted there.
  - Must know: Harden the baseline build: removing an unneeded service from the golden image (least functionality) removes it from every current and future server.
- [ ] **Select and determine cryptographic solutions**
  <br>Cryptographic life cycle (e.g., keys, algorithm selection); Cryptographic methods (e.g., symmetric, asymmetric, elliptic curve, post-quantum); Public key infrastructure (PKI) (e.g., key distribution); Key management practices (e.g., rotation, access management); Digital signatures and digital certificates (e.g., non-repudiation, integrity).
  - 📖 Lesson: [CISSP Cryptography: Symmetric, Asymmetric, Post-Quantum, PKI, Key Management and Digital Signatures](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-cryptography-pki-key-management/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Algorithms move from acceptable to deprecated to disallowed: SHA-1 is disallowed for new signatures, and RSA-2048's 112-bit strength is planned for deprecation; crypto agility lets long-lived systems change algorithms without a redesign.
  - Must know: Symmetric needs n(n - 1)/2 keys for n users and gives no non-repudiation; asymmetric needs 2n keys; hybrid encryption encrypts data once with a random key and wraps that key under each recipient's public key.
- [ ] **Understand methods of cryptanalytic attacks**
  <br>Brute force; Ciphertext only; Known plaintext; Frequency analysis; Chosen ciphertext; Implementation attacks; Side-channel; Fault injection; Timing; Adversary-in-the-Middle (MITM); Pass the hash; Kerberos exploitation; Ransomware; Zero-Day attacks; Artificial intelligence (AI) threats (e.g., adversarial AI, AI model poisoning, deepfake attacks).
  - 📖 Lesson: [CISSP Cryptanalytic Attacks: Brute Force, Attack Models, Side Channels, Kerberos, Ransomware and AI Threats](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-cryptanalytic-attacks/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Brute-force work is 2^n for an n-bit key, so 128 to 256 bits multiplies it by 2^128; salts stop precomputed tables, while slow memory-hard hashing raises the cost of every password guess.
  - Must know: The attack models climb from ciphertext-only to known plaintext, chosen plaintext and chosen ciphertext; modern ciphers must resist all four.
- [ ] **Apply security principles to site and facility design**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Site and Facility Design: CPTED, Layered Zones, Delay vs Response and Life Safety](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-site-facility-design-cpted/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Facility controls are placed by a risk assessment of assets, threats and vulnerabilities; codes and benchmarks are constraints, not the method, and a fixed budget goes to the highest likelihood-times-impact risks.
  - Must know: Security has the most influence at the lowest cost at site selection and concept design, before plans are fixed.
- [ ] **Design site and facility security controls**
  <br>Wiring closets/intermediate distribution frame; Server rooms/data centers; Media storage facilities; Evidence storage; Restricted and work area security; Utilities and heating, ventilation, and air conditioning (HVAC); Environmental issues (e.g., natural disasters, man-made); Fire prevention, detection, and suppression; Power (e.g., redundant, backup).
  - 📖 Lesson: [CISSP Site and Facility Security Controls: Closets, Data Centers, Fire, HVAC and Power](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-site-facility-security-controls/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: An IDF is the per-floor wiring closet and the MDF the building's central frame; closets are dedicated, locked and logged, and where you cannot control the room you protect and alarm the equipment itself.
  - Must know: Inside a building, the main hazard decides where the server room goes: an interior room on a middle floor avoids water, roof and street; walls run slab to slab, no pipes overhead, sensors under the raised floor, and a guarded EPO by the exits.
- [ ] **Manage the information system lifecycle**
  <br>Stakeholder needs and requirements; Requirements analysis; Secure Architectural design; Development/Implementation; Integration; Verification and validation; Continuous security review; Transition/deployment; Operations and maintenance/sustainment; Retirement/secure disposal.
  - 📖 Lesson: [CISSP Information System Lifecycle: From Stakeholder Needs to Secure Disposal](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-information-system-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A stakeholder who is never identified has needs that never become requirements, so design, testing and training all miss them.
  - Must know: Stakeholder requirements speak of assets and loss consequences; requirements analysis makes them verifiable (inspection, analysis, demonstration, test) and adds derived requirements.

### Domain 4: Communication and Network Security

**Weight: 13%.** Secure network architecture (OSI and TCP/IP, segmentation, wireless and cellular, SDN, VPC, software-defined security), securing network components, and secure communication channels for voice, video, remote access and third-party connectivity.

- [ ] **Apply secure design principles in network architectures**
  <br>Open System Interconnection (OSI) and Transmission Control Protocol/Internet Protocol (TCP/IP) models; Internet Protocol version 4 (IPv4) and 6 (IPv6) (e.g., unicast, broadcast, multicast, anycast); Secure protocols (e.g., Internet Protocol Security (IPSec), Secure Shell (SSH), Secure Sockets Layer (SSL)/Transport Layer Security (TLS)); Implications of multilayer protocols; Converged protocols (e.g., Internet Small Computer Systems Interface (iSCSI), Voice over Internet Protocol (VoIP), InfiniBand over Ethernet, Compute Express Link); Transport architecture (e.g., topology, data/control/management plane, cut-through/store-and-forward); Performance metrics (e.g., bandwidth, latency, jitter, throughput, signal-to-noise ratio); Traffic flows (e.g., north-south, east-west); Physical segmentation (e.g., in-band, out-of-band, air-gapped); Logical segmentation (e.g., Virtual Local Area Networks (VLAN), Virtual Private Networks (VPN), Virtual Routing and Forwarding, Virtual Domain); Micro-segmentation (e.g., network overlays/encapsulation, distributed firewalls, routers, Intrusion Detection System (IDS)/Intrusion Prevention System (IPS), Zero Trust); Edge networks (e.g., ingress/egress, peering); Wireless networks (e.g., Bluetooth, Wi-Fi, Zigbee, satellite); Cellular/mobile networks (e.g., 4G, 5G); Content Delivery Networks (CDN); Software Defined Networks (SDN), (e.g., Application Programming Interface (API), Software-Defined Wide-Area Network (SDWAN), network functions virtualization); Virtual Private Cloud (VPC); Monitoring and management (e.g., network observability, traffic flow/shaping, capacity management, fault detection and handling); Software-defined security.
  - 📖 Lesson: [CISSP Secure Network Architecture: OSI, Secure Protocols, Segmentation, Zero Trust and SDN](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-network-architecture-design/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A control can only decide on the headers it reads: routers use Layer 3 addresses, port-based firewalls stop at Layer 4, and only protocol-aware inspection sees what is hidden inside an allowed protocol.
  - Must know: IPv6 has no broadcast and depends on ICMPv6 for Neighbor Discovery, so filter ICMPv6 by type; dual-stack hosts and IPv6-over-IPv4 tunnels (protocol 41, Teredo UDP 3544) bypass IPv4-only controls.
- [ ] **Secure network components**
  <br>Operation of infrastructure (e.g., redundant power, warranty, support); Transmission media (e.g., physical security of media, signal propagation quality); Network Access Control (NAC) systems (e.g., physical, and virtual solutions); Endpoint security (e.g., host-based).
  - 📖 Lesson: [CISSP Secure Network Components: Power, Transmission Media, NAC and Endpoint Security](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-network-components-nac-transmission-media/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: ISC2 power terms pair momentary and prolonged: fault/blackout (loss), sag/brownout (low), spike/surge (high); inrush is the start-up current that trips breakers when everything powers on at once.
  - Must know: Standby and line-interactive UPSs transfer to battery with a short gap; online double-conversion always runs the load from its inverter, so there is no gap and unstable generator power is regenerated.
- [ ] **Implement secure communication channels according to design**
  <br>Voice, video, and collaboration (e.g., conferencing, video meeting rooms); Remote access (e.g., network administrative functions, remote working); Data communications (e.g., backhaul networks, satellite); Third-party connectivity (e.g., telecom providers, hardware support).
  - 📖 Lesson: [CISSP Secure Communication Channels: Voice, Video, Remote Access, Data Links and Third-Party Connections](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-communication-channels-remote-access/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Meeting entry controls (waiting room, authenticated join, registration) decide who gets in; host controls (who may share, unmute, record) decide what attendees can do. Match the control to the problem.
  - Must know: End-to-end encrypted meetings keep keys on participants' devices, so server-side recording and transcription are usually lost; customer-managed keys keep those features but are not end to end.

### Domain 5: Identity and Access Management (IAM)

**Weight: 13%.** Managing physical and logical access, identification and authentication strategy (including passwordless), federated identity, authorization models from RBAC to RAdAC, the identity and access provisioning lifecycle, and authentication and authorization systems.

- [ ] **Manage physical and logical access to assets**
  <br>Scope named in the title (e.g., provision, control, review, revoke). Information; Systems; Devices; Facilities; Applications; Services; Identities.
  - 📖 Lesson: [CISSP Physical and Logical Access to Assets: Provision, Control, Review and Revoke](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-physical-logical-access-to-assets/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Access to any asset runs through four activities: provision what the owner approved, control it on every use, review whether it is still needed, and revoke it when it is not; revoke at the source of the grant or provisioning puts it back.
  - Must know: Disabling a directory account blocks only new directory checks; shared passwords, cached credentials on offline devices, keys, combinations, application-local accounts, app-issued tokens and already-issued tickets or sessions survive until removed or expired.
- [ ] **Design identification and authentication strategy**
  <br>Scope named in the title (e.g., people, devices, and services). Groups and Roles; Authentication, Authorization, Accounting (AAA); Session management; Registration, proofing, and establishment of identity; Federated Identity Management (FIM); Credential management systems (e.g., Password vault); Single sign-on (SSO); Just-In-Time; Passwordless authentication (e.g., Fast Identity Online (FIDO), WebAuthn, Passkeys, Biometrics).
  - 📖 Lesson: [CISSP Identification and Authentication Strategy: AAA, Proofing, Sessions, SSO, Federation, Vaults and Passwordless](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-identification-authentication-sso-passwordless/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Identification is the claim, authentication the proof, authorization the decision and accounting the record; data anyone can look up identifies but never authenticates.
  - Must know: Accountability needs a unique identity per actor plus logging: shared admin accounts and single pipeline accounts break it even when logging works.
- [ ] **Federated identity with a third-party service**
  <br>On-premises; Cloud; Hybrid.
  - 📖 Lesson: [CISSP Federated Identity with Third-Party Services: On-Premises, Cloud and Hybrid](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-federated-identity-third-party-services/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: The identity provider authenticates and signs; the service provider (relying party) validates and authorizes. A signed attribute is only as trustworthy as the data the IdP filled it from.
  - Must know: OAuth 2.0 grants delegated access to an API; OpenID Connect adds an ID token for sign-in; SAML 2.0 carries XML assertions for browser SSO; SCIM provisions accounts.
- [ ] **Implement and manage authorization mechanisms**
  <br>Role-based access control (RBAC); Rule-based access control (RuBAC); Mandatory access control (MAC); Discretionary access control (DAC); Attribute-based access control (ABAC); Risk-Adaptable Access Control (RAdAC); Access policy enforcement (e.g., policy decision point, policy enforcement point).
  - 📖 Lesson: [CISSP Authorization Mechanisms: DAC, MAC, RBAC, RuBAC, ABAC, RAdAC and Policy Enforcement](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-authorization-models-rbac-abac-mac-dac/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: DAC: the owner decides and can pass rights on. Software runs with the user's full rights, and whoever copies the data owns the copy.
  - Must know: MAC: the system compares clearance (level plus every compartment) with the object's label; owners and authors cannot share around the label.
- [ ] **Manage the identity and access provisioning lifecycle**
  <br>Account access review (e.g., user, system, service); Provisioning and deprovisioning (e.g., on /off boarding and transfers); Role definition and transition (e.g., people assigned to new roles); Privilege escalation (e.g., use of administrator groups/sudo, auditing its use, Principle of Least Privilege (PoLP)); Service accounts management.
  - 📖 Lesson: [CISSP Identity and Access Provisioning Lifecycle: Joiners, Movers, Leavers, Reviews, Privilege Escalation and Service Accounts](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-identity-access-provisioning-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: HR (or another authoritative record with a sponsor and end date) triggers joiner, mover and leaver events; the directory is the destination, and reviews are the detective backstop.
  - Must know: Provision from a defined role approved by the business owner, never by copying a colleague's accumulated access.
- [ ] **Implement authentication and authorization systems**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Authentication and Authorization Systems: Kerberos, OAuth 2.0, OpenID Connect, SAML, LDAP, RADIUS and Diameter](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-authentication-systems-kerberos-oauth-saml-radius/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Match the system to the need: Kerberos inside the domain, SAML for browser SSO, OIDC for who plus OAuth for what in apps and APIs, AAA protocols for network access; an identity provider can translate Kerberos sign-in into SAML for SaaS.
  - Must know: Kerberos: the AS issues the TGT, the TGS issues service tickets sealed with the service's key, and services validate tickets offline, so issued tickets keep working until they expire.

### Domain 6: Security Assessment and Testing

**Weight: 11%.** Designing assessment, test and audit strategies, testing security controls, collecting security process data, analysing results and reporting (remediation, exceptions, responsible disclosure), and conducting internal, external and third-party audits.

- [ ] **Design and validate assessment, test, and audit strategies**
  <br>Internal (e.g., within organization control); External (e.g., outside organization control); Third-party (e.g., outside of enterprise control); Location (e.g., on-premise, cloud, hybrid).
  - 📖 Lesson: [CISSP Assessment, Test and Audit Strategies: Internal, External, Third-Party and Location](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-assessment-test-audit-strategies/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A test checks whether a control works, an assessment reviews posture and recommends improvements, and an audit is an independent evaluation against criteria that ends in a formal opinion; none substitutes for the one above it.
  - Must know: Strategy starts with objectives drawn from risk and from legal, regulatory and contractual obligations; obligations are a floor, and scarce independent work goes to the systems that are both mandated and most exposed.
- [ ] **Conduct security controls testing**
  <br>Vulnerability assessment; Penetration testing; Log reviews; Synthetic transactions/benchmarks; Code review and testing; Misuse case testing; Coverage analysis; Interface testing (e.g., user interface, network interface, Application Programming Interface (API)); Attack simulations; Compliance checks.
  - 📖 Lesson: [CISSP Security Controls Testing: Vulnerability Scans, Penetration Tests, Log Reviews and Code Testing](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-controls-testing-penetration-testing/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Discovery scans show exposure (open, closed, filtered ports), not flaws; an ACK scan maps firewall filtering, not open services.
  - Must know: Credentials decide how deep a scan sees and vantage point decides which controls apply; an outsider's view needs no credentials and an outside location.
- [ ] **Collect security process data**
  <br>Scope named in the title (e.g., technical, administrative). Account management; Management review and approval; Key performance and risk indicators; Backup verification data; Training and awareness; Disaster Recovery (DR) and Business Continuity (BC).
  - 📖 Lesson: [CISSP Security Process Data: Accounts, KPIs and KRIs, Backups, Training and DR/BC Evidence](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-collect-security-process-data-kpi-kri/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Technical data shows what systems contain and did; administrative data shows what was authorized, reviewed and decided. Most process assertions need the two joined.
  - Must know: Data the assessor obtains directly over a complete, independently selected population, by a repeatable method, is stronger than data the process owner prepares, samples or attests to.
- [ ] **Analyze test/audit output and generate report**
  <br>Remediation; Exception handling; Responsible disclosure.
  - 📖 Lesson: [CISSP Test and Audit Reporting: Analysing Findings, Remediation, Exceptions and Responsible Disclosure](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-test-reports-remediation-exceptions-disclosure/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Validate before you report: remove out-of-scope items, false positives and duplicates, using evidence from the system rather than a banner or the owner's say-so. Present but unreachable lowers a rating; it is not a false positive.
  - Must know: Correlate findings: rate an attack chain by what it achieves and list every link; a step shared by several paths is the choke point to fix first.
- [ ] **Conduct or facilitate security audits**
  <br>Internal (e.g., within organization control); External (e.g., outside organization control); Third-party (e.g., outside of enterprise control); Location (e.g., on-premises, cloud, hybrid).
  - 📖 Lesson: [CISSP Security Audits: Internal, External and Third-Party Audits On Premises, in the Cloud and Hybrid](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-security-audits-internal-external-third-party/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Internal audits are within the organization's control, external audits are outside it, and third-party audits (regulators, certification bodies, customers) are outside the enterprise's control; the professional may conduct or facilitate each.
  - Must know: The internal audit charter, approved by the board or audit committee, grants access; refused access is a scope limitation for the audit committee. An external audit's scope is fixed in the engagement letter and changed only by written agreement.

### Domain 7: Security Operations

**Weight: 13%.** Investigations and forensics, logging and monitoring (SIEM, SOAR, UEBA), configuration management, foundational operations concepts, resource protection, incident management, detective and preventive controls (EDR, XDR), patching, change management, recovery, disaster recovery and BC exercises, physical and personnel security.

- [ ] **Understand and comply with investigations**
  <br>Evidence collection and handling; Investigative techniques; Reporting and documentation; Digital forensics tools, tactics, and procedures; Artifacts (e.g., data, computer, network, mobile device).
  - 📖 Lesson: [CISSP Investigations: Digital Forensics, Evidence Handling and Artifacts](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-investigations-digital-forensics-evidence/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Image through a write blocker, hash the source and the image, record the acquisition hash, and analyse a working copy, never the original.
  - Must know: A hash proves integrity: a recomputed value equal to the recorded one shows the data has not changed since acquisition.
- [ ] **Conduct logging and monitoring activities**
  <br>Intrusion Detection and Prevention (IDPS); Security Information and Event Management (SIEM); Security Orchestration, Automation and Response (SOAR); Continuous monitoring and tuning; Egress monitoring (e.g., Data loss Prevention (DLP)); Log management; Threat intelligence (e.g., threat feeds, threat hunting); User and entity behavior analytics (UEBA).
  - 📖 Lesson: [CISSP Logging and Monitoring: IDPS, SIEM, SOAR, DLP, Log Management, Threat Intelligence and UEBA](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-logging-monitoring-siem-soar-ueba/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Signature detection finds known attacks with few false positives; anomaly detection can find unknown (zero-day) attacks at the cost of more false positives.
  - Must know: An IDS false positive costs analyst time; an inline IPS false positive blocks legitimate business traffic.
- [ ] **Perform Configuration Management (CM)**
  <br>Scope named in the title (e.g., provisioning, baselining, automation). No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Configuration Management: Baselines, Provisioning and Automation](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-configuration-management-baselines-automation/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Identification decides what is tracked, control decides whether a change may happen, status accounting records where each item stands, and auditing checks that reality matches the record.
  - Must know: Only an audit of live systems against the baseline finds changes that bypassed the process; consistent records cannot reveal what was never recorded.
- [ ] **Apply foundational security operations concepts**
  <br>Scope named in the title (e.g., Defense in Depth (DiD)). Need-to-know/least privilege; Separation of Duties (SoD) and responsibilities; Privileged account management; Job rotation.
  - 📖 Lesson: [CISSP Foundational Security Operations: Least Privilege, SoD, PAM and Job Rotation](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-foundational-security-operations-concepts/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Defense in depth means the failure or bypass of one control does not by itself expose the asset; layers that share an administrator identity, key or platform fail together.
  - Must know: Count layers by function: a design with only preventive controls has no depth against the attack that gets through; add detection with someone who acts on it.
- [ ] **Apply resource protection**
  <br>Media management; Media protection techniques (e.g., archiving, encryption, disposal/reuse); Data states (e.g., in use, in transit, at rest).
  - 📖 Lesson: [CISSP Resource Protection: Media Management, Media Protection and Data States](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-resource-protection-media-management-data-states/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A media librarian's check-out log gives accountability for who holds each item; regular inventory reconciliation is the control that detects missing media.
  - Must know: Fire safes are rated by interior conditions: a paper-rated safe limits only temperature, at a level that destroys tapes and disks, so media needs a data-media rating that also limits humidity.
- [ ] **Conduct incident management**
  <br>Detection; Response; Mitigation; Reporting; Recovery; Remediation; Lessons learned.
  - 📖 Lesson: [CISSP Incident Management: Detection, Response, Mitigation, Recovery and Lessons Learned](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-incident-management-response-lifecycle/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: ISC2's incident management order is detection, response, mitigation, reporting, recovery, remediation, lessons learned.
  - Must know: An event is any observable occurrence; an incident harms or credibly threatens confidentiality, integrity or availability, or breaches policy. Validate an alert before declaring an incident.
- [ ] **Operate and maintain detection and preventative measures**
  <br>Firewalls (e.g., next generation, web application, network); Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS); Allowlist/Denylist; Third-party provided security services (e.g., Distributed Denial of Service (DDoS) scrubbing services, managed security service provider); Sandboxing; Honeypots/honeynets; Endpoint Protection (e.g., anti-malware, Endpoint Detection and Response (EDR), Extended Detection and Response (XDR)); Machine Learning (ML) and Artificial Intelligence (AI) based tools.
  - 📖 Lesson: [CISSP Detection and Preventative Measures: Firewalls, IDS/IPS, EDR, Sandboxing and Honeypots](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-firewalls-ids-ips-edr-sandboxing-honeypots/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: A control can only block what it can read: ports and state for network firewalls, the application for an NGFW, the HTTP request for a WAF, which must see decrypted traffic.
  - Must know: Firewall rules are first-match: a specific rule below a broader match is shadowed, and the implicit deny only catches unmatched traffic.
- [ ] **Implement and support patch and vulnerability based management**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Patch and Vulnerability Management: Prioritize, Test, Deploy and Verify](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-patch-and-vulnerability-management/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: You cannot patch what you do not know you have: the asset inventory comes before scanning, advisories and timeframes.
  - Must know: CVE names a flaw, CVSS rates its severity, EPSS forecasts exploitation activity in the next 30 days, and KEV records exploitation that has happened.
- [ ] **Understand and participate in change management processes**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Change Management: Impact Analysis, CAB, Emergency Changes and Back-Out Plans](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-change-management-process/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Change management prevents harm by assessing impact and getting independent approval before a change, not by detecting problems afterwards.
  - Must know: Order: request, impact and risk assessment, approve or reject, test, schedule and implement, document, review and close.
- [ ] **Implement recovery strategies**
  <br>Backup storage strategies (e.g., cloud storage, onsite, offsite, immutable, encrypted); Recovery site strategies (e.g., cold vs. warm vs. hot, resource capacity agreements); Multiple processing sites; System resilience, High Availability (HA), Quality of Service (QoS), and fault tolerance.
  - 📖 Lesson: [CISSP Recovery Strategies: Backups, Recovery Sites and High Availability](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-recovery-strategies-backup-sites-high-availability/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Incremental restores need the last full plus every incremental since; differential restores need the last full plus only the latest differential.
  - Must know: Keep backups both onsite (fast routine restores) and offsite, far enough away that one event cannot destroy both copies and the primary site.
- [ ] **Implement Disaster Recovery (DR) processes**
  <br>Response; Personnel; Communications (e.g., methods, prioritization); Assessment; Restoration; Training and awareness; Lessons learned; Metrics (e.g., baseline, Mean Time to Resolve (MTTR), Mean Time Between Failures (MTBF)).
  - 📖 Lesson: [CISSP Disaster Recovery Processes: Response, Communications, Restoration and MTTR/MTBF Metrics](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-disaster-recovery-processes-mttr-mtbf/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: People first: evacuate and protect life before failover, media or customer notices.
  - Must know: Only the authority named in the DRP (with alternates) declares a disaster; everyone else reports and escalates.
- [ ] **Test disaster recovery plans (DRP)**
  <br>Read-through/tabletop; Walkthrough; Simulation; Parallel; Full interruption; Communications (e.g., internal/external).
  - 📖 Lesson: [CISSP Disaster Recovery Plan Testing: Read-Through to Full Interruption](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-disaster-recovery-plan-testing/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: The ladder, least to most disruptive: read-through/tabletop, walkthrough, simulation, parallel, full interruption.
  - Must know: Read-through/tabletop and walkthrough are discussion-based: they test the plan's content and people's understanding, never whether systems actually recover.
- [ ] **Participate in Business Continuity (BC) planning exercises**
  <br>No bullets listed; the sub-domain title is the full official scope.
  - 📖 Lesson: [CISSP Business Continuity Exercises: Tabletops, Roles, Hotwash and After-Action Reports](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-business-continuity-exercises-tabletop-aar/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: An exercise validates a plan through a simulated emergency; a test measures whether a system or component works; training teaches people their roles.
  - Must know: Objectives come first and must describe an observable, measurable result tied to the plan; evaluation criteria are set from them before the exercise.
- [ ] **Implement and manage physical security**
  <br>External security controls; Internal security controls.
  - 📖 Lesson: [CISSP Physical Security: External and Internal Controls, Alarms, Badges and Visitors](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-physical-security-external-internal-controls/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Sub-domain 7.14 is operational: choose, run, monitor and measure existing external and internal physical controls; facility design sits in 3.8 and 3.9.
  - Must know: Fences, gates and barriers delay; perimeter sensors detect; cameras let a monitor assess a perimeter alarm before sending a guard.
- [ ] **Address personnel safety and security concerns**
  <br>Travel; Security training and awareness; Emergency management; Duress.
  - 📖 Lesson: [CISSP Personnel Safety: Emergency Management, Duress, Travel and Safety Training](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-personnel-safety-travel-duress-emergency/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Life safety comes first in every emergency: people before data, assets, business functions and evidence; security exposure is handled after everyone is safe.
  - Must know: The occupant emergency plan protects people in one facility during a physical threat; it is coordinated with the building owner, and tenants build on it rather than writing a conflicting plan.

### Domain 8: Software Development Security

**Weight: 11%.** Security in the SDLC (SSDF, SBOM, shift left), controls in development ecosystems (memory-safe languages, CI/CD, SAST/DAST), assessing software security, the security impact of acquired software (COTS, open source, cloud including FaaS), and secure coding.

- [ ] **Understand and integrate security in the Software Development Life Cycle (SDLC)**
  <br>Development methodologies (e.g., Agile, Waterfall, DevOps, DevSecOps, Scaled Agile Framework); Maturity models (e.g., Capability Maturity Model (CMM), Software Assurance Maturity Model (SAMM)); Operation and maintenance; Change management; Integrated Product Team; Secure Software Development Framework (SSDF) and Software Bill of Materials (SBOM) requirements; Shift left.
  - 📖 Lesson: [CISSP Secure SDLC: Methodologies, DevSecOps, Maturity Models, SSDF and SBOM](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-sdlc-ssdf-sbom-devsecops-maturity-models/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Waterfall needs security requirements up front because late change is costly; Agile and DevOps need security revisited every iteration and automated in the pipeline.
  - Must know: The Spiral model is risk-driven: each cycle includes a risk analysis, often with a prototype, and stakeholders decide whether to fund the next cycle.
- [ ] **Identify and apply security controls in software development ecosystems**
  <br>Programming languages (e.g., memory safe, object-oriented); Libraries; Tool sets; Integrated Development Environment; Runtime; Continuous Integration and Continuous Delivery (CI/CD); Software configuration management (CM); Code repositories; Application security testing (e.g., Static Application Security Testing (SAST), Dynamic Application Security Testing (DAST)).
  - 📖 Lesson: [CISSP Development Ecosystem Security: Memory-Safe Languages, CI/CD, SAST and DAST](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-development-ecosystem-security-cicd-sast-dast/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Memory-safe languages remove buffer overflows and use-after-free in safe code; unsafe blocks, native libraries called through FFI, injection and logic flaws remain.
  - Must know: Memory-safe roadmaps: new code in memory-safe languages, migrate the most exposed code first, and harden what stays in C or C++ meanwhile.
- [ ] **Assess the effectiveness of software security**
  <br>Auditing and logging of changes; Risk analysis and mitigation.
  - 📖 Lesson: [CISSP 8.3: Assessing Software Security Effectiveness — Change Auditing, Logging and Risk](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-software-security-effectiveness-audit-risk/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: An audit entry for a change records who, when, which object, the before and after values and the source; a shared service account must carry the end user's identity.
  - Must know: Session IDs, tokens, passwords, keys and full card numbers never go into logs; protecting the log still exposes them to every reader, so truncate, mask or remove them.
- [ ] **Assess security impact of acquired software**
  <br>Commercial-Off-The-Shelf (COTS); Open source (e.g., Software Composition Analysis (SCA)); Third-party; Managed services (e.g., enterprise applications); Cloud services (e.g., Software as a Service (SaaS), Infrastructure as a Service (IaaS), Platform as a Service (PaaS), Function as a Service (FaaS)).
  - 📖 Lesson: [CISSP Acquired Software Security: COTS, Open Source, Third-Party, Managed and Cloud Services](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-acquired-software-security-cots-open-source-cloud/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: Tier acquired software by the data it handles and the access it gets, not by price, supplier size or user count, and reassess when data flows, integrations or the supplier change.
  - Must know: Without source code, rank COTS evidence by independence (accredited lab and the buyer's own testing over vendor questionnaires and attestations) and check that it covers the version and edition you will run.
- [ ] **Define and apply secure coding guidelines and standards**
  <br>Security weaknesses and vulnerabilities at the source-code level; Security of Application Programming Interfaces (API); Secure coding practices.
  - 📖 Lesson: [CISSP 8.5: Secure Coding Guidelines, Source-Code Weaknesses and API Security](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/cissp-secure-coding-guidelines-api-security/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
  - Must know: CWE names a type of coding weakness; CVE names one disclosed vulnerability in a product; CVSS scores severity; CAPEC describes attack patterns. The CWE Top 25 ranks weakness types for prioritisation.
  - Must know: Injection is fixed by separating code from data: bound parameters for SQL values, allowlisted identifiers for names that cannot be bound, and argument arrays with no shell for OS commands.

## How to study for CISSP

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CISSP revision notes](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CISSP practice questions](https://www.savemycert.com/practice/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CISSP mock exam](https://www.savemycert.com/mocks/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CISSP cheat sheet](https://www.savemycert.com/cheat-sheet/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CISSP questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [CISSP Certification Exam Outline (ISC2; the outline effective 15 April 2027 is linked from this page)](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline): the official source (ISC2)
- [CISSP certification overview](https://www.savemycert.com/certifications/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide)
- [CISSP revision notes](https://www.savemycert.com/revision/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide): every lesson, free with an account
- [CISSP practice questions](https://www.savemycert.com/practice/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide): with an explanation on every option
- [CISSP mock exams](https://www.savemycert.com/mocks/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CISSP cheat sheet](https://www.savemycert.com/cheat-sheet/isc2-certified-information-systems-security-professional/?utm_source=github&utm_medium=readme&utm_campaign=cissp-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by ISC2. ISC2 Certified Information Systems Security Professional (CISSP) and CISSP are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
