A test suite is available for `fv2d`, and is organized in the following way :

1. [Non-regression Tests](#1-non-regression-tests)
2. [Validation Tests](#2-validation-tests)
3. [Unit Tests](#3-unit-tests)

## 1. Non-regression Tests

The aim of these tests is not to assess the quality of the result, but rather to ensure that new features in the code do not break existing functionality of `fv2d by checking a full run of the code.
Solutions are compared to reference data generated with a known working version of the code, which has been validated at higher resolutions and compared to other codes.

## 2. Validation Tests

The aim of these tests is to assess the quality of results provided by `fv2d`. Solutions are compared to reference data generated with known working codes and setups.

## 3. Unit Tests

These tests are typical unit tests aiming at assessing the good implementation of algorithms. They are implemented using [gtest](https://github.com/google/googletest).

## 4. Running Tests
### 4.1 Validation and Regression

These tests are implemented using `pytest`. To run them, put yourself in the `tests` directory of `fv2d` and simply 

```bash
uv run pytest -v
```
to run all tests. It will run a series of standard physical test cases for different Riemann solvers. Some of these tests might be slow, and are therefore marked as so, using `pytest` marking system. To avoid running slow tests, type 

```bash
uv run pytest -v -m "not slow"
```

Leveraging `pytest` power, it also easy to test for a specific solver or problem

```bash
uv run pytest -v -k "sod and hll"
```
will run all tests containing the `sod` and `hll` substrings in the test function's name.
