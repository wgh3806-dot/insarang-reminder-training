# 인사랑 초과 알리미 | AI 활용 프로그램 개발 실습

Python, VS Code, ChatGPT, Codex를 활용하여 **Windows용 초과근무 확인 알림 프로그램**을 단계별로 만들어 보는 실습 자료입니다.

이 저장소는 **실습용 프롬프트 배포**를 위한 공간입니다. 완성된 프로그램이나 인사랑 시스템 자체를 제공하는 저장소가 아닙니다.

## 📥 실습 자료 다운로드

**`인사랑_초과알리미_직원실습용_프롬프트_22단계.txt`** 파일을 내려받아 Windows 메모장으로 열어주세요.

- **TXT 파일만 받기:** 저장소 파일 목록에서 해당 `.txt` 파일 클릭 → **Raw** 또는 **Download raw file** 선택 후 저장
- **전체 자료 받기:** 저장소 상단 **Code → Download ZIP** 선택 → 압축 해제

※ GitHub의 버튼 명칭과 위치는 화면에 따라 조금 다를 수 있습니다.

## 🧰 개발 PC 사전 준비

| 프로그램 | 용도 |
|---|---|
| Python 3.13.x (64비트) | Python 실행 환경 |
| Visual Studio Code | 코드 편집 |
| VS Code Python 확장 (Microsoft) | Python 개발 지원 |
| VS Code Codex 확장 (OpenAI) | AI 코딩 실습 후반부 |
| Inno Setup | Setup.exe 제작 단계 |

**다운로드:** [Python](https://www.python.org/downloads/windows/) · [VS Code](https://code.visualstudio.com/) · [Inno Setup](https://jrsoftware.org/isdl.php)

Python 설치 후 **Windows CMD**에서 다음 명령어를 한 줄씩 실행합니다.

```cmd
python --version
python -m pip --version
python -m pip install --upgrade pip
python -m pip install PySide6 holidays pyinstaller
python -m pip show PySide6 holidays pyinstaller
```

> 별도의 .NET SDK, Java JDK 또는 Android SDK는 이 실습에 필요하지 않습니다. 소프트웨어 설치 및 AI 서비스 사용은 소속 기관 정책을 확인해 주세요.

## 🧭 실습 순서 (총 22단계)

| 단계 | 내용 | 진행 환경 |
|---|---|---|
| STEP 00 | Python·VS Code·확장 프로그램 설치 및 CMD 환경 구축 | 개발 PC |
| STEP 01~03 | 프로그램 요구사항 정의와 개발 방식 설정 | ChatGPT |
| STEP 04~11 | 기본 창·버튼·타이머·공휴일·트레이 기능 개발 | ChatGPT + VS Code |
| STEP 12 | 직접 개발에서 Codex로 전환 | ChatGPT |
| STEP 13~17 | 코드 분석·자동 실행·설정 저장·기능 보완 | VS Code Codex |
| STEP 18~19 | 운영 모드 확인·EXE 제작·설치 파일 작성 | VS Code Codex, Inno Setup |
| STEP 20 | 아이콘 디자인 요청 | ChatGPT |
| STEP 21 | 아이콘 적용 및 재빌드 | VS Code Codex |

## ▶ 실습 방법

1. TXT 파일을 메모장으로 열고 **STEP 00**부터 준비합니다.
2. 각 단계의 **[입력 위치]**를 확인합니다.
3. **[복사 시작]**과 **[복사 끝]** 사이의 문장만 복사해 지정된 ChatGPT 또는 Codex에 입력합니다.
4. 안내에 따라 파일을 수정하고 프로그램을 실행한 후, 정상 동작을 확인합니다.
5. 오류가 있으면 다음 단계로 넘어가지 말고 오류 메시지와 실행 상황을 AI에 전달해 해결합니다.

**전체 프롬프트를 한 번에 입력하지 마세요.** 한 단계씩 진행하는 실습입니다. 개발 경로 `C:\Projects2\insarang-reminder`는 실습 PC 환경에 맞게 변경할 수 있습니다.

## 🔒 유의사항

- 인사랑 실제 주소, 직원 개인정보, 아이디·비밀번호, 인증정보, 내부 시스템 구성정보를 공개 저장소나 공개 AI 대화에 입력하지 마세요.
- 이 실습 프로그램은 **초과근무 확인을 잊지 않도록 알리는 도구**입니다. 인사랑 로그인이나 근무기록을 자동 처리하지 않습니다.
- 실행 파일의 기관 내 배포는 보안 및 소프트웨어 설치 정책을 확인한 뒤 진행하세요.
- 이 자료는 과거 개발 흐름을 **교육 실습에 맞게 재구성한 프롬프트**입니다. 당시 실제 대화 메시지와 완전히 동일한 원문은 아닙니다.

## 📁 권장 저장소 파일 구성

```text
insarang-reminder-training/
├─ README.md
└─ 인사랑_초과알리미_직원실습용_프롬프트_22단계.txt
```

---

**실습 목표:** AI에게 요구사항을 설명하고, 실행 결과를 확인하며, 수정 요청을 반복해 하나의 Windows 업무 알림 프로그램을 완성하는 과정을 경험합니다.
