# PySerialForESP32

ESP32와 시리얼 통신을 위한 Python 도구입니다.

## 개요

ESP32 마이크로컨트롤러와 시리얼 통신을 수행하는 Python 스크립트입니다.

## 주요 기능

- ESP32와 시리얼 통신
- 데이터 읽기/쓰기
- 자동 포트 감지 및 연결

## 사용 방법

```bash
python PySerial.py
```

ESP32가 연결되어 있어야 합니다.

## 요구사항

- Python 3.12
- pyserial
- ESP32 하드웨어
- USB 시리얼 드라이버

## 설치

### uv 설치

#### Windows
```powershell
# PowerShell에서 실행
irm https://astral.sh/uv/install.ps1 | iex
```

#### macOS / Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

설치 후 터미널을 재시작하거나 다음 명령어로 PATH에 추가:
```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

### 가상환경 설정

```bash
# Python 3.12 가상환경 생성
uv venv --python 3.12

# 가상환경 활성화
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 패키지 설치

```bash
# uv를 사용한 패키지 설치
uv pip install -r requirements.txt
```

## 하드웨어 설정

### macOS
- 포트는 `/dev/cu.usbserial-*` 형식입니다.
- 코드에서 포트 경로를 수정해야 할 수 있습니다.

### Windows
- 포트는 `COM*` 형식입니다.
- 코드에서 포트 경로를 수정해야 합니다.

### Linux
- 포트는 `/dev/ttyUSB*` 또는 `/dev/ttyACM*` 형식입니다.

## 설정

코드에서 다음 설정을 수정하세요:

- `port`: 시리얼 포트 경로
- `baudrate`: 통신 속도 (기본값: 115200)
- `timeout`: 타임아웃 시간

## 파일 구조

- `PySerial.py`: 메인 통신 스크립트

## 참고

- 시리얼 포트는 시스템에 따라 다를 수 있습니다.
- ESP32의 보드레이트와 Python 스크립트의 보드레이트가 일치해야 합니다.

---

해당 프로젝트는 Examples-Python의 Private Repository에서 공개 가능한 수준의 소스를 Public Repository로 변환한 것입니다.

