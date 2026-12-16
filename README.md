<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Masking &amp; Protection Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=whit" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Masking-Protection/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Masking-Protection?style=social" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Data Masking & Protection

## 🔐 Top Data Masking, PII Redaction & Privacy Engineering Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  

*Focused on Dynamic & Static Data Masking, PII/PHI Discovery & Redaction, Tokenization & Format-Preserving Encryption (FPE), Synthetic Data Anonymization, and GDPR/CCPA/HIPAA/DPDP Privacy Compliance*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Masking & Protection**. These tools discover, classify, redact, tokenize, encrypt, and anonymize sensitive personally identifiable information (PII), protected health information (PHI), and payment card data (PCI-DSS) across production databases, cloud data warehouses (Snowflake, Databricks, BigQuery, Redshift), LLM prompt pipelines, and non-production staging clones.

> **Keywords:** Data Masking, Dynamic Data Masking (DDM), Static Data Masking (SDM), PII Redaction, PHI Anonymization, Tokenization, Format-Preserving Encryption (FPE), Synthetic Data Generation, Data Privacy Vault, DSPM, GDPR, CCPA, HIPAA, DPDP.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🐙 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global data masking market is valued at approximately **$1.1B–$1.35B in 2025** and is projected to reach **$1.3B–$1.54B in 2026** (10.4%–15.8% CAGR), driven by stricter privacy regulations (CCPA, DORA, DPDP Act), cloud DevOps adoption, and AI data governance. The sector is **moderately fragmented**: established enterprise giants (such as IBM, Oracle, and Informatica) hold substantial share with broad governance suites, while specialized security vendors and cloud-native startups compete actively on agile, AI-driven PII discovery and automated pipeline integration.

## ☁️ SaaS / Hosted Platforms

