## Running the tests

```bash
pip install -r requirements.txt
pytest tests/ -v                              # all tests
pytest tests/ --ignore=tests/test_cli.py -v  # skip subprocess tests
pytest tests/ --cov=src --cov-report=term-missing
```

---

---

*[[Home]]* | *[[< Quick start|Quick-start]]* | *[[All options >|All-options]]*
