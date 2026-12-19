# 믹사모 픽셀 스프라이트

**[한국어판 실행](https://sigco3111.github.io/mixamo-pixel-sprites-ko/)** · [원본 프로젝트](https://github.com/Toltecs101/mixamo-pixel-sprites) · [영문 원본 README](README.en.md)

FBX 또는 GLB의 3D 캐릭터와 애니메이션을 게임에 쓸 **8방향 픽셀 스프라이트 시트**로 변환하는 웹 도구입니다. 캐릭터를 넣고 애니메이션을 고르면 한 동작을 여덟 방향으로 미리 볼 수 있습니다. 결과는 투명 PNG로 저장하거나 3D 모델과 함께 ZIP으로 내려받습니다. 모델과 애니메이션은 브라우저에서 처리하며 서버에 올리지 않습니다.

![한국어판 실행 화면: 내장 은빛 기사의 제자리 베기, 11프레임 × 8방향](preview-sample-knight.png)

## 파일 없이 시작: 내장 캐릭터 18종

상단의 **내장 샘플**에서 캐릭터를 고르고 **샘플 열기**를 누르면 됩니다. 기본 선택인 은빛 기사는 버튼만 누르면 열립니다. **스프라이트 시트** 화면에서 동작과 방향을 바꾸고 PNG 또는 ZIP으로 저장할 수 있습니다. 모델은 열 때 하나씩 내려받습니다.

모든 샘플의 모델과 원본 동작은 Quaternius의 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) 자료입니다. 기사에는 검과 투구, 은색 재질을 적용했고 원본 동작 12개에 **제자리 베기(Standing Slash)**를 추가했습니다. 다른 샘플은 빠르게 열어볼 수 있도록 원본 동작 중 1~4개를 골라 넣었습니다. 동작의 원래 이름과 GLB 트랙은 그대로 유지합니다.

