# TraitFall 카드 툴

TraitFall Unity 프로젝트의 카드 데이터를 편집하는 도구입니다. 카드 데이터와 게임 코드는 이 저장소에 없고, TraitFall 프로젝트 안의 파일을 직접 읽고 씁니다.

## 브라우저 편집기 (`index.html`)

설치할 것은 없습니다. Chrome 또는 Edge에서만 동작합니다. 선택한 폴더의 파일은 브라우저 안에서만 읽고 쓰며 서버로 보내지 않습니다.

1. 웹 페이지 https://haha090802.github.io/card/ 를 열거나, `index.html`을 내려받아 브라우저로 엽니다.
2. **프로젝트 폴더 열기**를 눌러 TraitFall 프로젝트 폴더(`Assets`가 들어 있는 폴더)를 선택합니다.
3. **카드** 탭에서 카드를, **스테이지별 카드** 탭에서 층마다 지급할 카드를 바꿉니다.
4. 저장(⌘S / Ctrl+S)한 뒤 Unity 창을 다시 클릭하면 반영됩니다.

읽고 쓰는 파일 (프로젝트 폴더 기준):

| 파일 | 용도 |
|---|---|
| `Assets/Resources/CardData.json` | 카드 정의 (읽기·쓰기) |
| `Assets/Editor/CardData/CardTexts.csv` | 4개 언어 이름·설명 (읽기·쓰기) |
| `Assets/Resources/JumpMapStageData.json` | 층별 지급 카드 (읽기·쓰기) |
| `Assets/Resources/UI/Cards/` | 카드 그림 (읽기) |
| `.../JumpMapCardSystem/CardData.cs`, `HChapterContext.cs` | 효과 목록·층 수 (읽기) |
