# Gilbert Obfuscator

<div align="center">

<img src="docs/banner.svg" alt="Gilbert Obfuscator" width="100%" />

**알아볼 수 없을 만큼 뒤섞고, 로컬에서 클릭 한 번으로 복원.**
Gilbert 공간 채움 곡선 픽셀 순열 · 단일 HTML · 1–100회 누적 · 자동 디코드 · 스크린샷 디코드 · 네트워크 요청 0

[![Release](https://img.shields.io/github/v/release/Songyuanhong-nnn/Gilbert-Obfuscator?color=0E7C74&label=release)](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-FFC53D)](LICENSE)
[![Single file](https://img.shields.io/badge/single--file-HTML-2BC0AE)](index.html)
[![Offline](https://img.shields.io/badge/offline-0%20requests-0E7C74)](docs/ALGORITHM.md)

**언어 / Languages:**
[简体中文](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) ·
[Deutsch](docs/i18n/de.md) · [Français](docs/i18n/fr.md) · [Español](docs/i18n/es.md) ·
[Português](docs/i18n/pt.md) · [Русский](docs/i18n/ru.md) · [العربية](docs/i18n/ar.md)

[바로 사용](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html) · [프로젝트 사이트](https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/) · [사용 설명](docs/USAGE.en.md) · [알고리즘](docs/ALGORITHM.md) · [변경 기록](CHANGELOG.md)

</div>

---

## 무엇인가요

Gilbert Obfuscator는 **단일 파일·완전 로컬** 이미지 난독화 / 복원 도구입니다.

- **Gilbert 공간 채움 곡선**으로 2D 픽셀을 1D 순서로 펼친 뒤 고정 스텝만큼 시프트합니다. 보기에는 무작위로 흐트러지지만 **픽셀 단위로 완전히 가역적**이며, 비밀번호도 네트워크도 필요 없습니다
- 난독화와 복원은 엄밀한 역연산이며 **1–100회**까지 누적할 수 있습니다: k회 난독화 → k회 복원 → 원본과 바이트 단위로 일치
- [xiaofanqiehunxiao.com](https://xiaofanqiehunxiao.com/)과 같은 알고리즘: 동일 크기이고 재압축되지 않은 이미지라면 **바이트 단위로 일치하며 상호 복원 가능**
- **자동 디코드**: 201개 후보(원본 1 + 난독화 1–100 + 복원 1–100)를 선명도로 정렬해 가장 선명한 결과를 제시
- **스크린샷 디코드**: 스크린샷 속 난독화 블록을 자동으로 찾고(검은 여백·글자·버튼 무시), 원본 픽셀 그대로 잘라내어(크기 조정 없음) 복원
- **의존성 0, 네트워크 요청 0**: 도구 전체가 HTML 파일 하나, 더블클릭으로 실행

## 기능 한눈에

| 모듈 | 기능 |
|---|---|
| 자동 모드 | 난독화 체인 1 → 100, 복원 체인 1 → 100, 썸네일 200장 한 화면. 100번째 역연산에서 100% 복원 |
| 자동 디코드 | 후보 201개(원본 1 + 난독화 1–100 + 복원 1–100)를 MAD로 정렬 |
| 스크린샷 디코드 | 난독화 블록 검출 → 원본 픽셀 그대로 자르기(크기 조정 없음) → 1–100회 복원 최적 → ±1 / ±2 px 경계 미세 조정 |
| 단일 모드 | 수동으로 N회 난독화 / N회 복원 (N = 1–100) |
| 입력 | 드래그앤드롭, 파일 선택, Ctrl+V 붙여넣기; PNG / JPG / WebP |
| 출력 | 무손실 PNG: 단일 프레임, 최적 결과, 잘라낸 블록, 4열 개요 시트 |
| 개인정보 | 단일 파일, 의존성 0, CSP로 모든 네트워크 차단; 이미지는 기기를 떠나지 않음 |

## 빠른 시작

1. <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/app.html> 을 열거나, 저장소를 클론한 뒤 `index.html`을 더블클릭(서버·빌드·인터넷 불필요).
2. 이미지를 드롭(또는 스크린샷을 Ctrl+V).
3. 동작 선택: **자동 모드** / **자동 디코드** / **스크린샷 디코드** / **단일 모드**.

> 기본값은 “원본(크기 조정 없음)”이며, 512 / 768 / 1024를 직접 골랐을 때만 축소합니다.

## 알고리즘 (xiaofanqiehunxiao.com과 동일)

```
u    = Gilbert 공간 채움 곡선 방문 순서 (일반화 Hilbert 곡선, 길이 N = W × H)
L    = round((√5 − 1) / 2 × N)          # 황금비 스텝 ≈ 0.618 × N
난독화:   dst[u[(s + L) mod N]] ← src[u[s]]        , s = 0 … N−1
복원:     dst[u[s]] ← src[u[(s + L) mod N]]        # 반대 방향 시프트
```

- 비밀번호도 매개변수도 없음; 1회 난독화 = 곡선 수열을 L만큼 시프트
- 픽셀 단위 엄밀한 역연산: k회 난독화 → k회 복원 → 원본과 바이트 일치 (k = 1…100 검증)
- 주의: Gilbert 난독화 블록은 “어긋난 그림”이지 노이즈가 아니며, 이웃 상관이 남아 있으므로 선명도는 MAD, 검출은 복원 검증으로 판단합니다

자세한 유도와 실측값은 [docs/ALGORITHM.md](docs/ALGORITHM.md) 참조.

## 선명도 지표 (MAD)

- MAD = 가로·세로 인접 픽셀의 RGB 평균 절대차 (0–255)
- 선명도 점수 = 100 × (1 − MAD / 255)
- 25만 픽셀 초과 블록은 스텝 2로 샘플링(양쪽 동일 스텝)
- 자동 디코드는 201개 후보를 점수 내림차순으로 정렬하며, 차이 ≤ 0.01은 “공동 최적”으로 표시

## 스크린샷 디코드 순서

1. 배경색 = 네 변 샘플의 채널별 중앙값
2. 전경 마스크 = |Δr| + |Δg| + |Δb| > 36
3. 행 투영을 0.35 × 피크에서 분할 → 각 행 구간에서 열 투영 → 후보 사각형(면적 상위 6 + 전체 이미지 대체)
4. 각 후보를 **원본 픽셀 그대로 잘라내고(크기 조정 없음)** 1–100회 복원하여 MAD 최소 선택
5. 성공 조건: k ≥ 1 및 MAD ≤ 70 및 잘라내기 전 80% 이하
6. 미달 시 상위 후보의 네 변을 ±1 / ±2 px 미세 조정 후 재시도

## 호환성과 한계

| 경우 | 결과 |
|---|---|
| 원본 크기 난독화 이미지 (무손실 PNG, 재압축 없음) | ✅ 100% 복원 |
| xiaofanqiehunxiao.com 동일 크기 출력 | ✅ 같은 알고리즘으로 상호 복원 (해당 사이트는 JPEG 0.95이므로 약간의 색 흐트러짐 가능) |
| 위챗/플랫폼 압축 또는 크기 조정(축소 표시 화면을 캡처한 경우 포함) | ❌ 픽셀 대응이 깨져 복원 불가 |
| 검은 여백·글자·버튼이 있는 스크린샷, 블록이 1:1 픽셀 | ✅ 자동 자르기 + 복원 |
| 글자가 이미지에 밀착, 복잡한 배경 | ⚠️ 위치 검출 실패 가능(화면에 이유 표시) |
| 초대형 이미지(기본 크기 조정 없음) | ⚠️ 동작하지만 느림; 1024 등 상한을 수동 선택 가능 |

## 성능 (실측)

| 항목 | 데이터 |
|---|---|
| 곡선 순서 생성 | 768×768 ≈ 7 ms; 2048×1536 ≈ 38 ms |
| 100회 난독화 → 100회 복원 | 바이트 단위 100% 일치 |
| 스크린샷 디코드 (합성 600×500) | m=1 → 18 ms; m=37 → 53 ms; m=100 → 130 ms |
| 스크린샷 디코드 (960×1280 블록, m=37) | 196 ms에 k=37 식별·복원 |
| 크기 조정 음성 사례(0.9375×) | 약 7.8초에 실패로 판정 |

## 개인정보와 오프라인

- **단일 파일·의존성 0**: CDN, 외부 글꼴, 분석 스크립트 없음
- CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'` — 브라우저가 모든 요청을 차단
- 감사: 외부 http(s) 참조 0건, fetch / XHR / WebSocket / sendBeacon 없음

## 프로젝트 구조

```
Gilbert-Obfuscator/
├── index.html                 ← 도구 본체 (단일 파일)
├── docs/
│   ├── index.html             ← 프로젝트 사이트 (다국어)
│   ├── app.html               ← 온라인 도구
│   ├── banner.svg             ← 배너
│   ├── USAGE.md / USAGE.en.md ← 사용 설명
│   ├── ALGORITHM.md           ← 알고리즘 해설
│   ├── RELEASE_NOTES_v1.0.0.md
│   └── i18n/                  ← de · fr · es · pt · ru · ar README
├── README.md / .en / .ja / .ko
├── CHANGELOG.md
└── LICENSE
```

## 개발 / 배포

빌드 단계 없음. `index.html`을 수정한 뒤 `docs/app.html`에 복사하면 끝. GitHub Pages는 `main`의 `/docs`를 제공합니다.

## 변경 기록

[CHANGELOG.md](CHANGELOG.md) 및 [Releases](https://github.com/Songyuanhong-nnn/Gilbert-Obfuscator/releases) 참조.

## 작성자

**Made by Banana (宋沅鸿)**

- GitHub: <https://github.com/Songyuanhong-nnn>
- 프로젝트 사이트: <https://songyuanhong-nnn.github.io/Gilbert-Obfuscator/>
- 이슈/제안: Issue를 열어 주세요

## 라이선스

MIT License, [LICENSE](LICENSE) 참조.
