---
surface: testing
tier: edit
languages: python
paths: test_*.py, **/test_*.py, *_test.py, **/*_test.py, conftest.py, **/conftest.py
---

- [parametrize-input-cases] Combine tests that differ only by inputs and expected values with `pytest.mark.parametrize`, giving each case an id.
  prefer: @pytest.mark.parametrize("amount, expected", cases, ids=case_names)
  avoid: test_discount_10, test_discount_20, test_discount_30
- [monkeypatch-process-state] Change environment variables and module attributes in tests through `monkeypatch` so pytest restores them.
  prefer: monkeypatch.setenv("REGION", "eu")
  avoid: os.environ["REGION"] = "eu"
- [use-tmp-path] Write test files under pytest's `tmp_path` fixture.
  prefer: report_path = tmp_path / "report.csv"
  avoid: report_path = Path("/tmp/report.csv")
- [override-exact-dependency] Override the same callable that the route passes to `Depends`, and clear `app.dependency_overrides` in teardown.
- [register-pytest-markers] Register each custom pytest marker in the project's pytest configuration and run with `--strict-markers`.
