# gcrun — Cloud Run TUI & Chrome side panel

A fast terminal UI for Google Cloud Run, plus a Chrome side panel that puts the
service you are looking at next to the console. Drill into services, tail logs
in real time, inspect revisions/traffic/env, view raw YAML, move traffic between
revisions — and drive a guarded canary from the browser. Authentication reuses
your existing `gcloud` login.

GCP Cloud Run을 터미널에서 빠르게 둘러보는 TUI입니다. 기존 `gcon` 계열 도구의 세 가지
불편을 정면으로 고쳤습니다.

- **Esc로는 절대 종료되지 않습니다.** Esc는 항상 한 단계 뒤로만 갑니다. 종료는 최상위에서 `q` 또는 `Ctrl+C`.
- **`?` 도움말이 충실합니다.** 화면별 키 전부를 그룹으로 묶어 정리.
- **전용 로그 뷰어.** 실시간 tail, 심각도 필터, 검색 하이라이트, 줄바꿈/타임스탬프 토글.

## 저장소 구성

- **`zitrocy/gcrun`** — CLI·TUI 코어. **MIT 라이선스 오픈소스**입니다. `v0.4.0`(2026-12-02)부터
  소스 전체가 공개되어 있고, `canary`·`watch`·`advisor`가 모두 포함됩니다. 라이선스 키도,
  유료 티어도 없습니다.
  https://github.com/zitrocy/gcrun
- **`zitrocy/gcrun-releases`** (이 저장소) — **배포 전용** 저장소입니다. 실행 바이너리와
  릴리즈 노트, 그리고 **Chrome 사이드패널(Pro) 애드온용 바이너리**를 배포합니다. 로컬 브릿지
  (`gcrun serve`)는 오픈소스 코어에 포함되지 않으며, 이 저장소의 바이너리에만 들어 있습니다.

- 제품 페이지: https://zitrocy.github.io/gcrun-releases/
- 개인정보처리방침: https://zitrocy.github.io/gcrun-releases/privacy.html
- 약관·환불: https://zitrocy.github.io/gcrun-releases/terms.html

---

## 설치

### 1. CLI·TUI (MIT 오픈소스, 권장)

터미널에서만 쓸 때는 오픈소스 코어(`zitrocy/gcrun`)의 최신 릴리즈를 받으세요.
`gcrun`은 단일 실행 파일이고, Go 툴체인은 필요 없으며 **`gcloud` CLI만 있으면 됩니다.**

```sh
# macOS (Apple Silicon)
curl -L -o gcrun https://github.com/zitrocy/gcrun/releases/latest/download/gcrun-darwin-arm64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/   # PATH에 넣기 (선택)

# macOS (Intel)
curl -L -o gcrun https://github.com/zitrocy/gcrun/releases/latest/download/gcrun-darwin-amd64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/

# Linux (x86_64)
curl -L -o gcrun https://github.com/zitrocy/gcrun/releases/latest/download/gcrun-linux-amd64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/

# Linux (arm64)
curl -L -o gcrun https://github.com/zitrocy/gcrun/releases/latest/download/gcrun-linux-arm64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/
```

소스에서 직접 빌드해도 됩니다.

```sh
git clone https://github.com/zitrocy/gcrun.git && cd gcrun
go build -o gcrun .
```

### 2. Chrome 사이드패널용 바이너리 (로컬 브릿지 포함)

사이드패널은 사용자 컴퓨터의 로컬 브릿지(`gcrun serve`, `127.0.0.1:8787`)와 통신합니다.
브릿지는 MIT 코어에 없으므로, **사이드패널을 쓸 때는 이 저장소의 바이너리**를 받으세요.
이 바이너리는 브릿지와 Pro 기능까지 함께 들어 있어 최신 태그가 `v0.3.2`입니다.

```sh
# macOS (Apple Silicon)
curl -L -o gcrun https://github.com/zitrocy/gcrun-releases/releases/latest/download/gcrun-darwin-arm64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/

# macOS (Intel)
curl -L -o gcrun https://github.com/zitrocy/gcrun-releases/releases/latest/download/gcrun-darwin-amd64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/

# Linux (x86_64)
curl -L -o gcrun https://github.com/zitrocy/gcrun-releases/releases/latest/download/gcrun-linux-amd64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/

# Linux (arm64)
curl -L -o gcrun https://github.com/zitrocy/gcrun-releases/releases/latest/download/gcrun-linux-arm64 && chmod +x gcrun
sudo mv gcrun /usr/local/bin/
```

