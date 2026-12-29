# Data Retention and Secure Deletion Schedule

**Owner:** Information Officer with Engineering and Finance  
**Status:** Draft template — retention periods must be approved and implemented  
**Classification:** Internal

Do not use indefinite retention as the default. Set a specific period or event trigger for each category, justify it by purpose and legal requirement, and implement automated deletion or review.

| Record category | Purpose | Proposed trigger / period | Required review |
|---|---|---|---|
| Account profile | Account operation | Active account; delete/anonymise after verified closure subject to lawful holds | Set closure grace period |
| Authentication sessions | Security | Expire/revoke according to security policy; remove expired records on schedule | Define maximum session and log periods |
| Login/security logs | Security and fraud | [SET PERIOD] | Security + privacy review |
| Posts/comments/reactions | Community service | While published; delete on user request subject to safety/legal holds | Define tombstone and backup lifecycle |
| Direct messages | User communication and safety | [SET PERIOD / user deletion rules] | Assess both participants' rights and legal holds |
| Reports/moderation evidence | Safety and dispute handling | [SET PERIOD] after closure; longer only where justified | Define high-risk retention |
| Marketplace listings/enquiries | Marketplace service | While active; then [SET PERIOD] | Country-specific consumer/tax obligations |
| Orders/payment records | Financial/legal obligations | Only if payment feature enabled; country-specific statutory period | Payment provider and counsel |
| Business verification | Fraud prevention | While verification active plus [SET PERIOD] | Minimise identity evidence |
| AI usage metadata | Quota, billing, security | [SET PERIOD] | Provider contract and finance review |
| AI prompts/responses | AI service | [VERIFY EACH LOGGING PATH AND PROVIDER] | Do not claim deletion until verified |
| Support/privacy requests | Resolve and evidence requests | [SET PERIOD] after closure | Legal hold review |
| Backups | Disaster recovery | [SET BACKUP RETENTION] then rotation/deletion | Test restore and expiry |
| Legal holds | Litigation/regulatory | Until authorised release | Counsel approval |

## Deletion standard

Deletion must cover active databases, object storage, search indexes, caches, analytics exports, processors and downstream copies where technically and legally required. Backups may age out on a documented cycle if immediate selective deletion is impracticable and the data remains protected and unavailable for ordinary use. Maintain a deletion audit record that does not unnecessarily reproduce deleted content.

## Approval

Information Officer: [TO COMPLETE]  
Engineering owner: [TO COMPLETE]  
Finance/legal owner: [TO COMPLETE]  
Effective date: [TO COMPLETE]
