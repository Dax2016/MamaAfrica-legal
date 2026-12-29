# Mama Africa — AI Processing and Consent Notice

**Document ID:** MA-AI  
**Version:** 0.1-draft  
**Status:** REVIEW REQUIRED — NOT EFFECTIVE  
**Owner:** DARCHUMS GLOBAL AI GROUP  
**Effective date:** [AFTER APPROVAL]

## 1. What this notice covers

This notice applies when you deliberately use an AI-powered feature in Mama Africa, such as writing assistance, translation, summarisation or other supported intelligence features. It supplements the Privacy Policy and does not replace it.

## 2. Providers and routing

The backend gateway is designed to select one configured provider for a request: OpenAI or Google Gemini. The provider and model can change through server configuration. The production provider, model identifier, provider account, processing region and subprocessors must be published in a maintained provider register before the feature is enabled.

A provider is not necessarily used for every feature or every request. The client must not contain provider API secrets. Direct client-side AI integrations, if introduced, require a separate privacy, security, App Check, quota and consent assessment.

## 3. Information sent

The content you enter or upload for an AI task may be sent to the selected provider, together with system instructions and technical request metadata. The AI service may return generated text and usage metadata. Do not submit passwords, payment credentials, confidential business information or another person's sensitive information unless the feature expressly supports it and you have authority.

The current backend usage ledger is designed to record provider, model, request status, token counts, request identifier and cost metadata. It is not designed to store prompt text in that ledger. Other application, network, provider or infrastructure logs must be audited before we make any broader statement about content retention.

## 4. Purpose and lawful basis

We process the request to provide the AI feature you invoke. Where consent is the applicable basis, we ask for separate, informed and versioned consent before the request. General acceptance of the Terms or Privacy Policy is not AI consent. You may withdraw AI consent; doing so may make AI features unavailable. Withdrawal does not undo processing already lawfully performed.

## 5. Provider retention and model training

Provider retention, abuse monitoring, training use, deletion and regional processing depend on the exact provider product, account settings and contract in effect at the time. We will not promise that providers never retain inputs or never use them for training unless the applicable contractual and technical settings have been verified. A provider-specific schedule must be maintained and linked here before production.

## 6. AI limitations

AI output may be incorrect, incomplete, outdated, biased or fabricated. It is not professional legal, medical, financial, employment, immigration or safety advice. Check material information with reliable sources and qualified professionals. Do not make decisions with significant effects on a person solely on an AI output without appropriate human review and legal safeguards.

## 7. Security and transfers

AI requests may be processed outside your country. The Privacy Policy describes international transfer safeguards. The Operator must have appropriate processor terms, access controls, transfer assessments, retention settings and incident notification commitments with each provider.

## 8. Consent controls

The application must show:
- the AI purpose and feature;
- the type of content sent;
- the provider identity or a clear provider category and a link to current provider details;
- relevant retention/training/transfer information;
- that AI output can be inaccurate;
- a separate affirmative consent action; and
- a simple withdrawal control.

Consent records must include user, policy version, timestamp, action, locale and withdrawal timestamp. No AI call should proceed if required current consent is missing or withdrawn.

## 9. Contact

Privacy contact: [TO COMPLETE]  
AI feature support: [TO COMPLETE]

**Production blockers:** final provider/model register; provider contracts and settings; provider transfer assessment; prompt/logging audit; AI consent UI and backend enforcement test; human review and high-impact-use assessment.
