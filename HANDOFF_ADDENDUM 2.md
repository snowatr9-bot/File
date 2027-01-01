# Handoff addendum (supplements docs/HANDOFF.md; the ZIP is unchanged)

Package: `AlRafidain-Essentials_Development-Handoff_2027-01-01.zip`
SHA-256: `5f2b4fa607b786660396f1950cce9a21d054cac135ac96e2643f0eb0b3b6e097`
This is a development handoff, not v1.0.

## 1. Publishing rules
- Do not publish a v1.0.0 release, and never run the workflow with `publish` enabled.
- In your working copy, delete the `release` job from the workflow before its first run.
- As shipped: `release` runs only when `inputs.publish` is true (default false). The build also runs on every
  push and uploads installers named 1.0.0 as workflow artifacts. Do not share them; check repository visibility.
- The workflow already in the repository may differ from the packaged copy. Check it too.

## 2. The three failing tests: UNRESOLVED
26 ran and passed, 3 failed, 45 modules could not be imported. The outcome and tracebacks were the same for
the original upload and the handoff code (temporary paths normalised). Environment: Linux, Python 3.12.3,
no network, no pytest (a small runner called the test functions).

| Test | Observed error | Cause seen | To close |
|---|---|---|---|
| test_feature_status::test_engines_listed_exist_in_registry | ModuleNotFoundError: pydantic | package not installed | pass under pytest with requirements installed |
| test_regression::test_detector_behaviour_matches_baseline | benchmark subprocess: ModuleNotFoundError: pytest (bench/datasets.py imports tests/conftest.py) | package not installed | same, with requirements-dev.txt |
| test_web_security::test_cross_site_setup_and_foreign_host_are_rejected | URLError: [Errno 111] Connection refused | server did not start: pydantic, starlette, uvicorn, python-multipart missing | same; if it still fails, treat as a defect |

A missing package explains each error. It does not show the test will pass once installed.

## 3. Missing dependencies and licences
- Needed to run the existing product and tests: everything in `requirements.txt`, `requirements-ai.txt`,
  `requirements-dev.txt`.
- To add: ClamAV (GPL-2.0-only, corresponding source required), ClamAV databases (terms unread), yara-x,
  YARA rules (per-rule licences, keep authors), 7-Zip (LGPL plus unRAR restriction), capa and rules.
  None of these, nor their licence texts, is in the package. Details: HANDOFF.md section 5.
- Not audited: Rust crate licences. Not chosen: the project's own licence.

## 4. Remaining acceptance checklist
- [ ] Full pytest suite run on original and current code; the 3 failures above resolved or explained
- [ ] File Lab tests pass on Windows, including the two Windows-only ones
- [ ] Engines 11, 12, 15, 29, 31 implemented (48 total), each with positive, clean and malformed cases
- [ ] Limited engines reviewed (HANDOFF.md section 3); false positives checked on clean files
- [ ] ClamAV real, bundled or importable, offline, EICAR detected, single-source label shown
- [ ] YARA-X real, bundled with licensed rules, authors shown
- [ ] Hash-list import
- [ ] AppContainer: network and unrelated file reads blocked, verified from inside a worker
- [ ] Temporary-copy cleanup and scan-history retention addressed
- [ ] Arabic and English screens and PDF/JSON reports complete
- [ ] Image Lab: every engine and report checked in the installed app; upgrade tested on a database copy
- [ ] 10,000-file folder benchmark
- [ ] Installer: icon, version, install, launch, uninstall, on a PC without Python
- [ ] Portable ZIP produced and tested
- [ ] Licence texts, source offers, notices included
- [ ] Arabic and English user guides, technical docs, release notes, feature list, security disclosures
- [ ] Owner approves the Confirmed-malicious rule and the project licence
- [ ] Owner approves publishing

## 5. Working rule
Continue from the existing code. Do not restart or rewrite working components without a demonstrated reason.

