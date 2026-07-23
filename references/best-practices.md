# Python Best Practices & Architecture Reference

## Table of Contents
1. Clean Code & Idioms
2. Exception Handling
3. Testing with Pytest

## 1. Clean Code & Idioms
- Avoid mutable default arguments (e.g., avoid `def append_to(element, target=[]):`; use `target=None` instead).
- Follow PEP 8 style guidelines consistently across all modules.

## 2. Exception Handling
- Catch specific exceptions rather than using bare `except:` or broad `except Exception:`.
- Use custom exception classes inheriting from `Exception` for domain-specific errors.

## 3. Testing
- Structure tests using `pytest` with clear fixture setup (`conftest.py`).
- Aim for high test coverage on critical business logic paths using parametrized tests.