# fix-api-bug prompt

## Objective
Investigate and fix a backend API defect with a reproducible and test-covered patch.

## Prompt Template
Investigate the following StoreMate API issue and provide a minimal-risk fix.

Issue details:
- Endpoint: {{endpoint}}
- Expected behavior: {{expected_behavior}}
- Actual behavior: {{actual_behavior}}
- Sample request/response: {{sample_payloads}}

Constraints:
1. Reproduce the bug before editing.
2. Identify root cause with file-level evidence.
3. Fix only necessary code paths.
4. Add at least one regression test.
5. Document any behavior change explicitly.

Output format:
1. Root cause summary
2. Files changed
3. Test results
4. Residual risks or follow-ups
