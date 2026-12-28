<p align="center">
  <img src="assets/repo-logo.svg" alt="mytest logo" width="100%">
</p>

# mytest

개인 테스트·보관용 저장소이다. 소스 코드나 빌드 시스템은 없고, `data/` 폴더에 작업 중 생긴 파일(프로젝트 스냅숏 압축본, 프롬프트 메모, 이미지)을 보관한다.

## 디렉터리 구성

```
.
├── assets/repo-logo.svg                              # README 배너
└── data/
    ├── pension-20261204.zip                          # pension 프로젝트(pension-main/) 스냅숏
    ├── pension-20261204-1300.zip                     # pension 프로젝트(pension-main/) 스냅숏 (13:00 버전)
    ├── prompt-sbpa-20260516.txt                      # 논문 리뷰용 프롬프트 메모
    ├── prompt-휴면테크2026-초록심사-20261004.txt      # 초록 심사용 프롬프트 메모
    ├── prompt-휴면테크2026-서면심사-20261207.txt      # 서면 심사용 프롬프트 메모
    └── reviewer-202612-vacation-20261211.png         # 이미지 파일
```

## 사용 방법

- 압축 파일은 `unzip` 으로 내용을 확인하거나 풀 수 있다.

  ```bash
  unzip -l data/pension-20261204.zip
  unzip data/pension-20261204.zip -d /tmp/pension-20261204
  ```

- 프롬프트 메모(`data/prompt-*.txt`)는 UTF-8 텍스트 파일이다.

## 빌드 / 테스트

이 저장소 자체에는 빌드하거나 테스트할 코드가 없다. 압축본 안의 프로젝트는 각 압축본에 들어 있는 `pension-main/README.md` 를 참고한다.

## 상태

테스트·임시 보관용 저장소이다.
