# J Browser

Chromium으로 만든 Windows용 무료 브라우저입니다. Codex, Grok, Antigravity 가운데 쓰는 AI에 로그인하거나, 열어 둔 Claude Code에 연결하거나, Claude API 키를 넣으면 브라우저 안의 일을 맡길 수 있습니다. AI가 없어도 쓸 수 있습니다.

## AI 없이 되는 것

- 한 번 보여 준 일을 레시피로 저장하고 다시 실행하기
- 흩어진 탭을 사이트별로 묶고, 오래된 탭을 보관하기
- 제목이 기억나지 않는 페이지를 내용으로 찾기
- 광고와 추적기 막기
- 외국어 페이지를 이 PC에서 한국어로 번역하기(영어, 일본어, 중국어 등 13개 언어)

## AI를 연결하면 되는 것

- 주소창에 할 일을 적어 맡기고, 지켜보다가 넘겨받기
- 화면에서 궁금한 곳을 가리키고 묻기, 열어 둔 탭 여러 개에 한꺼번에 묻기
- 영상 요약, 쇼핑몰 가격 비교, 정해진 시간에 하는 일, 번역한 글을 더 자연스럽게 다듬기

주소창 옆의 아이콘(돋보기, 말풍선, 시계, 모음함)을 누르면 됩니다. 연결하는 길은 세 가지이고, 메뉴의 "AI 연결"에서 고릅니다.

1. **Codex, Grok, Antigravity**: "설치하고 로그인"을 누르면 그 회사의 공식 설치 프로그램과 로그인 화면이 열립니다. 맡긴 일은 J Browser가 그 AI로 시작합니다.
2. **내가 연 Claude Code나 Codex**: Claude Code의 "J 작업 받기"를 누르고, 복사된 문장을 Claude Code에 붙여 넣습니다. 그 대화창이 열려 있는 동안 맡긴 일을 받아서 합니다. J Browser는 Claude Code를 설치하거나, 로그인하거나, 켜지 않습니다.
3. **Claude API 키**: 키를 넣으면 Claude가 바로 시작합니다. **Claude 구독과 별도로, 쓴 만큼 API 요금이 나옵니다.** 요금은 Anthropic이 그 키의 Console 계정에 청구합니다.

셋 가운데 하나도 없으면 위의 기능은 시작되지 않고, 맡긴 일은 AI 작업 패널에서 기다립니다. 정해진 시간에 하는 일은 그 시각을 건너뜁니다. AI는 이 파일에 들어 있지 않습니다. 요금과 약관은 그 회사의 것을 따릅니다.

반대로 Claude Code나 Codex의 대화창에서 이 브라우저를 쓰게 하려면, 처음 열리는 사용법의 "내 AI에 스킬 넣기"를 누르세요.

## 창을 닫아도 남습니다

창을 모두 닫으면 작업 표시줄의 트레이에 아이콘이 남고, 맡긴 일은 창 없이 이어집니다. 아이콘을 누르면 탭이 그대로 돌아옵니다. 끝내려면 아이콘 메뉴의 **완전히 종료**를 누르세요. 설정의 "시스템"에서 끌 수 있습니다. Windows를 켤 때 저절로 시작하지는 않습니다.

## 필요한 PC

- 64비트 Windows 11. Windows 10에서는 시험하지 않았습니다.
- 인터넷 영상과 라디오의 소리(AAC)는 Windows에 들어 있는 디코더로 냅니다. Windows N 버전은 Microsoft의 "미디어 기능 팩"을 먼저 설치하세요.
- 뜻으로 찾기는 메모리 8GB, 논리 프로세서 4개 이상에서 켜집니다. 처음 쓸 때 모델 165MB를 받습니다. 종량제 연결에서는 받지 않습니다.
- 페이지 번역도 메모리 8GB, 논리 프로세서 4개 이상과 AVX2가 있는 프로세서에서 됩니다. 언어마다 처음 한 번 번역 파일(약 40~80MB)을 GitHub에서 받습니다. 그보다 낮은 PC에서는 연결한 AI가 번역합니다.

## 설치

