# Terse Audit

Audit records are concise and machine-readable.

Minimum fields:

```text
<file>
<upstream-commit>
<symbol-or-range>
<status>
<evidence-and-links>
```

Example:

```text
toonz/sources/toonzlib/tproject.cpp
2b5588eebc231d09382c7a70305294f6b74a3794
L138-L144
OBSERVE
O000041 S000073 D#12
```

The audit records what, where, status, evidence, and linkage. Explanation belongs in supporting documentation or Discussions.

Initial statuses:

- `UNREVIEWED`
- `REVIEWED`
- `OBSERVE`
- `OPPORTUNITY`
- `QUESTION`
- `INVESTIGATE`
- `UPSTREAM-CHANGED`

Statuses are dispositions, not judgments of code quality.
