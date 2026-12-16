# 플레이어블 월드 · 한국어 카탈로그

[카탈로그 열기](https://sigco3111.github.io/video-to-game-ko/) · [원작 카탈로그](https://fal-video-to-game.vercel.app/) · [원작 제작 스킬](https://github.com/lovisdotio/video-to-game/tree/main/skills/video-to-game)

생성 영상 한 편은 어떤 브라우저 게임이 될 수 있을까요? Lovis Odin의 **Playable Worlds**에 실린 WebGL 미니게임 31편을 한국어로 둘러보는 카탈로그입니다. 왼쪽에는 생성 영상, 오른쪽에는 실제로 조작할 수 있는 결과물을 두었습니다. 같은 카드에서 영상 프롬프트와 모델 정보를 읽고, 원작 게임에 쓰인 3D 모델과 이미지도 살펴볼 수 있습니다.

원작의 매력은 영상과 게임을 한자리에서 비교할 수 있다는 데 있습니다. 한국어판은 이 비교 방식을 유지하면서 제목·설명·조작법·제작 과정에 대한 언어 장벽을 낮추기 위해 만들었습니다. **게임 자체는 번역하거나 미러링하지 않았습니다.** 플레이와 에셋 재생은 원작 서버에 연결되며, 게임 안의 텍스트는 원본 언어 그대로입니다.

## PC에서 본 실제 화면

### 첫 화면과 원작 스킬 안내

![플레이어블 월드 첫 화면, 원작 스킬 카드와 제작 과정](catalog-preview.jpg)

### 원작 영상과 플레이 화면 나란히 보기

![종이 달 계단, 왼쪽 원본 영상과 오른쪽 실제 WebGL 플레이](catalog-play.jpg)

### 게임에 쓰인 생성 자료

![종이 달 계단의 회전 가능한 3D 모델 미리보기와 이미지 에셋](catalog-assets.jpg)

## 둘러보는 방법

1. [게임 목록](https://sigco3111.github.io/video-to-game-ko/#games)에서 한글·영어 제목, 설명, 조작 키 또는 모델 이름을 검색합니다. 탐험·비행/주행·퍼즐·협동 분류를 검색과 함께 쓸 수 있습니다.
2. 카드 왼쪽에서 생성 영상을 봅니다. 오른쪽 **플레이**를 누르면 게임이 카드 안에서 열립니다. 게임에 따라 화면을 한 번 클릭하거나 시작 키를 추가로 눌러야 합니다. **게임 닫기**로 돌아오거나, **전체 화면**으로 원작 게임을 새 탭에 열 수 있습니다.
3. 카드 아래에서 조작 키와 에셋 개수, fal 모델별 호출 횟수를 확인합니다. 모델 이름을 누르면 fal 모델 페이지로 이동합니다.
4. **생성 에셋과 프롬프트 보기**를 열면 모델에 보낸 전체 영상 프롬프트를 한국어와 원문으로 볼 수 있습니다. Claude에게 준 제작 지시, 원본 생성 영상, GLB, 이미지, 음악과 효과음도 여기서 확인합니다.
5. GLB 카드의 **회전 미리보기**로 모델을 돌려 봅니다. 이미지와 GLB, 오디오에는 원본 링크도 있습니다.

키보드 중심 게임이 많습니다. 지원되는 게임패드·협동 조작은 해당 게임의 카드에서 확인하세요. 좁은 화면에서는 영상과 게임이 세로로 배치되며, 모바일 레이아웃과 개별 게임의 터치 지원은 별개입니다.

## 원작은 어떻게 만들었나요?

- **영상:** fal의 MiniMax H3 Max와 Seedance 2.5로 쇼트 게임플레이 영상을 생성합니다. 원작 카탈로그의 게임별 모델 표기 기준으로 H3 Max가 30편, Seedance 2.5가 1편입니다.
- **분석·에셋:** 영상의 주요 프레임에서 카메라, 색, 조명, 재질, 핵심 조작을 파악합니다. 그 프레임을 참고해 fal에서 이미지, 3D 모델, 음악과 효과음을 만듭니다.
- **구현:** 원작 소개에 따르면 Claude가 일반 JavaScript와 Three.js를 사용해 31개의 독립 WebGL 게임을 작성했습니다. 이 소개는 각 게임에 별도의 게임 엔진이나 물리·UI 라이브러리, 템플릿을 넣지 않았다는 설명입니다. 공개 제작 스킬에는 다른 프로젝트에서 시작점으로 쓸 수 있는 템플릿이 들어 있습니다.
- **검증:** 실제 브라우저에서 조작하고 플레이를 녹화합니다. 원본 영상과 게임의 같은 시점을 나란히 비교해 달라진 점을 점검합니다.

상단의 [Video to Game 스킬](https://github.com/lovisdotio/video-to-game/tree/main/skills/video-to-game)은 Claude Code, Codex 등에서 이 제작 방식을 활용하기 위한 원작자의 지시서입니다. 영상 분석 도구, fal 생성 기록, Three.js 템플릿, 플레이 녹화와 영상 비교 도구가 포함되어 있습니다. 카탈로그는 이 스킬을 설치하거나 실행하지 않습니다.

## 구현된 시스템 상세

| 시스템 | 화면에서 하는 일 | 동작 방식 |
|---|---|---|
| 카드와 원작 순서 | 01~31의 고정 번호, 한국어/영어 제목, 영상 모델, 장르, 설명, 조작법 | 카드를 정적 HTML로 제공하고 원작의 게임 ID·순서를 유지합니다. 분류는 한국어판의 탐색 기준입니다. |
| 검색·분류 | 검색과 분류를 동시에 적용하고, 맞는 카드 수를 표시 | 검색어와 카드 텍스트를 NFKC로 정규화합니다. 여러 단어를 입력하면 모두 포함한 카드만 남깁니다. 검색할 때 분류나 번호는 바뀌지 않습니다. |
| 원본 영상 | 카드 왼쪽에서 음소거 반복 재생 | `IntersectionObserver`가 화면 주변 240px에 가까운 영상부터 원작 URL을 연결합니다. 영역을 벗어나거나 탭을 숨기면 일시 멈춥니다. |
| 카드 내 플레이 | 다른 창을 열지 않고 원작 게임 플레이 | 클릭하기 전에는 게임을 불러오지 않습니다. 클릭하면 원작 게임을 `iframe`으로 열고 키보드 포커스를 넘깁니다. 동시에 한 게임만 실행합니다. 게임을 닫거나, 다른 게임을 열거나, 다른 탭으로 이동하면 실행 중인 프레임을 내립니다. |
| 자료 패널 | 카드별 영상 프롬프트, Claude 작업 지시, 영상/GLB/이미지/오디오 목록 | 패널을 열 때 목록을 그리며, 한 번에 한 게임의 패널만 펼칩니다. 목록에서 원본 파일을 직접 열 수 있고, 패널을 닫으면 미리보기와 재생을 정리합니다. |
| 3D·오디오 | GLB를 드래그해서 돌리고, 소리 파일을 골라 듣기 | 모델 뷰어 코드는 첫 미리보기 요청에만, GLB는 해당 미리보기를 눌렀을 때만 가져옵니다. 패널 안에서 모델 미리보기는 한 번에 하나, 오디오나 소리 있는 영상도 한 번에 하나만 재생합니다. |

원작 공개 카탈로그의 데이터를 기준으로 **입력 영상 31편, 이미지 594개, GLB 194개, 오디오 290개**를 연결했습니다. 조회 방법이나 등장하는 파일 수가 원작 업데이트에 따라 달라질 수 있습니다.

## 기술 상세

### 구성과 데이터

```text
index.html               한국어 카탈로그 UI, 스타일, 게임별 메타데이터와 동작
catalog-preview.jpg      현재 카탈로그 첫 화면의 PC 캡처
catalog-play.jpg         원본 영상과 게임을 나란히 실행한 PC 캡처
catalog-assets.jpg       GLB 미리보기와 이미지 목록의 PC 캡처
README.md                이 한국어 사용·구현 문서
README.en.md             원작 저장소의 영문 README
LICENSE                  원작 MIT 라이선스
prompts/, gallery/       포크에 보존된 원작 프롬프트와 예제 코드·문서
skills/video-to-game/    포크에 보존된 원작 제작 스킬
examples/, tests/        포크에 보존된 원작 시나리오와 저장소 검사
```

- **HTML·CSS·JavaScript:** 카탈로그에는 번들러, 프런트엔드 프레임워크, 데이터베이스 또는 백엔드가 없습니다. 서버가 없는 GitHub Pages에서 바로 제공됩니다. 제목과 조작 안내, 원작 새 탭 링크는 HTML에 있어 스크립트 없이도 읽을 수 있습니다. CSS Grid가 넓은 화면의 2열 비교를 만들고, 폭 860px 이하에서는 두 칸을 세로로 쌓습니다.
- **메타데이터:** 원작 공개 카탈로그의 게임별 ID와 공개 텍스트·에셋 경로를 반영했습니다. 제목·조작법·모델 링크·양쪽 프롬프트는 HTML에, 에셋 경로와 GLB 크기는 카드별 `application/json` 블록에 있습니다. 원작 사이트의 HTML/CSS를 복사하지 않았습니다. 원작의 게임 생성 기록 중 카탈로그가 표시하지 않는 내부 필드를 별도로 싣지 않았습니다.
- **원격 미디어:** 원본 영상은 `<video>`, 플레이는 `<iframe>`, 오디오는 `<audio>`로 원작 서버에서 열립니다. 일반 미리보기는 음소거이고 오디오는 기본 자동 재생하지 않습니다. 이미지는 브라우저의 지연 로드를 사용합니다. `@google/model-viewer` 4.1.0은 GLB 회전 보기에만 사용하며, 뷰어가 없어도 원본 GLB 링크가 남습니다. 게임 쪽 Three.js와 이 카탈로그의 미리보기 코드는 별개입니다.
- **한글 글꼴과 키보드:** 카탈로그 문자만 포함한 Noto Sans KR WOFF2를 문서에 내장해 별도 폰트 서버 없이 표시합니다. 검색 결과는 `aria-live`, 분류 선택은 `aria-pressed`, 접는 패널은 `<details>`로 제공합니다. `iframe`과 주요 미디어에는 접근 가능한 이름을 붙였습니다.

### 로컬 실행

```bash
git clone https://github.com/sigco3111/video-to-game-ko.git
cd video-to-game-ko
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000/`을 엽니다. 카탈로그를 띄우는 데 키나 계정은 필요하지 않습니다. 영상·게임·에셋 감상은 인터넷 연결이 필요합니다. 저장소 자체는 `python3 tests/check_repo.py`로 검사할 수 있습니다.

## 게임 목록

| 번호 | 게임 | 분류 | 영상 모델 | 플레이 |
|---:|---|---|---|---|
| 1 | 종이 달 계단 (Paper Moon Stairs) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A02_PAPER-MOON-STAIRS/index.html) |
| 2 | 스카이훅 구조대 (Skyhook Rescue) | 협동 | Seedance 2.5 | [원작에서 플레이](https://fal-video-to-game.vercel.app/D01_SKYHOOK-RESCUE_coop2/index.html) |
| 3 | 녹 위에 피는 꽃 (Rust Bloom) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A05_RUST-BLOOM/index.html) |
| 4 | 비눗방울 여행 (Bubble Balloon) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/B10_BUBBLE-BALLOON/index.html) |
| 5 | 유리 온실 (Glass Greenhouse) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/B03_GLASS-GREENHOUSE/index.html) |
| 6 | 별빛 기차 (Starlight Train) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/B04_STARLIGHT-TRAIN/index.html) |
| 7 | 종이 용 (Paper Dragon) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/B06_PAPER-DRAGON/index.html) |
| 8 | 오로라 돛단배 (Aurora Skiff) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/B08_AURORA-SKIFF/index.html) |
| 9 | 하늘 나그네 (Skyfarer) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/O2_3D_SKYFARER/index.html) |
| 10 | 가을 바람 (Autumn Wind) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A10_AUTUMN-WIND/index.html) |
| 11 | 하늘 도서관 (Sky Library) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A06_SKY-LIBRARY/index.html) |
| 12 | 연 타는 아이 (Kite Rider) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S16_KITE-RIDER/index.html) |
| 13 | 안개 양치기 (Fog Shepherd) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A07_FOG-SHEPHERD/index.html) |
| 14 | 종탑 (Bell Tower) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A14_BELL-TOWER/index.html) |
| 15 | 사막 파도타기 (Dune Surfer) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S11_DUNE-SURFER/index.html) |
| 16 | 해바라기 들판 (Sunflower Silhouette) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A15_SUNFLOWER-SILHOUETTE/index.html) |
| 17 | 우주 잔디깎이 (Space Mower) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S28_SPACE-MOWER/index.html) |
| 18 | 기찻길 화가 (Train Painter) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S22_TRAIN-PAINTER/index.html) |
| 19 | 스노우 글로브 (Snow Globe) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A12_SNOW-GLOBE/index.html) |
| 20 | 킨츠기 산 (Kintsugi Mountain) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A01_KINTSUGI-MOUNTAIN/index.html) |
| 21 | 잔불의 길 (Ember Path) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A13_EMBER-PATH/index.html) |
| 22 | 먹물 여우 (Ink Fox) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S08_INK-FOX/index.html) |
| 23 | 폭풍 서핑 (Storm Surfer) | 비행·주행 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S30_STORM-SURFER/index.html) |
| 24 | 물결의 항해 (Tidebound) | 협동 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/H01_TIDEBOUND_coop2/index.html) |
| 25 | 태엽 도둑들 (Clockwork Heist) | 협동 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/H02_CLOCKWORK-HEIST_4p/index.html) |
| 26 | 스테인드글라스 (Stained Glass) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A03_STAINED-GLASS/index.html) |
| 27 | 고래의 노래 (Whale Song) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A09_WHALE-SONG/index.html) |
| 28 | 모래시계 (Hourglass) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A08_HOURGLASS/index.html) |
| 29 | 거울 바다 (Mirror Sea) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/A04_MIRROR-SEA/index.html) |
| 30 | 심해의 빛 (Deep Lights) | 탐험 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S12_DEEP-LIGHTS/index.html) |
| 31 | 구름 양치기 (Cloud Shepherd) | 퍼즐 | H3 Max | [원작에서 플레이](https://fal-video-to-game.vercel.app/S17_CLOUD-SHEPHERD/index.html) |

## 확인 범위

- **카탈로그:** 원작과 번호, 제목, 게임·영상 경로, 조작 안내, 영상 모델, 프롬프트, 모델 목록, 이미지·GLB·오디오 목록을 31편 전체 대조했습니다.
- **브라우저:** PC Chromium에서 한국어 렌더링, 제목 검색과 협동 필터, 샘플 영상 재생, 종이 달 계단의 카드 내 키보드 플레이, 프롬프트 패널, 샘플 GLB·오디오를 확인했습니다. 폭 320px와 390px에서 가로 넘침과 카드 배치도 점검했습니다.
- **미검증:** 모든 게임의 엔딩·멀티플레이·게임패드 및 실제 모바일 기기에서의 실행, 개별 에셋 전체의 재생은 검증 범위에 포함되지 않습니다. 원작 서버 변경이나 임베드 정책 변경의 영향을 받을 수 있습니다.

## 원작과 라이선스

- 게임과 카탈로그 원작: **Lovis Odin**, [Playable Worlds](https://fal-video-to-game.vercel.app/) · [원작 GitHub](https://github.com/lovisdotio/video-to-game). 영상과 에셋 생성: [fal](https://fal.ai/). 게임 제작 기술과 스킬 소개는 원작 공개 자료를 바탕으로 정리했습니다.
- 이 프로젝트는 비공식 한국어 카탈로그입니다. 포크의 원작 코드에는 [MIT 라이선스](LICENSE)가 유지되며, [원본 README](README.en.md)를 보존합니다. 새 카탈로그가 원작 영상·모델·이미지·오디오 파일을 따로 저장하거나 배포하지는 않습니다.
- 내장 Noto Sans KR의 라이선스는 SIL Open Font License 1.1입니다. 고지와 라이선스 본문은 `index.html`에 포함되어 있습니다.