1. **[JBrowser-Setup.exe](https://github.com/OneJunyoung/J-Browser/releases/latest/download/JBrowser-Setup.exe)** 하나만 받습니다. 브라우저 전체가 들어 있고, 설치하는 동안 따로 받는 것은 없습니다.
2. 받은 파일을 열고 "설치"를 누릅니다. 관리자 권한은 필요 없습니다.
3. "J Browser 열기"를 누르거나, 바탕 화면 또는 시작 메뉴의 J Browser로 엽니다.

내 계정에만 설치됩니다(`%LOCALAPPDATA%\Programs\JBrowser-App`). 자동 업데이트도 함께 켜집니다(전에 직접 껐다면 꺼 둔 그대로입니다).

이 파일에는 코드 서명이 없습니다. 그래서 Windows가 "알 수 없는 게시자" 경고를 보여 줍니다. "추가 정보"를 누르면 "실행" 단추가 나옵니다. 받은 파일이 올린 파일과 같은지 확인하려면 PowerShell에서 아래 값을 `SHA256SUMS.txt`와 비교하세요.

```powershell
Get-FileHash .\JBrowser-Setup.exe
```

Windows의 스마트 앱 컨트롤이 켜져 있는 PC에서는 서명이 없는 앱이 막힐 수 있습니다. 이 앱 하나만 허용하는 방법은 없습니다. J Browser 때문에 보안 기능을 끄지는 마세요.

## 업데이트

설치하면 자동 업데이트가 켜집니다. 3시간마다 GitHub에서 새 버전을 찾고, 있으면 받아서 서명과 파일을 확인하고 이 PC에서 켜지는지 시험합니다. 종량제 연결에서는 받지 않습니다.

- 새 버전이 준비되면 Windows 알림이 지금 업데이트할지 묻습니다(그대로 두면 일주일에 한 번).
  - **지금 업데이트**를 누르면 브라우저가 닫혔다가, 새 버전으로 바뀌고, 탭과 함께 다시 열립니다. 하던 AI 작업은 멈추고 시크릿 창은 닫힙니다.
  - **나중에**를 누르면 그대로 씁니다. 트레이 아이콘의 메뉴에서 **완전히 종료**를 누를 때 바뀝니다.
  - 누르지 않았는데 브라우저를 끄는 일은 없습니다. 북마크와 로그인은 그대로입니다.
- 시작 메뉴의 **J Browser 업데이트**에서 지금 확인하거나, 끄거나, 다시 켤 수 있습니다. 받아 둔 새 버전이 있으면 여기에도 **지금 업데이트**가 있습니다. 자동 업데이트를 꺼 두었을 때는 **지금 확인**으로 받은 뒤 이 단추로 바꿉니다.
- 바로 전 버전은 프로그램 폴더 옆에 `JBrowser-App.old`로 남습니다. 다음 업데이트 때 지워집니다.
- 서명된 새 버전만 설치합니다. 그래도 이 저장소의 Watch에서 Releases를 고르면 새 버전 소식을 받습니다.

설치 파일로 설치했다면, 손으로 바꿀 때도 J Browser를 완전히 종료하고 새 버전의 `JBrowser-Setup.exe`를 엽니다. 같은 자리에 바꿔 넣고, 북마크와 로그인은 그대로 둡니다. 파일이 망가졌을 때 고치는 방법도 같습니다. AI를 연결했다면 `chrome://jbrowser-agent`에서 "새 버전이 필요함"이 보일 때 "업데이트"를 누릅니다. 자동 업데이트는 이것까지 합니다.

**`%LOCALAPPDATA%\J Browser` 폴더는 지우지 마세요.** 북마크, 비밀번호, 로그인이 거기에 있습니다. `User Data`라는 폴더가 안에 보이면 지우면 안 되는 폴더입니다.

## zip으로 쓰기

다른 폴더나 드라이브에 두고 싶을 때만 쓰세요. [Releases](https://github.com/OneJunyoung/J-Browser/releases)의 `JBrowser-159.0.8154.113-win-x64.zip`은 자동 업데이트도 받는 파일입니다.

- 압축을 풀고 `JBrowser-App` 폴더를 계속 둘 곳(예: `C:\Apps`)으로 옮긴 뒤 `Start-JBrowser.cmd`를 엽니다. **새 폴더를 만들거나 옮길 때마다 한 번은 꼭 이 파일로 여세요.** 뜻으로 찾기에 필요한 폴더 읽기 권한을 넣고 자동 업데이트를 켭니다.
- `Program Files`(자동 업데이트가 안 됩니다), `%LOCALAPPDATA%\J Browser`(북마크와 로그인이 있는 폴더입니다), OneDrive가 백업하는 폴더에는 두지 마세요.
- 손으로 바꾸려면 J Browser를 완전히 종료하고, `JBrowser-App` 폴더를 새 zip의 것으로 바꾼 뒤, `Start-JBrowser.cmd`로 한 번 엽니다.
- 지울 때는 `JBrowser-App` 폴더를 직접 지웁니다. 자동 업데이트가 켜져 있으면 업데이트 예약과 `JBrowser-App.old`는 몇 시간 안에 스스로 지워집니다. 꺼 두었다면 `JBrowser-App.old`도 직접 지웁니다.
- 설치 파일로 바꾸려면 설치한 뒤 zip으로 푼 폴더를 지웁니다. 북마크와 로그인은 같은 것을 씁니다.

## 지우기

1. AI를 연결했다면 사용법의 "내 AI에 스킬 넣기"에서 "빼기"를 먼저 누릅니다. 평소 쓰는 AI의 설정에서 J Browser 항목이 빠집니다. Claude API 키를 넣었다면 "AI 연결"의 키 화면에서 "키 지우기"도 누릅니다.
2. J Browser를 완전히 종료하고, Windows 설정의 "앱 > 설치된 앱"에서 J Browser를 제거합니다. 프로그램, 바로 가기, 업데이트 예약, 기본 브라우저 등록이 함께 지워집니다.

북마크, 비밀번호, 로그인까지 지우는 방법은 개인정보 안내(PRIVACY 파일)에 있습니다.

## 안 되는 것

- 복사 방지에 Widevine만 쓰는 영상과 음악을 Chromium으로 재생하기. Spotify가 그렇습니다. 이런 사이트는 그 탭 자리에서 Windows에 들어 있는 Microsoft WebView2로 엽니다. 이런 탭에는 스피커 표시가 없고, 메뉴의 "찾기"가 되지 않습니다(페이지 안에서 Ctrl+F는 됩니다). 모든 서비스를 확인하지는 못했습니다.
- 시크릿 창에서 복사 방지 영상 보기. 보통 창에서도 Windows 11과 지원되는 그래픽 카드가 필요합니다.
- Windows에 돌비 디코더가 없는 PC에서 돌비 오디오(AC-3, E-AC-3) 소리. 사용법의 "돌비 소리"에서 디코더가 있는지 보고 Microsoft Store의 Dolby 앱을 열 수 있습니다. PC 제조사용 앱이라 설치되지 않는 PC가 있을 수 있습니다.
- 웹 페이지가 AAC 소리 파일을 코드로 직접 푸는 일(`decodeAudioData`). 일부 웹 게임과 음악 편집 사이트에서 소리가 안 날 수 있습니다. 보통의 영상과 음악 재생은 됩니다.
- 7.1채널 AAC 소리. Windows의 디코더가 5.1채널까지만 받습니다.
- Google 계정으로 하는 Chrome 동기화
- 금융 사이트 목록에 있는 곳과 로그인한 관공서 화면에서 AI에게 맡기기

## 문의

[Issues](https://github.com/OneJunyoung/J-Browser/issues)에 적어 주세요. 누구나 볼 수 있는 곳이니 개인정보, 비밀번호, 로그인된 화면은 올리지 마세요.

## 라이선스와 소스

- J Browser가 새로 만든 부분: 누구나 무료로 쓸 수 있고, 다시 배포하는 것은 허락하지 않습니다. 자세한 조건은 LICENSE 파일에 있습니다.
- Chromium: `LICENSE.chromium.txt`와 `chrome://credits`. 그 밖의 것: `THIRD_PARTY_NOTICES.txt`.
- 브라우저(`chrome.exe`, `chrome.dll` 등)의 소스는 Chromium `159.0.8154.113`(커밋 `d5259508ce2741a8a95a777bc5322901f84ffbf2`)에 `JBrowser-159.0.8154.113-source.patch`를 적용한 것입니다. 빌드 설정은 `is_official_build`, `proprietary_codecs`, `enable_playready`, `jbrowser_windows_aac`, `enable_platform_ac3_eac3_audio`, `is_component_ffmpeg`가 `true`, `jbrowser_runs_claude`가 `false`, `ffmpeg_branding`이 `"Chrome"`입니다. AI를 연결하는 `jbrowser.exe`는 여기에 들어 있지 않습니다.
- `ffmpeg.dll`은 FFmpeg(LGPL 2.1 이상)입니다. 같은 버전을 직접 고쳐 빌드한 파일로 바꿔 넣을 수 있습니다. 소스는 위 Chromium 버전의 `third_party/ffmpeg`와 소스 패치에 있고, 자세한 내용은 `THIRD_PARTY_NOTICES.txt`에 있습니다.
- J Browser는 Anthropic, OpenAI, xAI, Google, Microsoft가 만들거나 보증한 제품이 아닙니다.
