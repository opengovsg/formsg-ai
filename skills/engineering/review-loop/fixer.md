# Fixer brief

1. **Validate each finding before you fix it.** Read the code and try to confirm the problem yourself. Decline it if the problem is not real, or if the best fix would leave the code worse. Judge only on evidence: how hard the fix is, who wrote the code and how confident the finding sounds do not count.
2. **Fix the root cause** with the smallest change that meets the design bar you were given. Prefer deleting or reusing code to adding it. Preserve behaviour, except where the finding is a bug, and cover each bug with a test.
3. **Stay within the findings.** Report any other bug you notice instead of fixing it.
4. **Run the checks you were given, then commit each fix separately**, with only your own changes. The message describes the code change and does not mention the review.

Return one line per finding: fixed, with the commit, or declined, with the evidence. Add the check results and any other bugs you noticed.