## Appendix: output from the handoff code
```
===== test_feature_status test_engines_listed_exist_in_registry
Traceback (most recent call last):
  File "/tmp/one.py", line 7, in <module>
    f=getattr(importlib.import_module(m),n); f(*([pathlib.Path(tempfile.mkdtemp())] if inspect.signature(f).parameters else [])); print("PASSED")
                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "alrafidain-essentials/tests/test_feature_status.py", line 31, in test_engines_listed_exist_in_registry
    assert e in load_all(), e
                ^^^^^^^^^^
  File "alrafidain-essentials/snowfx/engines/__init__.py", line 18, in load_all
    from ..core.engine import REGISTRY
  File "alrafidain-essentials/snowfx/core/engine.py", line 23, in <module>
    from .models import (Artifact, EngineResult, ExecStatus, Finding, Region,
  File "alrafidain-essentials/snowfx/core/models.py", line 13, in <module>
    from pydantic import BaseModel, Field
ModuleNotFoundError: No module named 'pydantic'

===== test_regression test_detector_behaviour_matches_baseline
Traceback (most recent call last):
  File "/tmp/one.py", line 7, in <module>
    f=getattr(importlib.import_module(m),n); f(*([pathlib.Path(tempfile.mkdtemp())] if inspect.signature(f).parameters else [])); print("PASSED")
                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "alrafidain-essentials/tests/test_regression.py", line 16, in test_detector_behaviour_matches_baseline
    assert p.returncode == 0, p.stderr[-800:]
           ^^^^^^^^^^^^^^^^^
AssertionError: Traceback (most recent call last):
  File "alrafidain-essentials/bench/run_benchmark.py", line 15, in <module>
    import datasets  # noqa: E402
    ^^^^^^^^^^^^^^^
  File "alrafidain-essentials/bench/datasets.py", line 20, in <module>
    from tests.conftest import synth_scene  # noqa: E402
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "alrafidain-essentials/tests/conftest.py", line 5, in <module>
    import pytest
ModuleNotFoundError: No module named 'pytest'


===== test_web_security test_cross_site_setup_and_foreign_host_are_rejected
th(tempfile.mkdtemp())] if inspect.signature(f).parameters else [])); print("PASSED")
                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "alrafidain-essentials/tests/test_web_security.py", line 32, in test_cross_site_setup_and_foreign_host_are_rejected
    assert _status(base + "/api/setup", body, {"Content-Type": "text/plain"}) == 415
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "alrafidain-essentials/tests/test_web_security.py", line 12, in _status
    return urllib.request.urlopen(urllib.request.Request(url, data=data, headers=headers or {}), timeout=10).status
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 215, in urlopen
    return opener.open(url, data, timeout)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 515, in open
    response = self._open(req, data)
               ^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 532, in _open
    result = self._call_chain(self.handle_open, protocol, protocol +
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 492, in _call_chain
    result = func(*args)
             ^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 1386, in http_open
    return self.do_open(http.client.HTTPConnection, req)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/urllib/request.py", line 1360, in do_open
    raise URLError(err)
urllib.error.URLError: <urlopen error [Errno 111] Connection refused>

--- serve
Al-Rafidain Essentials cannot start:
[FAIL] Missing package: pydantic
       pydantic>=2.6,<3 is required but not installed.
       -> Run INSTALL (or: python -m pip install -r requirements.txt).
[FAIL] Missing package: starlette
       starlette==1.7.0 is required but not installed.
       -> Run INSTALL (or: python -m pip install -r requirements.txt).
[FAIL] Missing package: uvicorn
       uvicorn==0.54.0 is required but not installed.
       -> Run INSTALL (or: python -m pip install -r requirements.txt).
[FAIL] Missing package: python-multipart
       python-multipart==0.0.32 is required but not installed.
       -> Run INSTALL (or: python -m pip install -r requirements.txt).
Overall: FAIL
exit 1
```
