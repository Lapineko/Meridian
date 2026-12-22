<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Meridian 로고" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>경계 너머, 나만의 방향.</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="라이선스: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="플랫폼: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 이상"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="개인 정보 보호: 로컬 우선, 텔레메트리 없음"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <a href="en.md">English</a> · <a href="fr.md">Français</a> · <a href="de.md">Deutsch</a> · <a href="ja.md">日本語</a> · <a href="es.md">Español</a> · <strong>한국어</strong>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Meridian 기본 창" width="850">
</p>

## 개요

**Meridian**은 모바일 앱 개발자와 테스터를 위한 iOS 위치 시뮬레이션 및 디버깅 도구로, Windows 데스크톱에서 실행됩니다. Apple의 공식 DVT(Developer Tools) 디버깅 프로토콜을 기반으로, USB를 통해 지정한 WGS 84 좌표를 시뮬레이션 위치로 iPhone 또는 iPad에 전달하여 지역별 LBS 동작, 지도 표시, 시간대 로직을 디버깅할 수 있습니다.

프런트엔드는 **C++20 + Win32 + GDI+**로 네이티브하게 그려지며 Electron, Qt, WebView2 같은 런타임에 의존하지 않습니다. 장치 통신은 독립 프로세스로 패키징된 Python 엔진이 담당하며 `pymobiledevice3 11.12.5`로 고정되어 있습니다. UI는 자체 벡터 세계 지도(Natural Earth 데이터)를 그리며 Apple 랜드마크 프리셋 9개를 내장하고 있습니다. 앱 UI는 간체 중국어, 번체 중국어, 영어로 제공되며(Windows 표시 언어에 따라 자동 감지), 이 문서에 인용된 버튼 이름은 영어 UI 표기에 해당합니다.

> 본 프로젝트는 독립적인 오픈 소스 도구이며 Apple Inc.과 어떠한 공식적인 관련도 없습니다.

## 주요 기능

- **네이티브 및 경량**: C++20 / Win32 / GDI+로 직접 그리는 UI. GCC 런타임을 정적 링크하며 서드파티 UI 런타임이 필요 없습니다.
- **자체 벡터 지도**: Natural Earth 1:110m 육지 데이터를 내장하여 지도를 클릭해 지점을 선택할 수 있습니다. 좌표는 WGS 84를 사용합니다.
- **랜드마크 프리셋**: 전 세계 Apple 랜드마크 9곳을 내장하고 있으며(아래 "미리 정의된 랜드마크" 섹션 참조), 임의의 위도/경도를 직접 입력할 수도 있습니다.
- **표준 디버깅 인터페이스**: pymobiledevice3의 RSD / DVT 채널을 통해 시스템의 위치 시뮬레이션(Location Simulation) 디버깅 인터페이스를 호출합니다. 이는 표준 개발자 디버깅 기능입니다.
- **개발자 모드 안내**: 장치의 개발자 모드 상태를 감지하고, 활성화 요청을 장치에 보낼 수 있습니다(최종 확인은 장치에서 이루어집니다).
- **세션 단위 복원**: 세션을 종료하거나 창을 닫으면 시뮬레이션 위치를 능동적으로 지웁니다. 장치에서 복원이 확인되지 않으면 성공을 거짓으로 보고하는 대신 UI에 경고가 계속 표시됩니다.
- **개인 정보 보호 우선**: 텔레메트리 없음, 로그 업로드 없음. 장치 식별자는 프로세스 경계를 넘지 않으며 UI는 무작위 임시 토큰으로만 엔진과 통신합니다.
- **다국어 UI**: 간체 중국어 / 번체 중국어 / 영어. Windows 표시 언어에 따라 자동 선택되며 수동 전환도 가능합니다.

## 인터페이스 미리보기

| 작업 공간 | 연결 가이드 | 정보 및 개인 정보 보호 |
| :---: | :---: | :---: |
| ![작업 공간](../screenshot.png) | ![연결 가이드](../guide.png) | ![정보 및 개인 정보 보호](../privacy.png) |

