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

## 주요 기능

![기간과 내용으로 문서를 검색하고, 연결한 자료를 업무별로 분류하고, 자주 쓰는 파일을 즐겨찾기에 저장하는 예시](assets/features.webp)

## 앱 화면

가상 업무 문서로 촬영했습니다. 미리보기를 누르면 전체 화면이 열립니다.

<p>
  <a href="assets/screenshots/content-search.webp"><img src="assets/screenshots/content-search.webp" width="224" alt="내용 검색 화면 크게 보기" /></a>
  <a href="assets/screenshots/work-categories.webp"><img src="assets/screenshots/work-categories.webp" width="224" alt="업무별 분류 화면 크게 보기" /></a>
  <a href="assets/screenshots/favorites.webp"><img src="assets/screenshots/favorites.webp" width="224" alt="즐겨찾기 화면 크게 보기" /></a>
</p>

## 처음 시작하기

1. 앱을 열고 초기 설정에서 문서 분석 AI와 검색 판정 AI를 각각 연결합니다.
2. **폴더 연결**을 눌러 분석할 업무 폴더를 추가합니다.
3. 검색창에 기억나는 단서를 적습니다. 예를 들어 **“지난달에 작성한 고객 응대 매뉴얼”**처럼 내용과 기간을 함께 검색할 수 있습니다.

문서는 원래 위치에 두고 앱에서 업무별로 묶어 볼 수 있습니다. 자주 여는 문서는 즐겨찾기에 저장합니다.

## 사용 환경과 데이터

두 배포 파일은 업무 문서, 색인, AI 연결 정보가 비어 있는 상태에서 시작합니다. AI 분석과 판정에는 설정한 서비스에 접속할 수 있어야 하며, 처리할 문서 내용이나 발췌가 해당 서비스로 전송될 수 있습니다. 연결할 자료와 서비스는 소속 조직의 데이터 정책에 맞게 선택하세요.

파일의 SHA-256은 [릴리스 안내](https://github.com/KEEKE132/ai-finder/releases/latest)에 기록했습니다.
