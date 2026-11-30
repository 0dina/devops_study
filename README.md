# DevOps Study

GitHub Actions의 Python CI 구성을 학습하기 위한 저장소입니다.

## 현재 구성

[.github/workflows/ci.yaml](.github/workflows/ci.yaml)은 `main`으로의 push와 pull request에서 실행됩니다.

1. 저장소 checkout
2. Python 3.10 설정
3. flake8·pytest 및 선택적인 requirements 설치
4. 문법·정적 검사
5. pytest 실행

현재 애플리케이션 코드와 테스트 파일은 포함되어 있지 않습니다. 따라서 `pytest` 단계는 수집할 테스트가 없어 실패할 수 있습니다. 실제 Python 코드와 해당 동작을 검증하는 테스트를 추가한 뒤 CI 학습용으로 사용하세요.

실행 내역은 저장소의 **Actions** 탭에서 확인할 수 있습니다.
