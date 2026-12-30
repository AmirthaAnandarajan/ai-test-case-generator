# AI Test Case Generator

Automatically generates pytest unit tests from Python source code using AST analysis and a Random Forest risk classifier.

**Task ID:** AI-SD-004 | **Company:** Data Alcott Systems | **Internship:** AI and Data Science

## Features

- Parses Python code with the `ast` module
- Extracts parameters, branches, comparisons and raised exceptions
- Classifies each function as `standard`, `medium` or `critical` risk
- Generates happy-path, boundary and exception tests
- Writes JSON and Markdown reports

## Project Files

| File | Purpose |
| --- | --- |
| `test-case-generator.ipynb` | Notebook that creates the project files |
| `target_finance.py` | Sample functions to test |
| `ast_analyzer.py` | Source code analysis |
| `ml_classifier.py` | Risk classification model |
| `test_generator.py` | Test templates and generation |
| `assembler_report.py` | Runs the pipeline and writes reports |
| `generated_tests/` | Generated and parametrized tests |

## Requirements

- Python 3.10 or later
- scikit-learn, numpy, joblib, pytest, coverage

```bash
pip install scikit-learn numpy joblib pytest coverage
```

## How to Run

The scripts use `/kaggle/working` paths, so run them in a Kaggle Notebook.

1. Upload `test-case-generator.ipynb` to Kaggle and run all cells.
2. In a new cell, run:

```python
%cd /kaggle/working
!python assembler_report.py
!PYTHONPATH=. coverage run --branch --include=target_finance.py -m pytest generated_tests -v
!coverage report -m
```

## Output

- `generated_tests/test_target_finance.py`
- `reports/generation_report.json`
- `reports/generation_report.md`
- `artifacts/risk_model.joblib`

## Results

| Measure | Result |
| --- | --- |
| Functions analyzed | 3 |
| Generated tests | 10 |
| Parametrized test cases (hand-written) | 3 |
| Tests passed | 13 of 13 |
| Line and branch coverage | 97% |

## Limitations

- Most generated tests do not check exact return values.
- Only top-level functions are analyzed.
- The model is trained on synthetic data, so its F1 score of 1.0 does not reflect real-world accuracy.

## Future Work

- Mock object generation
- Automatic parametrized tests
- Flask web interface
- CI/CD integration

## Author

Amirtha, Computer Science and Engineering
