<div align="center">
  <img src="assets/ai-finder.png" alt="AI 파인더 아이콘" width="96">
  <h1>AI 파인더</h1>
  <p><strong>파일 이름을 몰라도, 기억나는 내용으로 찾습니다.</strong></p>
  <p><a href="https://github.com/KEEKE132/ai-finder/releases/latest"><strong>↓ Windows용 다운로드</strong></a></p>
</div>

업무 폴더를 연결하면 문서의 제목과 본문에서 후보를 찾고, 질문의 조건에 맞는 파일을 골라 보여주는 Windows 데스크톱 앱입니다.

## 다운로드

| 파일 | 실행 방법 | 데이터 저장 위치 |
| --- | --- | --- |
| [포터블 ZIP](https://github.com/KEEKE132/ai-finder/releases/latest/download/AI-Finder-Portable-Windows-x64.zip) | 압축을 전부 풀고 폴더 안의 `AI Finder.exe` 실행 | 실행파일 옆 `data` 폴더 |
| [단일 EXE](https://github.com/KEEKE132/ai-finder/releases/latest/download/AI-Finder-Windows-x64.exe) | 받은 파일을 바로 실행 | `%LOCALAPPDATA%\AI Finder` |

**실행 환경**　Windows x64 · Microsoft Edge WebView2 Runtime · .NET Framework  
Python은 배포 파일에 포함되어 있습니다.

## 앱 화면

가상 업무 문서로 촬영한 화면입니다.

### 내용으로 검색

기억나는 업무와 문서 종류를 함께 입력하면 조건에 맞는 파일을 찾고, 결과를 열어 본문을 확인할 수 있습니다.

![자연어 검색 결과와 선택한 문서의 본문](assets/screenshots/content-search.webp)

### 업무별 분류

연결한 자료를 업무별로 모아보고, 새로 추가한 문서의 분류와 본문을 확인할 수 있습니다.

![왼쪽의 업무별 분류와 새로 추가한 회의 메모](assets/screenshots/work-categories.webp)

### 즐겨찾기

자주 쓰는 파일에 별표를 붙여 따로 모아볼 수 있습니다.

![즐겨찾기 목록에 저장한 문서와 그 본문](assets/screenshots/favorites.webp)

## 처음 시작하기

1. 앱을 열고 초기 설정에서 문서 분석 AI와 검색 판정 AI를 각각 연결합니다.
2. **폴더 연결**을 눌러 분석할 업무 폴더를 추가합니다.
3. 검색창에 기억나는 단서를 적습니다. 예를 들어 **“지난달에 작성한 고객 응대 매뉴얼”**처럼 내용과 기간을 함께 검색할 수 있습니다.

문서는 원래 위치에 두고 앱에서 업무별로 묶어 볼 수 있습니다. 자주 여는 문서는 즐겨찾기에 저장합니다.

## 사용 환경과 데이터

두 배포 파일은 업무 문서, 색인, AI 연결 정보가 비어 있는 상태에서 시작합니다. AI 분석과 판정에는 설정한 서비스에 접속할 수 있어야 하며, 처리할 문서 내용이나 발췌가 해당 서비스로 전송될 수 있습니다. 연결할 자료와 서비스는 소속 조직의 데이터 정책에 맞게 선택하세요.

파일의 SHA-256은 [릴리스 안내](https://github.com/KEEKE132/ai-finder/releases/latest)에 기록했습니다.
