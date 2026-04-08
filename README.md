# 계산기 예제 프로젝트

## 프로젝트 개요
이 프로젝트는 파이썬으로 만든 간단한 계산기 예제입니다.
`src/calculator.py`에 사칙연산 함수가 들어 있고, `src/main.py`에서 이를 실행합니다.
또한 `tests/test_calculator.py`에서 각 기능이 정상 동작하는지 테스트합니다.

## 폴더 구조
```text
codex-readme-demo/
|-- AGENTS.md
|-- README.md
|-- requirements.txt
|-- src/
|   |-- __init__.py
|   |-- calculator.py
|   `-- main.py
`-- tests/
    |-- __init__.py
    `-- test_calculator.py
```

## 설치 방법
필요한 패키지를 설치합니다.

```bash
pip install -r requirements.txt
```

## 실행 방법
메인 프로그램을 실행합니다.

```bash
python -m src.main
```

## 테스트 방법
테스트 코드를 실행합니다.

```bash
pytest
```

## 주요 함수 설명
- `add(a, b)`: 두 수를 더합니다.
- `subtract(a, b)`: 두 수를 뺍니다.
- `multiply(a, b)`: 두 수를 곱합니다.
- `divide(a, b)`: 두 수를 나눕니다. 나누는 수가 0이면 `ValueError`를 발생시킵니다.
