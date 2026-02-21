# Security Fixes

This patch addresses two critical remote code execution (RCE) vulnerabilities found during a security review of the NLTK codebase. Both allow an attacker to execute arbitrary Python code: one via `exec()` on unsanitized CLI input, the other via `pickle.load()` on attacker-supplied model files.

| File Path | Vulnerability Type | CWE | Severity | What Was Changed |
|---|---|---|---|---|
| `nltk/sem/util.py` | Code Injection via `exec()` | CWE-94 | Critical | Replaced `exec("import %s as model" % options.model)` with `importlib.import_module()`, eliminating arbitrary code execution from CLI arguments. |
| `nltk/parse/transitionparser.py` | Insecure Deserialization via `pickle.load()` | CWE-502 | Critical | Replaced bare `pickle.load()` with a restricted `Unpickler` that only allows numpy/scipy/sklearn/builtins classes, blocking standard RCE gadgets (os, subprocess, sys, etc.). |

---

*Additional lower-severity findings were identified during this review and can be provided in follow-up PRs if desired.*