## 빠른 시작

### 사전 준비

- **운영 체제**: Windows 10 또는 Windows 11(x64).
- **드라이버**: 공식 [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) 앱 또는 최신 iTunes를 설치하여 Apple Mobile Device USB 드라이버를 확보하세요.
- **케이블**: 데이터 전송을 지원하는 USB 케이블(정품 또는 MFi 인증).

### 단계

1. 이 리포지터리의 [Releases](https://github.com/Lapineko/Meridian/releases) 페이지에서 `Meridian-0.1.0-windows-x64.zip`을 다운로드합니다.
2. 압축 파일을 임의의 폴더에 **완전히 압축 해제**하되, `Meridian.exe`와 `engine/`, `data/`, `assets/` 폴더의 상대 위치가 변하지 않도록 유지합니다.
3. `Meridian.exe`를 더블 클릭하여 실행합니다(UI 언어는 시스템을 따르며, 상단 탭 바 왼쪽에 있는 언어 버튼으로 전환할 수도 있습니다).
4. USB 케이블로 iPhone을 PC에 연결하고 잠금을 해제한 다음, 표시되는 대화 상자에서 **"이 컴퓨터 신뢰"**를 탭합니다.
5. 장치에서 개발자 모드가 켜져 있는지 확인한 후(아래 "개발자 모드" 섹션 참조) **"Scan Devices"**를 클릭합니다.
6. 드롭다운 목록에서 장치를 선택한 다음, 랜드마크 프리셋을 클릭하거나 **"You Are Here"**를 클릭해 현재 네트워크의 대략적인 좌표를 입력하거나 WGS 84 좌표를 직접 입력한 후, 마지막으로 **"Start Simulation"**를 클릭합니다.
7. iPhone 기본 "지도" 앱을 열어 위치 변화를 확인합니다.
8. 사용이 끝나면 **"Restore Real Location"**를 클릭하고 휴대폰 지도에서 실제 위치로 복원되었는지 확인합니다.

## 개발자 모드

위치 시뮬레이션에는 장치가 개발자 모드에 있어야 합니다. Windows에서는 다음 두 가지 방법으로 활성화할 수 있습니다.

**방법 1: 휴대폰에서 직접 활성화(권장)**

iPhone의 **"설정 → 개인정보 보호 및 보안 → 개발자 모드"**로 이동해 직접 켜고, 시스템 안내에 따라 재시동합니다.

**방법 2: 본 소프트웨어가 활성화 요청 전송**

소프트웨어는 AMFI 서비스를 통해 선택한 장치에 개발자 모드 활성화 요청을 보낼 수 있습니다. 이후 장치가 재시동하며, 최종 확인은 휴대폰 화면에서 이루어집니다.

> [!IMPORTANT]
> iOS 보안 메커니즘 때문에 잠금 화면 암호가 설정된 상태에서는 시스템이 해당 요청을 거부합니다(소프트웨어에 해당 오류가 표시됨). 이 방법을 사용하려면 먼저 휴대폰의 **"설정 → Face ID 및 암호"**에서 직접 잠금 화면 암호를 임시로 꺼야 합니다(Face ID도 함께 임시 비활성화됨). **본 소프트웨어는 사용자의 암호를 읽거나 기록하거나 저장하지 않습니다.** 요청을 보낸 후 iPhone이 자동으로 재시동되므로, 휴대폰 화면에서 "개발자 모드 켜기"를 확인한 다음 **즉시 잠금 화면 암호와 Face ID를 다시 설정하세요**. 이미 개발자 모드가 켜진 장치는 암호를 끌 필요가 없습니다.

## 사용 범위와 호환성

- **동작 원리**: 본 도구는 표준 DVT 프로토콜을 통해 시스템의 위치 시뮬레이션 인터페이스를 호출하여 장치가 보고하는 시뮬레이션 GPS 좌표를 변경합니다. 인터페이스 호출 성공은 프로토콜 흐름이 완료되었음을 의미할 뿐이며, **장치의 실제 위치가 독립적으로 검증되었음을 의미하지 않습니다**.
- **시스템 버전**: 소스 코드는 **iOS 17.4 이상**을 강제합니다(이전 버전은 명시적으로 거부됨). 더 최신 버전에서의 사용 가능 여부는 `pymobiledevice3 11.12.5` 및 해당 개인화된 개발자 디스크 이미지(DDI)의 지원 여부에 따라 달라집니다. 첫 연결 시 현재 iOS 버전에 맞는 이미지를 네트워크로 다운로드해야 할 수 있습니다.
- **검증 상태**: 단위 테스트는 시뮬레이션 장치를 대상으로 실행되며 좌표 검증, 익명 장치 검색, 세션 복원, 연결 끊김 감지 등의 로직을 다룹니다. **실제 GPS 동작과 최신 iOS 버전과의 호환성은 실기에서 검증되지 않았습니다**. 자세한 내용은 [docs/verification.md](../verification.md)를 참조하세요. 이 문서는 어떠한 호환성이나 성공 보장도 하지 않습니다.
- **지역 서비스 제한**: GPS 좌표 시뮬레이션은 지역 제한이 있는 시스템 서비스(Apple Intelligence 등)를 **잠금 해제하지 않으며, 잠금 해제를 약속하지도 않습니다**. 이러한 기능의 사용 가능 여부는 장치 칩, iOS 버전, 시스템 언어, Siri 설정 및 Apple 서버 측 정책에 따라 달라집니다. [Apple 공식 문서](https://support.apple.com/ko-kr/121115)에 따르면 중국 본토에서 구입한 iPhone 기기에서는 Apple Intelligence 등의 일부 기능을 사용할 수 없습니다. 본 도구는 **Apple 계정 지역을 변경하지 않고, 하드웨어 판매 지역을 변조하지 않으며, 시스템 수준 또는 서버 측 인증을 우회할 수 없습니다**.
- **위치 복원**: 창을 정상적으로 닫거나 "Restore Real Location"를 클릭하면 프로그램이 시뮬레이션 상태를 능동적으로 지웁니다. 예기치 않은 연결 끊김, 충돌 또는 강제 종료가 발생하면 복원이 적용되지 않았을 수 있습니다. 이 경우 UI가 계속 경고하므로, 다시 연결한 후 복원을 클릭하거나 iPhone을 재시동하세요(재시동하면 시뮬레이션 위치가 초기화됩니다).
- **Apple Watch**: 페어링된 Apple Watch 등의 액세서리는 이론상 동기적으로 영향을 받을 수 있지만, 작성자는 실기 검증용 해당 장치를 보유하고 있지 않으며 Watch 전용 루틴도 작성하지 않았습니다. 관련 적용은 커뮤니티의 기여를 환영합니다.

## 미리 정의된 랜드마크

프리셋은 [`data/presets.json`](../../data/presets.json)에 정의되어 있으며, 좌표 출처는 Apple의 공개 페이지입니다(리테일 스토어 페이지의 구조화 데이터. Apple Park은 캠퍼스의 대략적인 중심점). 프리셋은 대표적인 위치를 빠르게 선택하기 위한 편의 기능일 뿐이며, 프로토콜 수준에서 모든 좌표의 효과는 동일합니다. 정확한 지점은 WGS 84 값을 직접 입력하세요.

| 지역 | 랜드마크 | 위도 | 경도 |
| :--- | :--- | ---: | ---: |
| 미국 | Apple Park 캠퍼스 | 37.334643 | -122.008972 |
| 미국 | Apple Park Visitor Center | 37.332890 | -122.005200 |
| 중국 홍콩 | Apple ifc mall | 22.284630 | 114.159172 |
| 일본 | Apple Marunouchi | 35.680176 | 139.763855 |
| 영국 | Apple Regent Street | 51.514240 | -0.142140 |
| 독일 | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| 프랑스 | Apple Champs-Élysées | 48.872217 | 2.301233 |
| 싱가포르 | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| 오스트레일리아 | Apple Sydney | -33.868890 | 151.206780 |

## 개인 정보 보호 및 네트워크 투명성

- **텔레메트리 없음, 로컬 우선**: 장치 이름, 일련 번호, UDID, 위치 궤적 또는 충돌 로그를 기록하지 않습니다. 백그라운드 상주 프로세스, 계정 시스템 또는 데이터 보고 메커니즘을 두지 않습니다.
- **프로세스 간 격리**: 장치 식별자는 백그라운드 엔진 프로세스 내에서만 사용되며, 프런트엔드 UI는 무작위 임시 토큰으로만 상호작용합니다. 디스크나 로그에 기록하지 않으며, 서드파티 라이브러리의 원시 출력과 예외 텍스트는 모두 폐기됩니다.
- **네트워크 동작 투명성**:
  - 모든 위치 변경은 사용자의 PC와 본인 장치 사이의 USB 채널 내에서 완료됩니다.
  - 개인화된 개발자 디스크 이미지(DDI)를 처음 마운트할 때, 일치하는 서명 이미지를 다운로드하기 위해 Apple 공식 서버에 연결해야 할 수 있습니다.
  - **"You Are Here"**를 클릭하면 공개 IP 지오로케이션 서비스(ipapi.co / ipwho.is)에 읽기 전용 HTTPS 쿼리를 보내 대략적인 참조 좌표를 채웁니다. 이 쿼리는 하드웨어 식별자를 전송하지 않으며 위치 로그를 기록하지 않습니다.

## 아키텍처

- **프런트엔드**: `src/main.cpp` — C++20 / Win32 / GDI+ 단일 창 애플리케이션으로, 지도와 컨트롤을 직접 그리며 DPI 스케일링을 지원합니다.
- **엔진**: `backend/bridge.py` — PyInstaller로 `engine/meridian-engine.exe`로 패키징됩니다. 프런트엔드와 익명 파이프를 통해 JSON Lines(stdin으로 명령 / stdout으로 이벤트)를 주고받으며, 셸을 거치지 않고 네트워크 리스너도 열지 않습니다.
- **장치 채널**: USB 검색 → 페어링 및 개발자 모드 확인 → 개인화 DDI 마운트 → UserspaceRsdTunnel → DVT LocationSimulation. 세션 중에는 2초마다 USB 연결 상태를 확인하며, DDI 다운로드 등 일부 단계를 제외하고 각 단계에 타임아웃 상한이 있습니다.
- 자세한 설계는 [docs/architecture.md](../architecture.md)를 참조하세요.

## 소스에서 빌드하기

### 1. WSL에서 C++ 프런트엔드 크로스 컴파일

Ubuntu 24.04(WSL 2)에서 MinGW-w64로 크로스 컴파일하는 것을 권장합니다.

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

결과물은 `.build/windows/Meridian.exe`에 출력되며 GCC 런타임이 정적 링크됩니다.

### 2. Windows에서 Python 엔진 패키징

Windows PowerShell(Python 3.12 x64)에서 다음을 순서대로 실행합니다.

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1`은 순서대로 다음을 수행합니다. 전체 단위 테스트 → 엔진을 `release/Meridian/engine`로 패키징 → 엔진 및 프런트엔드 자체 테스트(`--self-test`) → 개인 정보 및 민감 정보 감사 → `Meridian-0.1.0-windows-x64.zip`, 소스 아카이브 및 SHA256 체크섬 목록 생성, 이어서 포터블 패키지 스모크 테스트. CI 워크플로는 [.github/workflows/build.yml](../../.github/workflows/build.yml)에 있습니다.

### 3. 명령줄 및 자체 테스트 도구

- `ios_location_tool.py`: 선택적 명령줄 프런트엔드. 예: `python ios_location_tool.py --preset 1`, `python ios_location_tool.py --lat 37.334643 --lon -122.008972`, `--clear`(먼저 `requirements.txt`의 의존성을 설치해야 함).
- `diagnose_system.py`: JSON 형식으로 의존성 자체 점검 정보를 출력합니다(운영 체제, Python 및 pymobiledevice3 버전, 좌표 검증 결과).
- `Meridian.exe --self-test report.json`: 네이티브 UI 자체 테스트를 실행합니다. `Meridian.exe --render-preview out.png [페이지 0-2] [언어 0-2]`: UI 미리보기를 오프스크린으로 렌더링합니다.
- `engine/meridian-engine.exe --self-test`: 패키징된 엔진의 임포트 전용 자체 테스트(장치에 연결하지 않음).

## 기여

호환성, 접근성, 지도 상호작용 및 문구 개선을 환영합니다. 규칙은 [CONTRIBUTING.md](../../CONTRIBUTING.md)를 참조하세요. 주요 사항:

- 백엔드 stdout에는 익명 JSON 이벤트만 허용됩니다. 원시 예외, UDID, 장치 이름 또는 전체 명령 로그를 추가하지 마세요.
- "명령 전송됨"을 "실제 위치 검증됨"으로 작성하지 마세요. 복원 실패는 UI에 반드시 표시되어야 합니다.
- 장치 로직을 수정한 후 `python -m unittest discover -s tests -v`를 실행하세요.
- 문제 보고에는 iOS 버전, 기기 분류, 앱 버전, 익명 오류 코드 및 재현 단계만 포함하세요. 페어링 기록, Apple ID, 일련 번호 또는 개인 위치 정보는 제출하지 마세요([SECURITY.md](../../SECURITY.md) 참조).

## 면책 조항 및 사용 규정

> [!IMPORTANT]
> 본 프로젝트는 모바일 개발 테스트 및 기술 연구를 위한 오픈 소스 도구입니다.

1. **용도 제한**: 모바일 앱 개발자가 LBS 시나리오를 디버깅하고, 지역 간 지도 동작을 테스트하며, 하위 계층 통신 프로토콜을 학술적으로 연구하는 용도로만 제공됩니다.
2. **남용 금지**: 법률 및 규정을 위반하거나, 제3자의 정당한 권리를 침해하거나, 공정한 경쟁을 해치는 행위에 본 소프트웨어를 사용해서는 안 됩니다. 여기에는 다음이 포함되나 이에 국한되지 않습니다.
   - 차량 호출, 화물, 즉시 배송 등의 플랫폼에서 허위 주문 접수, 주문 가로채기 및 배차 사기;
   - 기업 출퇴근 관리 소프트웨어에서의 허위 위치 및 출근 기록 사기;
   - 온라인 게임의 공정성을 해치는 치트, 봇 또는 이익 편취 행위;
   - 규제 정책 회피 또는 제3자 서비스 약관(ToS) 위반.
3. **책임 면제**: 프로젝트 작성자 및 기여자는 본 소프트웨어의 직접적 또는 간접적 사용·배포로 인해 개인이나 조직이 겪는 법적 분쟁, 행정 처분, 계정 정지, 데이터 손실 또는 하드웨어 장애에 대해 어떠한 책임도 지지 않습니다. 본 소프트웨어를 다운로드, 복제, 빌드 또는 실행하는 것은 본 규정을 읽고 이해하며 준수하는 데 동의한 것으로 간주됩니다.

## 라이선스 및 크레딧

- 본 프로젝트는 **[GPL-3.0-or-later](../../LICENSE)** 라이선스로 오픈 소스화되어 있습니다.
- 장치 통신 프로토콜은 [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5(GPL-3.0-or-later)를 기반으로 합니다.
- JSON 파싱에는 [nlohmann/json](https://github.com/nlohmann/json) 3.12.0(MIT, `third_party/`에 번들됨)을 사용합니다.
- 지도 데이터는 [Natural Earth](https://www.naturalearthdata.com/)의 1:110m 육지 데이터(퍼블릭 도메인)를 사용합니다.
- 그 밖의 서드파티 의존성 및 라이선스 전문은 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)와 배포 패키지 내 `licenses/` 디렉터리를 참조하세요.
- 본 프로젝트는 독립적인 오픈 소스 도구이며 Apple Inc.과 어떠한 공식적 관련이나 상업적 관계도 없습니다.
