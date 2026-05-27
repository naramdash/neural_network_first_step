# 신경망 첫걸음 — 실제 Python 코드만 정리한 패키지

이번 패키지는 PDF 본문에서 실제 Python/IPython 코드로 제시된 부분만 노트북으로 옮긴 버전입니다. 개념 설명 장을 임의로 코드화하지 않았습니다.

## 실행 준비

이 프로젝트는 [uv](https://docs.astral.sh/uv/)로 의존성을 관리합니다.

> 기존 `pip install -r requirements.txt` 방식 대신 `pyproject.toml` + `uv.lock`을 사용합니다.


```bash
# uv 설치(최초 1회)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 의존성 동기화 (.venv 자동 생성)
uv sync

# Jupyter Lab 실행
uv run jupyter lab
# 또는 노트북
uv run jupyter notebook
```

## 포함 파일

```text
notebooks/
  ch19.ipynb   # 파이썬 기초, 반복문, 함수, 배열, 시각화, 객체 예제
  ch20.ipynb   # neuralNetwork 클래스와 간단한 query 테스트
  ch21.ipynb   # MNIST CSV 로딩, 시각화, 학습, 테스트
  ch22.ipynb   # 직접 만든 손글씨 이미지 로딩/변환 코드 예시
  ch24.ipynb   # 회전 증강 코드 예시
mnist_dataset/
  .gitkeep     # MNIST CSV 파일을 넣을 위치
```

## 제외 기준

- Ch01~Ch18: 본문에 Python 코드 블록이 없는 개념/설치 설명 장이므로 노트북을 만들지 않았습니다.
- Ch23: PDF 본문에는 `scipy.special.logit()` 함수명과 깃허브 파일명 언급은 있지만, 실행 코드 블록이 제시되어 있지 않아 별도 노트북을 만들지 않았습니다.
- 부록: Python 코드 중심 요청이므로 설치 명령/설명은 처리하지 않았습니다.