> 터미널 기능만 필요하다면 위 1번(MIT 코어)을 쓰면 됩니다. 둘 다 `gcloud` 로그인을 그대로 사용합니다.

### 설치 확인 · 체크섬

```sh
gcrun --version
```

모든 바이너리의 SHA-256은 릴리즈마다 `checksums.txt`로 함께 올라갑니다.

```sh
# MIT 코어
curl -LO https://github.com/zitrocy/gcrun/releases/latest/download/checksums.txt

# 브릿지 포함 바이너리
curl -LO https://github.com/zitrocy/gcrun-releases/releases/latest/download/checksums.txt

sha256sum -c checksums.txt        # macOS: shasum -a 256 -c checksums.txt
```

---

## Chrome 사이드패널 (선택 · Pro)

Cloud Run 콘솔 옆에 붙는 사이드패널입니다. 위 2번(브릿지 포함) 바이너리가 필요합니다.

```sh
gcrun serve          # 로컬 브릿지 (127.0.0.1:8787), 선택: --token auto
```

1. [Chrome 웹 스토어](https://chromewebstore.google.com/detail/mobcbebnjeigolmbdalkbbipdibpilpo)에서 **gcrun — Cloud Run Sidepanel** 설치 (8개 언어)
2. Cloud Run 서비스 페이지(`console.cloud.google.com/run/...`)를 열고 툴바 아이콘 클릭
3. 패널이 현재 탭의 URL에서 프로젝트·리전·서비스를 읽어 리비전·트래픽·명령어를 보여줍니다

> 스토어 설치가 막힌 환경(사내 정책 등)에서는 릴리즈에 첨부된 `gcrun-chrome-extension.zip`을 내려받아
> 압축을 풀고 `chrome://extensions` → 개발자 모드 → **압축해제된 확장 프로그램을 로드**로 같은 기능을 쓸 수 있습니다.

**무료**: 패널의 조회 화면, CLI·TUI 전 기능(`canary`·`watch`·`advisor` 포함)
**Pro**: 패널의 원클릭 카나리(10→30→100% + 5xx 가드, 자동 롤백·드라이런), 원클릭 롤백,
실시간 5xx·인스턴스 감시, 멀티 프로젝트 Fleet 뷰, 리포트 내보내기

Pro 라이선스는 Polar에서 판매합니다 — https://buy.polar.sh/polar_cl_t38Ckb64tNBTFleo2AMaJ2U8mfyMM0rmYovcB4ZqHoY

```sh
gcrun activate GCRUN-XXXX-XXXX-XXXX      # 키 활성화 (기기 5대까지)
gcrun license status
```

확장은 **어떤 데이터도 수집·전송하지 않습니다.** 모든 요청은 사용자 컴퓨터의
127.0.0.1 브릿지로만 향하고, GCP 자격증명은 CLI가 쓰는 `gcloud` 로그인 그대로입니다.

---

## 변경 내역

릴리즈마다 GitHub Releases의 **release notes**에 정리되어 있습니다.

- CLI·TUI 코어: https://github.com/zitrocy/gcrun/releases
- 사이드패널·브릿지 포함 배포판: https://github.com/zitrocy/gcrun-releases/releases

## 라이선스

- **CLI·TUI 코어** — **MIT License.** 소스와 바이너리가 `zitrocy/gcrun`에 공개되어 있습니다
  (`v0.4.0`+). 사용·수정·재배포·상업적 이용 모두 MIT 조건대로 허용됩니다.
  https://github.com/zitrocy/gcrun/blob/main/LICENSE
- **Chrome 사이드패널·로컬 브릿지(`gcrun serve`)·Pro 기능** — **Proprietary — Copyright (c) 2026 zitrocy. All Rights Reserved.**
  이 저장소가 배포하는 바이너리에는 이 애드온이 포함되어 있고, 그 소스는 공개되지 않습니다.
  - 실행: 개인 및 내부 업무용으로 무료.
  - Extension Pro: 유효한 라이선스 키(기기 5대)가 필요합니다.
  - 금지: 역공학·디컴파일, 라이선스 검사 우회, 무단 재배포, 상업적 재판매.

라이선스·상업적 이용 문의: https://github.com/zitrocy
