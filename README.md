# 드럼 악보만 남기기

드럼 악보 PDF에서 **노래 보표를 지우고**, 마디 번호는 드럼 위에·가사는 드럼 아래에 붙여 페이지 수를 줄여 주는 앱입니다.

- 🎵 **웹에서 바로 쓰기:** https://klimbim12.github.io/drum-only/
- ✦ **AI까지 쓰기 (Claude 로그인):** https://claude.ai/artifact/PgRW9ybKVAJBxnhDuL9aWb

## 할 수 있는 것 (v2.0)
- PDF를 올리면 노래 줄·드럼 줄·가사·마디 번호·도돌이표·1·2번 괄호를 자동으로 찾음
- 원본 PDF의 드럼 줄과 가사를 **그대로 잘라 붙여**(벡터) 선명한 PDF로 — 노래 보표와 코드 이름은 빠지고, 가사는 드럼 아래로
- 템포 변화(♩ = 168)·rit.·D.S. 같은 표시는 드럼 위에, 드럼이 쉬는 줄은 'Drums tacet'
- **도돌이표 버전**과 **펼친 버전**(연주 순서대로, 1x/2x 드럼 줄은 회차별)을 한 번에
- ✦ Claude 로그인으로 AI가 한 번 더 확인 (보표 역할·도돌이표·1x/2x) — 키 필요 없음
- 확인 화면에서 보표를 눌러 역할 바꾸기, 도돌이 구간·괄호 직접 고치기
- 줄 간격, 쪽 번호(아래 가운데 / 위 왼쪽 / 없음) 조절 후 PDF 저장
- 예전 지우개 방식(v1.9)은 [v1/](https://klimbim12.github.io/drum-only/v1/) 에 그대로 있음

## 앱으로 쓰기
| | 방법 |
|---|---|
| **맥·윈도우 (추천)** | Claude 데스크톱 앱에서 위 Claude 링크를 열고 **앱으로 설치** → 로그인된 AI까지 되는 데스크톱 앱 |
| **맥 바로가기** | [DrumOnly-Mac.zip](downloads/DrumOnly-Mac.zip) — 크롬/엣지 앱 창으로 Claude 버전을 엶. 처음엔 오른쪽 클릭 → 열기 |
| **윈도우 바로가기** | [DrumOnly-Windows.zip](downloads/DrumOnly-Windows.zip) — `Install.cmd` 실행 → 바탕화면 아이콘 |
| **웹 앱 설치** | 크롬·엣지에서 GitHub 주소를 열고 주소창의 **앱 설치** (AI는 Claude 버전에서) |

파일은 브라우저 안에서만 처리되고, AI를 쓸 때만 악보 일부 이미지가 Claude로 전송됩니다.
