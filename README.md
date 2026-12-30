# Mama Africa Legal & Compliance

**Product:** Mama Africa — One Mother. One People. One Africa.  
**Proposed operator:** DARCHUMS GLOBAL AI GROUP  
**Repository:** https://github.com/Dax2016/MamaAfrica-legal  
**Status:** Public policy set approved by DARCHUMS legal team on 30 December 2026  
**Policy baseline:** 30 December 2026  
**Initial jurisdictional baseline:** Republic of South Africa, with additional country schedules required before launch in each market.

## Purpose

This repository is the controlled source of truth for Mama Africa's public legal notices, user agreements, privacy disclosures and internal compliance procedures. Android, web and backend systems must link to the published versions here rather than maintaining independent copies.

## Important status notice

The product owner has confirmed that the public policy set has been reviewed and approved by the DARCHUMS legal team. This internal approval is not represented as an external legal opinion or a certification of regulatory compliance. Public documents identify DARCHUMS GLOBAL AI GROUP as a trading name, not as a separate registered legal entity.

Public policies are versioned in `public/`. Technical controls, country-specific requirements and regulated-feature enablement are tracked separately in `docs/RELEASE-GATES.md`; internal policy approval does not by itself certify that every feature or country-specific control is implemented.

## Operator identity — verification required

The product owner has identified **DARCHUMS GLOBAL AI GROUP** as the intended operating and contracting name. Before publication, confirm and complete:

- Registered legal name and legal form (company, close corporation, partnership, sole proprietor or other).
- Country and place of registration; registration number, if applicable.
- Registered and principal business addresses.
- Address for service of legal documents.
- Public telephone number, support email and privacy contact email.
- Information Officer and Deputy Information Officer details, where applicable, and registration status.
- Whether another group company, affiliate or third party is actually the contracting party, responsible party/controller, marketplace supplier or payment provider.

Do not invent or infer any of these particulars.

## Repository structure

- `public/` — user-facing terms, notices and policies.
- `internal/` — governance procedures and compliance working records; do not publish these indiscriminately.
- `docs/` — document control, release gates, jurisdiction register and integration contract.

## Document control

Every public document must have a stable identifier, version, approval date, effective date, language, change history and accessible archived version. The application must store the exact document version accepted by each user. Material changes must trigger a legally reviewed re-acceptance process where required.

## Product and implementation facts

The reviewed application branch includes account registration and login, profiles, country and language preferences, interests, community posts, reactions, groups, direct messages, user blocking, business profiles, marketplace and opportunity modules, and an AI gateway configured to select an OpenAI or Gemini provider. The AI gateway checks versioned AI consent and records usage metadata. These facts do not prove that every module is generally available or that every operational control is complete.

The public privacy notice intentionally does not name hosting, analytics, payment, advertising or messaging vendors until the actual production inventory, contracts, processing locations and data flows have been verified.

## Legal reference starting points

- South Africa Information Regulator: https://inforegulator.org.za/popia/
- South Africa PAIA resources: https://inforegulator.org.za/paia/
- South African Government legislation: https://www.gov.za/
- Kenya Office of the Data Protection Commissioner: https://www.odpc.go.ke/
- Nigeria Data Protection Commission: https://ndpc.gov.ng/
- EU GDPR: https://eur-lex.europa.eu/eli/reg/2016/679/oj
- EU Digital Services Act: https://eur-lex.europa.eu/eli/reg/2022/2065/oj

## Licence and ownership

The existing repository MIT licence must be reviewed against the intended ownership and use of legal content, brand assets, trademarks and templates. A software licence is not a substitute for a legal-document approval process and does not grant rights to Mama Africa or DARCHUMS trademarks.
