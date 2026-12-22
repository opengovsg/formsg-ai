# Correctness brief

Does the change do what was asked, without bugs? Review the code in the diff, and read callers and callees to confirm what you find.

- **Against the spec**: requirements that are missing, partial or wrong, and behaviour nobody asked for. Quote the spec line. With no spec, infer the intent from the code and its tests.
- **Bugs**: edge cases, failure paths, permissions, races, and existing callers or stored data that the change breaks. Trace the input that triggers the bug and state the wrong result.
- **Security**: missing authentication or permission checks, access to another user's data, untrusted input reaching a query, command, URL or HTML, secrets or personal data in logs, errors or responses, and weakened encryption or signature checks. Trace the path an attacker would use.
- **Tests**: changed behaviour that no test would catch if it broke, and tests that pass without checking the behaviour.