| Product | Description | Company Size (Valuation / Revenue) | Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Palantir Data Protection and Masking (Foundry)](https://palantir.com)** | Enterprise data governance and security suite enforcing purpose-based access controls, dynamic column/row masking, cryptographic hashing, and fine-grained sensitivity markings across operational ontologies. | ~$360B–$435B market cap (~$7.2B TTM revenue) | ~$1M+/yr enterprise contracts (symbolic £1 discovery packages on UK G-Cloud) | No public free tier; developer/builder portal (`build.palantir.com`) for AIP/Foundry workflows & guided enterprise Bootcamps |
| **[Thales CipherTrust Data Security Platform](https://thalesgroup.com)** | Enterprise data discovery, classification, transparent encryption, key management, and format-preserving tokenization suite for regulated hybrid cloud environments. | ~€56.3B market cap (~€22.8B TTM revenue) | Modular enterprise quotes (DPoD/CDSPaaS usage-based subscriptions) | Free-forever Community Edition (CipherTrust Manager + 2 enterprise CipherTrust Connectors); 90-day free trial for CRDP & Secrets Management |
| **[Informatica Cloud Data Governance & Privacy](https://informatica.com)** | AI-powered enterprise data privacy suite uniting automated PII discovery, risk scoring, persistent/dynamic data masking, and subject registry workflows. | ~$7.5B–$7.9B market cap (~$1.6B–$1.8B annual revenue) | Starts ~$100,000+/yr (IPU consumption-based via IDMC) | 30-day free trial for modular IDMC services (sandboxed, limited data capacity); PoC required for full CDGP |
| **[BigID](https://bigid.com)** | Enterprise data intelligence platform specializing in ML-driven sensitive data discovery, PII/PHI classification, data minimization, and privacy compliance automation. | ~$1B–$1.25B valuation (~$108M+ ARR) | Starts ~$25,000/yr (Express tier; standard enterprise $75K–$175K+/yr) | No self-serve free tier; guided PoCs and risk assessments via sales |
| **[Immuta](https://immuta.com)** | Cloud data security platform automating attribute-based access control (ABAC), dynamic data masking, k-anonymization, and real-time query auditing across Snowflake, Databricks, BigQuery, and Redshift. | ~$1B valuation (~$23.5M–$100M est. ARR) | Enterprise quote-based (scaled by user types, connectors & environments) | No self-serve free tier; time-bound guided PoC/demo (~few weeks, isolated test cloud/non-prod schemas) |
| **[Delphix (by Perforce)](https://delphix.com)** | Automated DevOps data virtualization and static data masking platform delivering compliant, referentially intact masked database copies for staging, QA, and AI training. | ~$476M est. acquisition value (~$124M ARR) | Enterprise subscription quote (scaled by data environments & systems integrated) | No self-serve free tier; guided PoC/custom demo via Perforce sales engineering |
| **[Skyflow](https://skyflow.com)** | Zero-trust Data Privacy Vault API isolating, tokenizing, and governing sensitive PII, PCI, and PHI records with polymorphic encryption and fine-grained access workflows. | ~$290M–$410M valuation (~$24M–$30M+ est. revenue) | Starts in high tens of thousands/yr (avg. ~$195,000/yr ACV, priced by data subjects/records protected) | No permanent public free tier; structured free trial/sandbox evaluation provisioned case-by-case |
| **[Privacera](https://privacera.com)** | Enterprise data governance and privacy platform (founded by the creators of Apache Ranger) providing unified fine-grained access control, encryption, and dynamic PII masking across hybrid clouds. | ~$63.5M–$68M total funding (~$22M–$38.5M est. ARR) | Enterprise quote-based (scaled by data sources & cloud environments) | No self-serve free tier; tailored pilot/PoC evaluations via sales |
| **[Protegrity](https://protegrity.com)** | Enterprise data-centric security platform offering vaultless tokenization, format-preserving encryption (FPE), and fine-grained data masking across cloud warehouses and mainframes. | Privately held (~$50M–$100M est. revenue) | Enterprise quote-based (scaled by cloud/hybrid pipelines) | No production free trial; AI Developer Edition & API Playground (restricted to simulated data/non-prod, limited throughput) |
| **[Baffle](https://baffle.io)** | No-code data protection and privacy-preserving analytics platform providing application-level encryption, dynamic data masking, and tokenization without modifying existing app code. | ~$80M Series B valuation (~$3.3M–$7.6M est. ARR) | Enterprise B2B subscription quote (scaled by protected data stores & encryption volume) | No public free tier or self-serve trial; customized PoCs/pilots via sales engineering |



## 🐙 Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)** [![GitHub Repo stars](https://img.shields.io/github/stars/Stirling-Tools/Stirling-PDF?style=social&color=white)](https://github.com/Stirling-Tools/Stirling-PDF/stargazers)  
  Self-hosted web application offering automated regex/manual redaction, metadata stripping, and sanitization for sensitive financial, legal, and medical PDF documents.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub Repo stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard secrets management and Transit encryption-as-a-service engine supporting convergent encryption, key rotation, and cryptographic tokenization.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub Repo stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  High-speed open-source scanner detecting hardcoded secrets, API tokens, and sensitive credentials across Git repositories and CI/CD pipelines before exposure.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub Repo stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Open-source secrets and PII scanner finding and verifying leaked credentials across Git history, S3 buckets, Docker images, and filesystem logs.

- **[Faker](https://github.com/joke2k/faker)** [![GitHub Repo stars](https://img.shields.io/github/stars/joke2k/faker?style=social&color=white)](https://github.com/joke2k/faker/stargazers)  
  Popular Python library for fast, locale-aware synthetic PII generation (names, addresses, phone numbers, tax IDs) in ETL and data-masking scripts.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata and governance platform supporting automated PII profiling tags, sensitivity classifications, and lineage-driven impact tracking.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine supporting centralized query-time column masking and row-level filtering across federated data sources via OPA or Apache Ranger.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Open-source active metadata platform for data discovery, PII/PHI classification tags, and end-to-end compliance governance.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  CNCF-graduated policy-as-code engine (`Rego`) frequently integrated with API gateways and Trino to enforce dynamic column masking and row-level filtering rules at query time.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Leading open-source context-aware PII detection and anonymization SDK identifying, redacting, hashing, or masking sensitive entities across structured tables, free text, and images.

- **[OpenBao](https://github.com/openbao/openbao)** [![GitHub Repo stars](https://img.shields.io/github/stars/openbao/openbao?style=social&color=white)](https://github.com/openbao/openbao/stargazers)  
  Linux Foundation open-source fork of Vault providing secrets management, encryption-as-a-service, and cryptographic tokenization for sensitive application fields.

- **[Mimesis](https://github.com/lk-geimfari/mimesis)** [![GitHub Repo stars](https://img.shields.io/github/stars/lk-geimfari/mimesis?style=social&color=white)](https://github.com/lk-geimfari/mimesis/stargazers)  
  High-performance Python synthetic data generator producing realistic, locale-specific fake PII for testing, staging databases, and anonymization pipelines.

- **[Neosync](https://github.com/nucleuscloud/neosync)** [![GitHub Repo stars](https://img.shields.io/github/stars/nucleuscloud/neosync?style=social&color=white)](https://github.com/nucleuscloud/neosync/stargazers)  
  Open-source developer-first data anonymization and synthetic data orchestration platform for Postgres, MySQL, and S3 with referential integrity.

- **[SDV (Synthetic Data Vault)](https://github.com/sdv-dev/SDV)** [![GitHub Repo stars](https://img.shields.io/github/stars/sdv-dev/SDV?style=social&color=white)](https://github.com/sdv-dev/SDV/stargazers)  
  Comprehensive open-source Python ecosystem for generating statistically faithful, privacy-safe synthetic tabular, relational, and time-series datasets to replace production PII in testing/ML.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub Repo stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for LLM pipelines featuring real-time PII/secret detection, vault-backed deanonymization, and prompt-injection protection before prompts reach external models.

- **[Greenmask](https://github.com/GreenmaskIO/greenmask)** [![GitHub Repo stars](https://img.shields.io/github/stars/GreenmaskIO/greenmask?style=social&color=white)](https://github.com/GreenmaskIO/greenmask/stargazers)  
  Modern open-source PostgreSQL database anonymization, subsetting, and synthetic data replacement utility written in Go with deterministic consistency across foreign keys.

- **[CrypTen (Meta Research)](https://github.com/facebookresearch/CrypTen)** [![GitHub Repo stars](https://img.shields.io/github/stars/facebookresearch/CrypTen?style=social&color=white)](https://github.com/facebookresearch/CrypTen/stargazers)  
  Open-source privacy-preserving machine learning library built on PyTorch enabling encrypted inference and analytics via Secure Multi-Party Computation (MPC).

- **[Synth](https://github.com/getsynth/synth)** [![GitHub Repo stars](https://img.shields.io/github/stars/getsynth/synth?style=social&color=white)](https://github.com/getsynth/synth/stargazers)  
  Open-source declarative data generator written in Rust for creating realistic, anonymized test data from JSON schemas.

- **[Data Contracts CLI (`datacontract-cli`)](https://github.com/datacontract/datacontract-cli)** [![GitHub Repo stars](https://img.shields.io/github/stars/datacontract/datacontract-cli?style=social&color=white)](https://github.com/datacontract/datacontract-cli/stargazers)  
  Open-source CLI for declaring `pii: true` and data classification rules in YAML data contracts enforced in CI/CD.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Industry-standard open-source data security framework providing tag-based access control, row-level filtering, and dynamic column masking (`Redact`, `Hash`, `Partial Mask`) across lakehouses.

- **[TenSEAL (OpenMined)](https://github.com/OpenMined/TenSEAL)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenMined/TenSEAL?style=social&color=white)](https://github.com/OpenMined/TenSEAL/stargazers)  
  Open-source library for performing homomorphic encryption operations on tensors, enabling privacy-preserving analytics and ML on encrypted data.

- **[ARX Data Anonymization Tool](https://github.com/arx-deidentifier/arx)** [![GitHub Repo stars](https://img.shields.io/github/stars/arx-deidentifier/arx?style=social&color=white)](https://github.com/arx-deidentifier/arx/stargazers)  
  Comprehensive open-source software for anonymizing sensitive personal data using formal mathematical privacy models including *k*-anonymity, *l*-diversity, *t*-closeness, and differential privacy.

- **[Gretel Synthetics](https://github.com/gretelai/gretel-synthetics)** [![GitHub Repo stars](https://img.shields.io/github/stars/gretelai/gretel-synthetics?style=social&color=white)](https://github.com/gretelai/gretel-synthetics/stargazers)  
  Open-source Python library for generating differentially private synthetic structured and unstructured datasets.

- **[Fides (Ethyca)](https://github.com/ethyca/fides)** [![GitHub Repo stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform enabling developers to declare privacy taxonomies as code and automate GDPR/CCPA/DPDP Right-to-Erasure, consent, and data masking pipelines.

- **[OpenDP](https://github.com/opendp/opendp)** [![GitHub Repo stars](https://img.shields.io/github/stars/opendp/opendp?style=social&color=white)](https://github.com/opendp/opendp/stargazers)  
  Open-source suite of vetted differential privacy algorithms built by Harvard researchers for releasing aggregate statistics from sensitive datasets with mathematical privacy guarantees.

- **[Scrubadub](https://github.com/LeapBeyond/scrubadub)** [![GitHub Repo stars](https://img.shields.io/github/stars/LeapBeyond/scrubadub?style=social&color=white)](https://github.com/LeapBeyond/scrubadub/stargazers)  
  Open-source Python library for detecting and removing personally identifiable information (PII) from dirty free-text fields.

- **[Piicatcher (Tokern)](https://github.com/tokern/piicatcher)** [![GitHub Repo stars](https://img.shields.io/github/stars/tokern/piicatcher?style=social&color=white)](https://github.com/tokern/piicatcher/stargazers)  
  Open-source sensitive data discovery scanner inspecting relational databases and cloud warehouses to identify and catalog PII/PHI columns automatically.

- **[Anonimatron](https://github.com/realrolfje/anonimatron)** [![GitHub Repo stars](https://img.shields.io/github/stars/realrolfje/anonimatron?style=social&color=white)](https://github.com/realrolfje/anonimatron/stargazers)  
  Cross-platform open-source database anonymizer written in Java supporting deterministic synonym replacement and GDPR-compliant test-data generation across PostgreSQL, MySQL, and Oracle.

- **[PostgreSQL Anonymizer (`postgresql_anonymizer`)](https://gitlab.com/dalibo/postgresql_anonymizer)** [![GitLab Stars](https://img.shields.io/gitlab/stars/dalibo%2Fpostgresql_anonymizer?style=social&color=white)](https://gitlab.com/dalibo/postgresql_anonymizer/-/starrers)  
  Native PostgreSQL extension providing declarative SQL masking rules (`MASKED WITH`), dynamic masking for restricted roles, static in-place anonymization, and anonymous `pg_dump` exports.

- **[pgcrypto (PostgreSQL)](https://www.postgresql.org/docs/current/pgcrypto.html)**  
  Native PostgreSQL core module for database-level symmetric/asymmetric encryption, HMAC hashing, and cryptographic digests.

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update SaaS platforms or open-source data masking/protection tools. Keep descriptions factual, include official links, and follow the existing table/list formatting.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Masking-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Masking-Protection&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Data Masking & Protection**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** it to build your own privacy & security stack
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

This repository is for informational and educational purposes only. Pricing, company valuations, and Stars_Counts are based on publicly available data at the time of update and are subject to change.