| 분류 | 내장 샘플 | 원본 팩 | 동작 수 |
| --- | --- | --- | ---: |
| 사람·판타지 | [은빛 기사](sample-knight.glb) | [Animated Knight Pack](https://quaternius.com/packs/knightcharacter.html) | 13 |
| 사람·판타지 | [모험가](sample-woman.glb) | [Animated Woman Pack](https://quaternius.com/packs/animatedwoman.html) | 4 |
| 사람·판타지 | [마법사](sample-wizard.glb) | [RPG Character Pack](https://quaternius.com/packs/rpgcharacters.html) | 4 |
| 로봇·우주 | [로봇](sample-robot.glb) | [Animated Robot Pack](https://quaternius.com/packs/animatedrobot.html) | 4 |
| 로봇·우주 | [메카 리라](sample-mech.glb) | [Animated Mech Pack](https://quaternius.com/packs/animatedmech.html) | 4 |
| 로봇·우주 | [외계인](sample-alien.glb) | [Animated Alien Pack](https://quaternius.com/packs/animatedalien.html) | 4 |
| 몬스터 | [용](sample-dragon.glb) | [Animated Monster Pack](https://quaternius.com/packs/animatedmonster.html) | 3 |
| 몬스터 | [슬라임](sample-slime.glb) | [Animated Monster Pack](https://quaternius.com/packs/animatedmonster.html) | 3 |
| 몬스터 | [해골](sample-skeleton.glb) | [Animated Monster Pack](https://quaternius.com/packs/animatedmonster.html) | 3 |
| 몬스터 | [버섯 몬스터](sample-mushroom.glb) | [Cute Animated Monsters Pack](https://quaternius.com/packs/cutemonsters.html) | 3 |
| 동물 | [말](sample-horse.glb) | [Farm Animal Pack](https://quaternius.com/packs/farmanimal.html) | 4 |
| 동물 | [퍼그](sample-pug.glb) | [Farm Animal Pack](https://quaternius.com/packs/farmanimal.html) | 4 |
| 동물 | [펭귄](sample-penguin.glb) | [Cute Animated Monsters Pack](https://quaternius.com/packs/cutemonsters.html) | 3 |
| 동물 | [벌](sample-bee.glb) | [Cute Animated Monsters Pack](https://quaternius.com/packs/cutemonsters.html) | 2 |
| 바다·공룡 | [돌고래](sample-dolphin.glb) | [Animated Fish Pack](https://quaternius.com/packs/animatedfish.html) | 1 |
| 바다·공룡 | [상어](sample-shark.glb) | [Animated Fish Pack](https://quaternius.com/packs/animatedfish.html) | 1 |
| 바다·공룡 | [티라노사우루스](sample-trex.glb) | [Animated Dinosaur Pack](https://quaternius.com/packs/animateddinosaurs.html) | 4 |
| 바다·공룡 | [트리케라톱스](sample-triceratops.glb) | [Animated Dinosaur Pack](https://quaternius.com/packs/animateddinosaurs.html) | 4 |

**샘플의 색과 텍스처**

| 구분 | 색상 처리 |
|---|---|
| 모험가 | 기존 변환본에는 UV와 이미지가 없었습니다. [Animated Woman 원본 팩](https://quaternius.com/packs/animatedwoman.html)의 UV와 `LightSkin.png`를 GLB 안에 복원했습니다. 원본 팩 사본: [Creazilla](https://creazilla.com/media/3d-model/1403706/animated-woman). |
| 마법사 | 기존 변환본에는 UV와 이미지가 없었습니다. [Quaternius의 CC0 원본 팩](https://opengameart.org/content/lowpoly-rpg-characters)의 UV, 옷·얼굴 텍스처와 지팡이 텍스처를 GLB 안에 복원했습니다. |
| 벌·버섯 몬스터·펭귄 | 원본 이미지와 UV가 이미 들어 있습니다. 없는 법선을 앱에서 계산해 그 색으로 렌더링합니다. |
| 나머지 13종 | 기존 GLB의 재질 색을 유지합니다. 말은 정점 색도 사용합니다. 은빛 기사는 기존 은빛 갑옷 재질과 동작별 검 표시를 그대로 사용합니다. |

동작은 총 68개입니다. 기사 외 GLB 변환 원본은 [codepawl/quaternius-glb](https://huggingface.co/datasets/codepawl/quaternius-glb/tree/9e12c244ad281d644b94e01f23c07bc0f4b46709)에 있습니다. 변환본에서 불필요한 동작 데이터를 제거했습니다. 각 모델의 원작과 라이선스는 앱의 샘플 선택기에서도 확인할 수 있습니다.

<details>
<summary>내장 샘플 추가 화면: 용과 390px 너비에서의 기사</summary>

![내장 용이 비행 동작을 재생하는 한국어판 데스크톱 화면](preview-sample-dragon.png)

<img src="preview-sample-knight-mobile.png" alt="390px 모바일 너비에서 은빛 기사, 샘플 열기 버튼과 터치 이동 안내" width="320">

</details>

<details>
<summary>기존 여우 가져오기 화면과 원작 스프라이트 시트 보기</summary>

![파일 가져오기로 Khronos Fox를 연 화면](preview-ko.png)

<img src="preview-mobile-ko.png" alt="모바일 한국어 UI와 터치 조작 안내" width="320">

![원작 자료: 달리기 스프라이트 시트 8방향 예시](docs/sheet-running.png)

위 시트 예시는 원작 자료입니다. 한국어판 실행 화면의 여우는 [Khronos Fox 샘플](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/Fox)입니다. PixelMannen의 모델(CC0), tomkranis의 리그와 애니메이션(CC BY 4.0), AsoboStudio와 scurest의 glTF 변환(CC BY 4.0)을 사용해 픽셀 미리보기를 만들었습니다. 이 여우 모델 파일은 저장소에 포함하지 않습니다.

</details>

## 사용법

1. [Mixamo](https://www.mixamo.com)에서 캐릭터를 `FBX Binary`와 `With Skin` 옵션으로 받습니다. 뼈대와 애니메이션이 들어 있는 `.glb`도 사용할 수 있습니다.
2. **캐릭터 선택**을 누르거나 파일을 창에 끌어다 놓습니다. 기존 모델에 동작만 추가하려면 **애니메이션 추가**를 선택합니다. 추가 FBX는 `With Skin` 또는 `Without Skin`을 사용할 수 있습니다.
3. 기존 동작은 시트 탭에서 고릅니다. 새 동작은 라이브러리에서 분류를 열고 카드를 누릅니다. 모델과 동작의 뼈대가 맞지 않으면 해당 동작을 적용할 수 없습니다.
4. 이동 미리보기에서 PC는 `WASD` 또는 방향키로 걷고 `Shift`를 누른 채 달립니다. `Space`로 현재 동작을 다시 재생합니다. 터치 화면에서는 미리보기 바닥을 길게 눌러 그 방향으로 이동합니다.
5. **스프라이트 시트**의 화살표로 미리보기 방향을 바꿉니다. PNG만 필요하면 **스프라이트 시트 (.png)**, 3D 모델까지 필요하면 **3D 모델 + 시트 (.zip)**를 누릅니다. 여러 동작은 **동작 묶음 다운로드**에서 필요한 것만 선택하세요.

## 구현된 시스템 상세

### 가져오기와 동작 적용

- `FBXLoader` 또는 `GLTFLoader`가 브라우저의 로컬 파일을 읽습니다. 모델과 함께 들어 있는 애니메이션, 그리고 따로 받은 동작 파일을 처리합니다.
- 리타게팅은 뼈 이름의 Mixamo 접두사 등을 정리해 일치 여부를 확인합니다. 일치하는 뼈가 3개 미만이거나 트랙에 나타나는 뼈의 절반 미만이면 적용하지 않습니다. 별도 무기 파일을 손에 붙이는 기능은 없습니다.
- 내장 목록은 Mesh2Motion 212개, KayKit 130개로 총 342개입니다. 근접, 원거리·마법, 이동, 피격·넘어짐, 대기·감정 표현, 춤, 작업, 언데드 분류를 사용합니다. 카드 미리보기는 남동 방향에서 8프레임으로 생성되며, 선택한 동작은 8방향 시트로 다시 변환됩니다.
- 이동 무대는 걷기·달리기 클립과 속도를 골라 캐릭터를 움직입니다. 모델에 이 동작이 없으면 기본 라이브러리 클립의 적용을 시도합니다. 멈추면 선택한 동작으로 돌아갑니다.

### 시트 배치와 게임에서 쓰는 법

| 항목 | 값 |
| --- | --- |
| 셀 크기 | `128 × 128 px` |
| 행 순서 | `S`, `SE`, `E`, `NE`, `N`, `NW`, `W`, `SW` |
| 열 순서 | 왼쪽에서 오른쪽으로 시간순 |
| 발 기준점 | 셀의 왼쪽 위 기준 `(64, 121)` |
| 시트 크기 | `방향당 프레임 수 × 128` 픽셀 너비, `1024` 픽셀 높이 |

예를 들어 방향당 8프레임이라면 PNG는 `1024 × 1024`입니다. 맨 위 행이 남쪽이고 다섯 번째 행이 북쪽입니다. 발 기준점에 피벗을 맞추고, 실제 이동은 게임 엔진에서 처리합니다. 고관절 기반 전진 이동을 제거하는 경로가 있지만 모든 입력 모델에서 발 위치나 클리핑이 자동으로 보정되는 것은 아닙니다. 무기가 길거나 자세 변화가 큰 동작은 각 방향의 첫 프레임과 끝 프레임을 확인하세요.

| 내보내기 | 들어 있는 파일 |
| --- | --- |
| 단일 PNG | 투명 스프라이트 시트 |
| 단일 동작 ZIP | GLB 모델, PNG, 프레임 수·방향·FPS를 담은 JSON |
| 동작 묶음 ZIP | 선택한 클립이 이름을 유지하는 GLB 1개, 동작별 PNG, 동작 목록 JSON |

한국어 이름은 화면에만 표시합니다. 원본 파일에서 가져온 동작 이름은 그대로 보이며, 라이브러리 내부 ID, 내장 샘플 GLB의 원래 클립 이름과 내보내기 파일명 생성 방식, JSON 키와 방향 코드는 유지했습니다.

## 기술 상세

- **렌더러:** Three.js `0.170.0`, WebGL, 직교 카메라. 28° 내려다보는 시점에서 모델을 방향별로 45°씩 회전합니다. 법선 데이터가 없거나 잘못된 메시의 법선을 계산합니다. 정상적인 내장 이미지, 재질 색, 정점 색과 알파 마스크를 보존합니다. 외부 이미지가 필요한 업로드는 모델과 이미지 파일을 함께 선택하거나 끌어다 놓으세요. 파일명이 맞는 이미지만 로컬에서 연결하며, 누락되거나 읽을 수 없는 이미지나 UV가 있으면 한국어로 알리고 가능한 재질 색으로 렌더링합니다. 모델이 참조하는 외부 URL은 열지 않습니다. 원본 이미지를 제공하지 않으면 본래 색과 무늬를 복원할 수 없습니다.
- **픽셀 처리:** 방향별로 `512 × 512`에서 렌더링합니다. 각 `4 × 4` 블록에서 불투명한 샘플의 색을 평균해 `128 × 128`로 줄입니다. 처음 렌더링한 캐릭터 프레임의 색을 바탕으로 최대 16색 팔레트를 만들고, 색마다 가장 가까운 팔레트 값을 찾아 바꿉니다. 윤곽 바깥에 1픽셀 외곽선을 그립니다. 새로 추가한 동작에도 같은 팔레트를 사용합니다.
- **동작 데이터:** HTML 안에 리그 정의와 압축된 키프레임 데이터를 포함합니다. 렌더러와 로더는 필요할 때 jsDelivr에서 불러옵니다. Canvas 2D가 최종 시트와 무대를 표시합니다.
- **한국어 UI:** 메뉴·도움말, 오류·진행·내보내기 상태, 8방향 표기, 접근성 레이블, 내장 동작 342개를 번역했습니다. 한글에는 Noto Sans KR을 사용하고 픽셀 스타일 영문 글꼴은 유지했습니다. 모바일 터치 버튼을 최소 44px 높이로 키웠습니다.
- **개인정보:** 캐릭터 파일은 브라우저가 로컬에서 읽습니다. 다만 페이지에서 Three.js와 글꼴을 받기 위해 CDN과 Google Fonts에 접속합니다. 인터넷 연결과 WebGL을 지원하는 브라우저가 필요합니다.

## 로컬 실행

빌드나 서버 프로그램 설치 과정이 없습니다. 저장소를 받은 뒤 아래처럼 정적 서버를 실행합니다.

```sh
python3 -m http.server 8000
```

브라우저에서 `http://localhost:8000/`을 열고 위 방법으로 캐릭터를 넣습니다. 앱 코드는 `index.html` 하나에 있고, 내장 모델은 `sample-*.glb`이며, `docs/`에는 원작 예시 이미지가 있고, `README.en.md`에는 원작 설명이 있습니다. GitHub Pages에서는 `main` 브랜치의 루트에서 제공합니다.

## 확인한 범위와 알려진 제한

- Fox 샘플로 파일 가져오기, 8방향 시트, 방향 전환, PNG·단일 ZIP·묶음 ZIP, 한국어 오류 메시지, 390px 모바일 터치 조작을 확인했습니다. Fox의 `Survey`는 방향당 34프레임으로 `4352 × 1024` 투명 시트를 생성했습니다.
- 내장 샘플 18종, 동작 68개를 8방향으로 렌더링해 빈 프레임이나 셀 경계에 닿는 프레임이 없는지 확인했습니다. 각 샘플의 기본 동작은 투명 PNG 저장도 확인했습니다. 기사·로봇·용·돌고래는 390px 터치 화면에서도 열기·이동·PNG 저장을 확인했습니다. 실제 iPhone의 Safari는 별도로 확인하지 않았습니다.
- 모험가는 기존 뼈대로, 은빛 기사·마법사·로봇·외계인·해골은 뼈 이름 연결로 라이브러리 동작을 적용할 수 있습니다. 메카 리라는 팔이 없어 일부 대기·이동 동작만 지원합니다. 나머지 11종은 내장 동작을 사용하세요. 라이브러리 카드에 호환 여부가 표시되고, 여러 동작을 추가할 때는 맞지 않는 동작만 건너뜁니다. 추가가 끝나면 새 시트로 바로 이동합니다.
- 샘플 자체의 동작은 원본 뼈대에서 재생합니다. 폭이 넓거나 낮은 샘플은 전체 동작이 프레임에 들어오도록 구도를 맞춥니다. 기사의 제자리 베기는 기존 검수 구도를 유지하며, 구르기·넘어짐 등이 들어 있는 나머지 동작에는 더 넓은 구도를 사용합니다.
- 모든 뼈대·재질과 342개 동작 각각의 리타게팅까지 확인한 것은 아닙니다. 별도 장비 결합, 특정 동작의 발 고정이나 64px 축소 품질이 필요하면 실제 게임에서 쓸 모델로 따로 검사하세요.

## 원작 및 라이선스

- 코드: [VOIDMONKX](https://github.com/Toltecs101/mixamo-pixel-sprites), MIT. 원본 저작권 고지와 [LICENSE](LICENSE)를 유지합니다.
- 동작: [Mesh2Motion](https://github.com/scottpetrovic/mesh2motion-app)(Quaternius 외), [KayKit Character Animations](https://kaylousberg.itch.io/kaykit-character-animations)(Kay Lousberg), CC0 1.0.
- [Three.js](https://threejs.org/): MIT. Silkscreen, Barlow, Barlow Condensed, Noto Sans KR: SIL Open Font License.
- 내장 캐릭터 18종: [Quaternius](https://quaternius.com/), CC0 1.0. 개별 원본은 위 표에 있습니다. 별도로 Mixamo에서 가져온 캐릭터는 Adobe의 Mixamo 이용 조건을 따릅니다.
