# K-SecRemover (v1.2.0)

은행·카드·증권·공공기관 사이트 이용 후 PC에 남아 있는 설치형 보안 프로그램을 찾아 한 번에 정리하는 Windows 유틸리티입니다.  
별도 런타임(.NET SDK 등) 설치 없이 Windows 10/11에서 단일 `.exe` 파일로 바로 실행됩니다.

- **제작자 블로그 (Daily Utility Box)**: https://app-craft.blogspot.com/
- **사용법 및 업데이트 안내**: https://app-craft.blogspot.com/2026/12/k-secremover.html
- **다운로드**: [Releases (v1.2.0)](https://github.com/an-ethan/K-SecRemover/releases/latest)

---

## 스크린샷 (v1.2.0)

![내 PC 탐지](ksecremover-tab1.png)

| 전체 목록 (기관·분류별 조회) | 업데이트 · 로그 |
| :---: | :---: |
| ![전체 목록](ksecremover-tab2.png) | ![업데이트 및 로그](ksecremover-tab3.png) |

---

## v1.2.0 변경 사항

- **UI 전면 개편**: 상단 배너·KPI 카드·홍보 카드 등을 걷어내고 메뉴바·탭·컴팩트 표·상태바 중심의 네이티브 Windows 유틸리티 구성으로 재설계했습니다.
- **정보 밀도 개선**: 목록 행 높이(25px)와 툴바를 줄여 한 화면에 더 많은 항목이 보이도록 조정하고, 상세 패널 스크롤바는 내용이 넘칠 때만 표시합니다.
- **키보드 단축키 및 편의 기능**: `F5`(다시 스캔), `Ctrl+F`(검색창 포커스), 항목 더블 클릭(설치 폴더 열기), 메뉴/하단 상태바의 권한 확인 및 링크 동선을 정리했습니다.
- **실행 파일 메타데이터**: 파일 버전 정보를 `1.2.0.0`으로 맞췄습니다.

---

## 주요 기능

1. **보안 프로그램 탐지 및 요구 기관 표시**
   - `Veraport`, `TouchEn nxKey`, `AhnLab Safe Transaction(ASTx)`, `nProtect Online Security`, `Delfino`, `AnySign4PC`, `MagicLine4NX`, `INISAFE CrossWeb EX`, `CrossEX`, `IPinside LWS`, `VestCert`, `MarkAny ePageSAFER` 등 35종 이상의 금융·공공 보안 모듈을 탐지합니다.
   - 각 항목을 선택하면 요구 은행·공공기관 목록, 설치 경로, 제거 명령, 실행 중인 프로세스/서비스를 바로 확인할 수 있습니다.
   - **전체 목록** 탭에서 기관별·분류별로 어떤 보안 프로그램이 쓰이는지 미리 조회할 수 있습니다.

2. **미등록 항목 로컬 탐지**
   - DB에 없는 신규·변종 모듈도 `RaonSecure`, `WIZVERA`, `INCA Internet`, `DreamSecurity`, `MarkAny`, `iniLINE`, `YettieSoft` 등 국내 보안 벤더의 제조사 정보, Authenticode 디지털 서명, 보안 모듈 키워드를 기준으로 탐지합니다.
   - 하단 **JSON 복사** 버튼으로 항목 정보를 복사해 제보할 수 있습니다.

3. **백신·업무 프로그램 오탐 제외**
   - `AhnLab V3 Lite`, `V3 Internet Security`, `AhnLab EPP`, `알약`, `한컴오피스(한글)` 등 일반 백신과 업무 프로그램은 예외 목록으로 보호해 삭제 대상으로 표시하지 않습니다.

4. **공식 언인스톨러 기반 삭제 및 잔여 폴더 탐지**
   - 레지스트리를 임의로 수정하지 않고 각 프로그램의 공식 언인스톨러(`UninstallString`, `MsiExec /X`)를 순서대로 실행합니다.
   - 제어판에서 지운 뒤 `Program Files (x86)` 등에 남은 잔여 폴더도 별도로 구분해 표시합니다. (안전을 위해 기본 체크 해제)
   - **공동인증서 폴더(`NPKI`)는 삭제하지 않습니다.**

5. **실행 시 공개 목록 자동 동기화**
   - 실행할 때마다 공개 한국 보안프로그램 오픈소스(`gura-remover`, `MacSAFER`)에서 최신 시그니처를 확인해 로컬 캐시에 반영합니다.

---

## 사용 방법

1. [Releases](https://github.com/an-ethan/K-SecRemover/releases/latest)에서 `K-SecRemover.zip`을 받아 압축을 풉니다.
2. `KSecRemover.exe`(약 398KB)를 실행하면 자동으로 PC를 스캔합니다.
   - 코드 서명이 없는 개인 오픈소스 프로그램이므로 Windows SmartScreen 경고가 뜨면 `추가 정보 → 실행`을 누르거나 아래 방법으로 직접 빌드해 실행할 수 있습니다.
3. 삭제할 항목을 확인한 뒤 **선택 삭제** 버튼을 누릅니다. (관리자 권한이 필요하면 자동으로 재실행 여부를 묻습니다.)
4. 공식 제거 창이 순서대로 실행되며, 완료 후 자동으로 다시 스캔합니다.

### 직접 빌드 (SDK 설치 불필요)

Windows 10/11 기본 내장 `.NET Framework 4.x` 컴파일러(`csc.exe`)만 사용합니다.

```cmd
build.bat
```

빌드가 끝나면 `dist\KSecRemover.exe`가 생성됩니다. *(배포 저장소에는 `README.md`, 실행 스크린샷 3장, 릴리즈용 `K-SecRemover.zip`만 올라가 있습니다.)*

### CLI 옵션

```powershell
# 스캔 결과를 JSON 파일로 저장
.\dist\KSecRemover.exe --scan-out scan_result.json

# 콘솔에 텍스트로 출력
.\dist\KSecRemover.exe --scan
```

---

## 프로젝트 구조

```text
K-SecRemover/
├── assets/
│   ├── app-icon.png                  # 앱 아이콘 이미지
│   └── app.ico                       # 실행 파일 아이콘
├── blog/
│   ├── blog-post-draft.md            # 블로그 글 초안
│   └── screenshots/                  # v1.2.0 실행 스크린샷 (tab1~3)
├── data/
│   └── programs.json                 # 보안 프로그램 DB · 요구 기관 · 예외 목록
├── dist/
│   ├── KSecRemover.exe               # 빌드된 단일 실행 파일 (약 398KB)
│   └── K-SecRemover.zip              # 배포용 압축 파일 (exe + README)
├── scripts/
│   └── update_db.ps1                 # DB 갱신 및 무결성 점검 스크립트
├── src/
│   ├── Models.cs                     # 데이터 모델
│   ├── DatabaseManager.cs            # 내장 DB · 공개 피드 동기화 · JSON 복사
│   ├── ScannerEngine.cs              # 레지스트리 · 디지털 서명 · 잔여 폴더 스캐너
│   ├── UninstallerEngine.cs          # 공식 언인스톨러 실행 및 프로세스 종료
│   ├── MainForm.cs                   # WinForms 네이티브 UI (3개 탭)
│   ├── Program.cs                    # 진입점 · 어셈블리 정보 · CLI 옵션
│   └── app.manifest                  # High-DPI 및 비주얼 스타일 매니페스트
├── build.bat                         # csc.exe 원클릭 빌드 스크립트
└── README.md
```

---

## 주의 사항

- 본 도구는 공식 언인스톨러 실행을 도와주는 유틸리티입니다.
- 회사·기관 업무용 PC에서는 사내 DRM이나 업무 필수 클라이언트(`WebInspector` 등)가 함께 잡힐 수 있으므로 삭제 전 목록을 꼭 확인해 주세요.
