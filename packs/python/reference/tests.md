---
surface: testing
tier: edit
languages: python
---

- [parametrize-input-cases] When several tests differ only by inputs and expected values, combine them with `pytest.mark.parametrize` and give each case an id.
  prefer: @pytest.mark.parametrize("amount, expected", cases, ids=case_names)
  avoid: test_discount_10, test_discount_20, test_discount_30
- [monkeypatch-process-state] Change environment variables and module attributes in tests through `monkeypatch` so pytest restores them.
  prefer: monkeypatch.setenv("REGION", "eu")
  avoid: os.environ["REGION"] = "eu"
- [use-tmp-path] Write test files under pytest's `tmp_path` fixture.
  prefer: report_path = tmp_path / "report.csv"
  avoid: report_path = Path("/tmp/report.csv")
- [override-exact-dependency] In FastAPI tests, override the exact callable passed to `Depends` and clear `app.dependency_overrides` in teardown.
- [register-pytest-markers] Register each custom pytest marker in the project's pytest configuration and run with `--strict-markers`.
