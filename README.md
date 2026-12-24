# K-SecRemover 🛡️ (v1.1.0)

> **대한민국 은행 · 카드 · 증권 · 공공기관 설치형 보안 프로그램 탐지 및 안전 일괄 제거기**  
> 제작자 블로그 (**Daily Utility Box**): https://app-craft.blogspot.com/  
> 공식 사용 가이드 및 업데이트 안내: https://app-craft.blogspot.com/2026/12/k-secremover.html  
> 별도 런타임 설치 없이 Windows 10/11에서 바로 실행되는 단일 `.exe` 오픈소스 유틸리티

---

## 주요 기능

1. **최신 보안 프로그램 DB 매칭 + 요구 은행·공공기관 표시**
   - `Veraport`, `TouchEn nxKey`, `AhnLab Safe Transaction(ASTx)`, `nProtect Online Security`, `Delfino`, `AnySign4PC`, `MagicLine4NX`, `INISAFE CrossWeb EX`, `CrossEX`, `IPinside LWS`, `VestCert`, `MarkAny ePageSAFER` 등 **34종 이상**의 국내 금융·공공기관 설치형 보안 모듈을 탐지합니다.
   - 각 프로그램이 **어느 은행·카드사·공공기관에서 설치를 요구했는지** 한눈에 보여줍니다.
   - `최신 보안 프로그램 전체 목록 & 기관별 조회` 탭에서 국민은행, 신한은행, 홈택스, 정부24 등 기관별로 어떤 보안 프로그램이 쓰이는지 사전 조회도 가능합니다.

2. **국내 보안 벤더 · Authenticode 디지털 서명 휴리스틱 탐지**
   - DB에 아직 등록되지 않은 **신규·변종 보안 프로그램**도 놓치지 않도록 `RaonSecure`, `WIZVERA`, `INCA Internet`, `DreamSecurity`, `MarkAny`, `iniLINE`, `YettieSoft` 등 국내 보안 벤더의 **제조사(Publisher) + 실행 파일 Authenticode 코드 서명 + 보안 모듈 키워드**를 분석해 자동 탐지합니다.
   - 탐지된 신규 프로그램은 버튼 한 번(`신규 DB용 JSON 복사`)으로 `data/programs.json`에 추가할 수 있습니다.

3. **안전 화이트리스트 (개인/기업 백신 오탐 원천 방지)**
   - `AhnLab V3 Lite`, `V3 Internet Security`, `AhnLab EPP`, `알약`, `한컴오피스(한글)` 등 일반 백신·업무 프로그램은 화이트리스트로 보호되어 절대 삭제 대상으로 잡히지 않습니다.

4. **공식 언인스톨러 기반 일괄 삭제 + 잔여 폴더 탐지**
   - 레지스트리를 임의로 손상시키지 않고 각 프로그램의 공식 언인스톨러(`UninstallString`, `MsiExec /X`)를 순차 호출합니다.
   - 제어판에서 삭제된 뒤에도 `Program Files (x86)`에 남아 날짜별 로그가 쌓이는 잔여 폴더(`YettieSoft\Goji`, `MarkAny\ePageSafer`, `INCAInternet` 등)도 별도로 탐지해 보여줍니다.
   - **공동인증서 파일(`NPKI` 폴더)은 절대 삭제하지 않습니다.**

5. **실행 시 최신 리스트 자동 동기화 & 휴리스틱 탐지**
   - **실행 시 자동 동기화**: 앱을 실행할 때마다 공개 한국 보안프로그램 오픈소스(`gura-remover`, `MacSAFER`)에서 최신 시그니처를 자동으로 동기화하고 상단 배너로 결과를 안내합니다.
   - **로컬 휴리스틱 탐지**: 리스트에 없는 신규·변종 보안 프로그램도 국내 보안 벤더 및 Authenticode 디지털 서명 분석을 통해 PC에서 자동으로 발견합니다.

---

## 프로젝트 구조

```text
K-SecRemover/
├── data/
│   └── programs.json                 # 최신 보안 프로그램 DB + 요구 기관 + 화이트리스트
├── src/
│   ├── Models.cs                     # DB/탐지 결과/설정 모델
│   ├── DatabaseManager.cs            # 내장 DB + GitHub Raw 원격 동기화 + JSON 스니펫 생성
│   ├── ScannerEngine.cs              # 레지스트리 + Authenticode 디지털 서명 + 잔여 폴더 스캐너
│   ├── UninstallerEngine.cs          # 공식 언인스톨러 순차 실행 + 프로세스/서비스 사전 종료
│   ├── MainForm.cs                   # 모던 WinForms UI (3개 탭)
│   ├── Program.cs                    # GUI 진입점 및 CLI(--scan-out) 지원
│   └── app.manifest                  # High-DPI 및 Windows 10/11 비주얼 스타일 매니페스트
├── scripts/
│   └── update_db.ps1                 # 오픈소스·기관 사이트 자동 수집 및 DB 무결성 검증 스크립트
├── .github/workflows/
│   └── update-db.yml                 # 매주 자동 실행되는 GitHub Actions 워크플로우
├── blog/
│   └── blog-post-draft.md            # 블로그 게시용 포스팅 초안 (Markdown)
├── build.bat                         # Windows 기본 내장 csc.exe 원클릭 단일 EXE 빌드 스크립트
└── dist/
    └── KSecRemover.exe               # 빌드된 단일 실행 파일 (약 120KB)
```

---

## 직접 빌드하는 방법 (SDK 설치 불필요)

Windows 10/11에 기본 내장된 `.NET Framework 4.x` 컴파일러(`csc.exe`)만 사용하므로 Visual Studio나 .NET SDK 설치 없이 바로 빌드할 수 있습니다.

```cmd
build.bat
```

빌드가 완료되면 `dist\KSecRemover.exe` 단일 실행 파일이 생성됩니다.

### CLI 모드로 내 PC 빠른 점검 (선택)

```powershell
.\dist\KSecRemover.exe --scan-out scan_result.json
```

---

## 블로그 운영자용 원격 자동 업데이트 설정

1. 이 프로젝트를 본인 GitHub 저장소에 업로드합니다.
2. `src/Models.cs`의 `RemoteDbUrl` 기본값(또는 앱 내 `리스트 자동 업데이트` 탭)을 본인 저장소의 Raw URL로 변경합니다.
   ```text
   https://raw.githubusercontent.com/<본인ID>/<저장소명>/main/data/programs.json
   ```
3. GitHub 저장소의 `Actions` 탭에서 `Update Korean Security Program DB` 워크플로우를 활성화하면 매주 월요일 자동으로 최신 리스트를 점검하고 변경 시 PR을 올려줍니다.

---

## 면책 조항

- 본 도구는 공식 언인스톨러 호출을 돕는 유틸리티입니다.
- 회사 업무용 사내 보안 솔루션(DRM, 사내 EDR 등)이 설치된 업무 PC에서는 삭제 전 체크 목록을 반드시 확인해 주세요.
