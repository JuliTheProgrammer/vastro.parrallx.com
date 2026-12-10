# Concept for the "Redact AI" Feature

## Summary
Add an upload checkbox, shown only when "analyse with AI" is enabled, that redacts critical or sensitive information from the AI output. Its value is passed into the analysis job. The stored uploaded file stays unchanged, and the AI provider still receives the original unredacted document.

## Requirements
- R1: A checkbox labeled "Redact Sensitive Information" is displayed during document upload when "analyse with AI" is enabled.
- R2: The checkbox is off by default and can only be enabled when "analyse with AI" is selected. Turning "analyse with AI" off clears it and keeps it off.
- R3: The state of the checkbox is passed to the AI analysis job on submission.
- R4: Sensitive data includes names, addresses, contact details, dates of birth, ID and passport numbers, bank and card details, passwords and API keys, and health data.
- R5: With redaction on, sensitive values in the AI output are replaced with markers such as [REDACTED: IBAN]. The AI is instructed to redact, and a pattern check runs on its output for structured values (IBANs, card numbers, email addresses). A value the pattern check finds that the AI missed is replaced with a marker before the result is saved; this does not fail the job. The UI states that complete redaction cannot be guaranteed.
- R6: If redaction fails, the job fails visibly and no unredacted result is saved.
- R7: The server enforces that redaction can only be enabled for documents flagged for AI analysis.
- R8: Tests cover the server-side rule, the value passed to the job, the redacted output (including a value caught only by the pattern check) and the failure case.

## Plan
1. Add the conditional checkbox in `resources/js/pages/backups/upload.tsx`.
2. Pass its state through the backend to the analysis job, with server-side validation.
3. Implement redaction of the AI output, including the pattern check. The original file stays unchanged.
4. Make the job fail visibly if redaction cannot be completed.
5. Write the tests.

## Sources to Check
- `resources/js/pages/backups/upload.tsx` and the existing AI analysis code.

## Risks and Open Questions
- Failure logs must not contain sensitive data.
- Redaction may affect the performance or accuracy of the analysis.