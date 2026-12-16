# Awesome-Data-Masking-Protection

# Top Data Masking & Protection Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dynamic & Static Data Masking, PII/PHI Discovery & Redaction, Tokenization & Format-Preserving Encryption (FPE), Synthetic Data Anonymization & Privacy Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Masking & Protection**. These tools discover, classify, redact, tokenize, encrypt, and anonymize sensitive personal identifiable information (PII), protected health information (PHI), and payment card data (PCI) across production databases, cloud warehouses, LLM prompt pipelines, and non-production staging clones.

**Examples** include Palantir Data Protection and Masking, Immuta, Privacera, Delphix (Perforce), Skyflow, Baffle, Protegrity, Thales CipherTrust, Informatica Data Privacy Management, and BigID (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for PII detection & redaction (`Microsoft Presidio`, `Piicatcher`, `LLM Guard`), database anonymization & static/dynamic masking (`PostgreSQL Anonymizer`, `pgcrypto`, `pg_masking`, `Greenmask`, `MySQL-Anonymizer`), privacy engineering & synthetic data (`Fides`, `SDV — Synthetic Data Vault`, `ARX Data Anonymization`), and cryptographic tokenization & secrets/key vaults (`OpenBao / HashiCorp Vault`, `Apache Ranger`, `Open Policy Agent`) — ideal for security engineers, DBAs, and privacy architects building sovereign data protection stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Data Protection and Masking (Foundry)](https://palantir.com)**  
  Enterprise data governance and security suite enforcing purpose-based access controls, dynamic column/row masking, cryptographic hashing, and fine-grained sensitivity markings across operational ontologies.

- **[Immuta](https://immuta.com)**  
  Cloud data security platform automating attribute-based access control (ABAC), dynamic data masking, k-anonymization, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift.

- **[Privacera](https://privacera.com)**  
  Enterprise data governance and privacy platform (founded by the creators of Apache Ranger) providing unified fine-grained access control, encryption, and dynamic PII masking across hybrid clouds.

- **[Skyflow](https://skyflow.com)**  
  Zero-trust Data Privacy Vault API isolating, tokenizing, and governing sensitive PII, PCI, and PHI records with polymorphic encryption and fine-grained access workflows.

- **[Delphix (by Perforce)](https://delphix.com)**  
  Automated DevOps data virtualization and static data masking platform delivering compliant, referentially intact masked database copies for staging, QA, and AI training.

- **[Protegrity](https://protegrity.com)**  
  Enterprise data-centric security platform offering vaultless tokenization, format-preserving encryption (FPE), and fine-grained data masking across cloud warehouses and mainframes.

- **[Baffle](https://baffle.io)**  
  No-code data protection and privacy-preserving analytics platform providing application-level encryption, dynamic data masking, and tokenization without modifying existing app code.

- **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)**  
  Enterprise data discovery, classification, transparent encryption, key management, and format-preserving tokenization suite for regulated hybrid cloud environments.

- **[Informatica Cloud Data Governance & Privacy](https://informatica.com)**  
  AI-powered enterprise data privacy suite uniting automated PII discovery, risk scoring, persistent/dynamic data masking, and subject registry workflows.

- **[BigID](https://bigid.com)**  
  Enterprise data intelligence platform specializing in ML-driven sensitive data discovery, PII/PHI classification, data minimization, and privacy compliance automation.

## Open-Source GitHub Projects

- **[Microsoft Presidio](https://github.com)**  
  Leading open-source context-aware PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://gitlab.com)**  
  Native PostgreSQL extension providing declarative SQL masking rules (`MASKED WITH`), dynamic masking for restricted roles, static in-place anonymization, and anonymous `pg_dump` exports.

- **[Greenmask](https://github.com)**  
  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.

- **[Fides (Ethyca)](https://github.com)**  
  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and data masking pipelines.

- **[Apache Ranger](https://github.com)**  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking (`Redact`, `Hash`, `Partial Mask`) across lakehouses.

- **[SDV (Synthetic Data Vault)](https://github.com)**  
  Comprehensive open-source Python ecosystem for generating statistically faithful, privacy-safe synthetic tabular, relational, and time-series datasets to replace production PII in testing/ML.

- **[ARX Data Anonymization Tool](https://github.com)**  
  Comprehensive open-source software for anonymizing sensitive personal data using formal mathematical privacy models including *k*-anonymity, *l*-diversity, *t*-closeness, and differential privacy.

- **[OpenBao](https://github.com)** & **[HashiCorp Vault Transit Engine](https://github.com)**  
  Open-source secrets management and encryption-as-a-service engines supporting convergent encryption, key rotation, and cryptographic tokenization for sensitive application fields.

- **[LLM Guard (Protect AI)](https://github.com)**  
  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.

- **[Piicatcher (Tokern)](https://github.com)**  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

- **[Open Policy Agent (OPA)](https://github.com)**  
  CNCF-graduated policy-as-code engine (`Rego`) frequently integrated with API gateways and Trino to enforce dynamic column masking and row-level filtering rules at query time.

- **[DataHub](https://github.com)** & **[OpenMetadata](https://github.com)**  
  Open-source active metadata and governance platforms supporting automated PII profiling tags, sensitivity classifications, and lineage-driven impact tracking.

- **[OpenDP](https://github.com)**  
  Open-source suite of vetted differential privacy algorithms built by Harvard researchers for releasing aggregate statistics from sensitive datasets with mathematical privacy guarantees.

- **[CrypTen (Meta Research)](https://github.com)** & **[TenSEAL (OpenMined)](https://github.com)**  
  Open-source privacy-preserving machine learning libraries enabling encrypted inference and analytics via Secure Multi-Party Computation (MPC) and Homomorphic Encryption.

- **[DBmasker / Anonimatron](https://github.com)**  
  Cross-platform open-source database anonymizer written in Java supporting deterministic synonym replacement and GDPR-compliant test-data generation across PostgreSQL, MySQL, and Oracle.

- **[Stirling-PDF](https://github.com)**  
  Self-hosted web application offering automated regex/manual redaction, metadata stripping, and sanitization for sensitive financial, legal, and medical PDF documents.

- **[Gitleaks](https://github.com)** & **[TruffleHog](https://github.com)**  
  High-speed open-source scanners detecting hardcoded secrets, API tokens, and sensitive credentials across Git repositories, S3 buckets, and logs before exposure.

### Additional Strong Open-Source Options

- **[Trino](https://github.com)** with OPA or Apache Ranger plugins for centralized SQL query-time column masking and row filtering across federated data sources.
- **[Faker](https://github.com)** and **[Mimesis](https://github.com)** for fast, locale-aware synthetic PII generation (names, addresses, phone numbers, tax IDs) in Python ETL/masking scripts.
- **[pgcrypto (PostgreSQL)](https://github.com)** for native database-level symmetric/asymmetric encryption, HMAC hashing, and cryptographic digests.
- **[Data Contracts CLI (`datacontract-cli`)](https://github.com)** for declaring `pii: true` and classification rules in YAML data contracts enforced in CI/CD.
- Many community **dbt PII Masking Macros** automatically applying dynamic masking policies on Snowflake, BigQuery, Databricks, and PostgreSQL views.
