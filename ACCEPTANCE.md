# Acceptance Criteria Checklist

- [x] Directory is `~/.openclaw/skills/property-tax-assessment-review-kit`.
- [x] Contains exactly `SKILL.md`, `skill.json`, and `ACCEPTANCE.md`.
- [x] `SKILL.md` has YAML frontmatter with name, description, version, trigger keywords, tags, license, language, and `hasExecutableCode: false`.
- [x] `skill.json` is valid JSON and includes version `1.0.0`, license `MIT-0`, language `en`, and `hasExecutableCode: false`.
- [x] Skill is prompt-only: no scripts, APIs, network calls, credentials, package files, or executable instructions.
- [x] Trigger is clear: property tax assessment or reassessment notice that may be too high with a limited review window.
- [x] Deliverable is concrete: notice summary, deadline tracker, evidence checklist, assessor questions, contact log, folder structure, and appeal narrative outline.
- [x] Workflow has 5-10 ordered steps and supports evidence organization before a deadline.
- [x] Safety boundary is prominent: no legal, tax, appraisal, real estate, or jurisdiction-specific advice; no official value estimate or savings guarantee.
- [x] Privacy boundary avoids portal credentials, payment data, Social Security numbers, national IDs, bank information, and unnecessary identity documents.
- [x] Differentiated from billing, credit, warranty, utility, rental, and insurance dispute skills by focusing on property assessment evidence and assessor review packet prep.
- [x] English-only content; no CJK text.

## Install-First Success Path

- **Input:** User says "I just received my county property tax assessment notice. The assessed value jumped from $320,000 to $405,000 with no change to the house. The appeal deadline is June 30. I have three recent comparable sales. Help me organize an appeal packet."
- **Steps:** Skill states legal/tax boundary and deadline caution → summarizes the notice in user-provided terms → identifies what changed and what must be verified → builds an evidence checklist (comparables, record errors, condition, exemptions, supporting docs) → creates a folder structure and document naming plan → drafts neutral questions for the assessor's office → creates a factual appeal narrative outline → builds a deadline and follow-up tracker → presents decision points (informal review, formal appeal, professional appraisal, tax advisor, or no action).
- **Output:** A complete property tax assessment review kit with notice summary, verification checklist, evidence checklist, folder structure, assessor questions, contact log, appeal narrative outline, deadline tracker, and decision-point summary — all evidence-focused without legal or tax advice.

## Clean Scan Evidence

- **Executable code:** None (prompt-only, noExec)
- **API calls:** None required
- **Network access:** No (document-only)
- **Credentials:** None stored or requested
- **Secrets or .env:** None
- **Logs or temp files:** None
- **Package files or scripts:** None
- **Safety scan:** Clean — uses only user-provided notice details; prominently states no legal/tax/appraisal advice; avoids portal credentials, SSN, national IDs, bank info; marks assumptions clearly.
