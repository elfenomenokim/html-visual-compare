<div align="center">

<img src="https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/logo.svg" width="96" height="96" alt="html-visual-compare 로고: 기준, 후보, 표시된 차이">

# html-visual-compare

**시안대로 만들었나? 화면 폭마다 점수를 매기고 달라진 곳에 상자를 칩니다.**

[English](https://github.com/elfenomenokim/html-visual-compare/blob/main/README.md) · [설치](#설치) · [처음 써 보기](#처음-써-보기) · [자세한 설명](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/ko/reference.md)

[![PyPI](https://img.shields.io/pypi/v/html-visual-compare)](https://pypi.org/project/html-visual-compare/) [![tests](https://github.com/elfenomenokim/html-visual-compare/actions/workflows/tests.yml/badge.svg)](https://github.com/elfenomenokim/html-visual-compare/actions/workflows/tests.yml) [![라이선스](https://img.shields.io/github/license/elfenomenokim/html-visual-compare)](https://github.com/elfenomenokim/html-visual-compare/blob/main/LICENSE)

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/hero.ko.png" width="820" alt="기준 화면, 만든 화면, 바뀐 곳을 노란 상자로 표시한 화면. 1440px 닮은 정도 98.74">
</p>

CSS를 고쳤거나 시안대로 화면을 만들고, 탭 두 개를 번갈아 눈으로 비교할 때 씁니다. 두 페이지를 브라우저로 찍어 얼마나 닮았는지 0~100점으로 매기고 달라진 곳을 표시합니다.

이런 걸 확인합니다.

- 디자인 시안대로 만들었나?
- 코드를 고쳤더니 화면이 바뀐 곳이 있나?
- 다시 만든 페이지가 원래 사이트와 같은가?

## 다른 점

- **배치 점수와 모양 점수를 따로 보여 줍니다.** 카드 위치가 바뀐 것인지 글꼴이 바뀐 것인지 가려 볼 수 있습니다. 대표 점수(닮은 정도, `likeness`)는 둘의 평균입니다.
- **어디가 바뀌었는지 짚어 줍니다.** 상자마다 내 페이지 요소의 CSS 선택자가 붙습니다.
- **기준 화면을 미리 등록하지 않아도 됩니다.** 주소나 파일 두 개면 됩니다. PNG로 뽑은 시안도 기준이 됩니다(아래 4번).
- **보고서 하나로 훑어봅니다.** `report.html`에 1440, 768, 390px 화면마다 기준, 내 것, 차이가 나란히 있습니다. 같은 폴더의 이미지를 불러오므로 보낼 때는 폴더째 보내세요.

이미 CI에서 화면 회귀 시험을 돌린다면 [Playwright 스크린샷 검증이나 BackstopJS](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/ko/reference.md#다른-도구와-비교)가 더 맞습니다.

## 설치

먼저 [uv](https://docs.astral.sh/uv/getting-started/installation/)를 설치하세요. 파이썬(3.9 이상)이 없으면 uv가 받아 옵니다.

```sh
uv tool install html-visual-compare --with-executables-from playwright
playwright install chromium
```

Google Chrome이나 Chromium이 이미 있으면 둘째 줄은 건너뛰어도 됩니다. 설치 뒤 명령을 못 찾으면 `uv tool update-shell`을 실행하고 터미널을 새로 여세요.

## 처음 써 보기

**1. 위 명령으로 설치합니다.**

**2. 예제 페이지 두 개를 받습니다.** 윈도우 PowerShell에서는 `curl.exe`라고 쓰세요.

```sh
curl -sSO https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/demo/a.html
curl -sSO https://raw.githubusercontent.com/elfenomenokim/html-visual-compare/main/docs/demo/b.html
```

**3. 비교합니다.**

```sh
html-visual-compare --reference a.html --candidate-html b.html --output-dir out
```

그림처럼 1440px에서 98.74, 768px에서 97.75, 390px에서 95.99가 나옵니다(글꼴이 다르면 조금 다를 수 있습니다). 이 점수는 함께 출력되는 `layout_similarity`(배치)와 `image_similarity`(모양)의 평균입니다. `out/report.html`을 열어 보세요.

작은 글자나 색 변화는 점수를 조금만 낮추니, 상자를 함께 보세요.

**4. 내 페이지를 비교합니다.** 아래는 기준이 웹 주소, 내 것이 파일인 경우입니다. 내 것도 주소라면 `--candidate-html` 대신 `--candidate`를 쓰세요.

```sh
html-visual-compare --reference https://example.com --candidate-html ./page.html --output-dir out
```

기준이 PNG 시안이면 `shots` 폴더에 `1440.png`로 저장하고 `--reference` 대신 `--reference-images`를 씁니다.

```sh
html-visual-compare --reference-images shots --candidate-html ./page.html --output-dir out --widths 1440
```

코딩 에이전트를 쓴다면 이렇게 시키세요. "https://github.com/elfenomenokim/html-visual-compare/blob/main/AGENTS.md 를 따라 내 페이지를 시안과 비교해 줘."

## 알아 둘 것

- **주소를 새로 열어 찍습니다.** 클릭, 마우스 올리기, 로그인은 하지 않습니다.
- **같은 컴퓨터에서 비교하세요.** 글꼴이 다르면 같은 HTML도 픽셀이 달라집니다.
- **점수는 합격, 불합격이 아닙니다.** 점수가 낮아도 명령은 성공으로 끝나니, 합격선은 출력된 JSON의 `likeness`를 읽어 직접 정하세요.
- **점수만 보지 말고 상자를 보세요.** 같은 페이지를 두 번 찍어도 99점대가 나올 수 있습니다.
- **맥에서 직접 써 봤습니다.** 리눅스와 윈도우는 자동 시험에서 예제 페이지를 돌립니다.

[전체 옵션, 파이썬 라이브러리, 결과 파일, 한계](https://github.com/elfenomenokim/html-visual-compare/blob/main/docs/ko/reference.md) · [바뀐 점](https://github.com/elfenomenokim/html-visual-compare/blob/main/CHANGELOG.md) · [기여](https://github.com/elfenomenokim/html-visual-compare/blob/main/CONTRIBUTING.md)

---

눈으로 놓친 변화를 잡아 줬다면 별 하나 눌러 주세요. 다른 사람이 찾기 쉬워집니다. 점수가 이상하면 [이슈](https://github.com/elfenomenokim/html-visual-compare/issues)로 알려 주세요.

[MIT](https://github.com/elfenomenokim/html-visual-compare/blob/main/LICENSE)
