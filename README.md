**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 구조 먼저 그리기 연구실 · 웃음 편 2 · 베리에이션 — 같은 캐릭터, 다른 그림

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- 사이트: https://adminmrobo.github.io/drawing_lab_fun_02/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 구성
| 부 | 페이지 | 내용 |
|---|---|---|
| 목차 | `index.html` | 세 줄 요약, 스타일 지도(군집 실험), 전체 흐름, 고정값 표, 등장인물, 원리와 출처 |
| 1부 | `01_era.html` | 시대 — 그림자 단계, 눈, 정보량, 색보정 (모델 모아) |
| 2부 | `02_line.html` | 선과 지역 — 굵기 비, 칠 방식, 단순화, 배경 효과선 (모델 시아) |
| 3부 | `03_mono.html` | 흑백·선화 — 움직임 선과 러프, 망점·해칭·먹칠, 붓선과 여백, 회색값 (모아·시아·하루) |
| 4부 | `04_proportion.html` | 등신 — 등신 계산, 부위 함께 줄이기, 마스코트, 잔상 (모델 하루) |
| 5부 | `05_expression.html` | 표정·과장 — 무너짐 단계, 한 곳 과장, 선 더하기, 만화 기호 (시아·박사) |
| 6부 | `06_media_outfit.html` | 매체·옷 — 재료, 카메라, 옷 테마와 포스터, 설정 시트 (셋 모두) |
| 7부 | `07_failure_lab.html` | 베리에이션 실패 8종, 특징으로 적기, 나이 신호 |
| 8부 | `practice/index.html` | 실전 연습장 — 베리에이션 작업대, 군집 분류판, 문장 공방, 진단 데스크 |

## 원리와 출처
참고 그림은 저작권이 있는 남의 작품이 대부분이라 페이지에 싣지 않았고, 작품·캐릭터 이름도 적지 않았습니다. 그림마다 바뀐 특징만 여섯 축(시대·선·사실·과장·재료·색)으로 정리했습니다(`build/style_points.py`). 원리 출처: MacQueen(1967) k-평균, Pearson(1901) 주성분, McCloud(1993), Thomas·Johnston(1981), ITU-R BT.601, Rombach 외(2022). 모든 숫자는 설명용 예시값입니다.

## 빌드와 점검
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
작성 방침: `docs/WRITING_POLICY.md` · 그림 요청(Genspark): `docs/image_requests/`(표지 9 + 본문 12 + 실패 8), `docs/image_requests_make/`(비교 14), `docs/image_requests_drill/`(연습 7) · 2차: `docs/image_requests_more/`(본문 13), `docs/image_requests_drill2/`(연습 17) · 페르소나 검사: `docs/persona_review.md`

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다. 캐릭터 그림: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

80년대 셀화, 맑은 유럽 선, 흑백 러프와 수묵 붓선, 2.5등신 SD, 무너진 개그 얼굴, 3D 피규어, 잡지 포스터까지. 하루·시아·모아·박사를 여러 그림체로 즐겁게 바꿔 그리며, 무엇을 바꾸고 무엇을 남겨야 같은 캐릭터로 보이는지 실험으로 익힙니다. 출발점은 참고 그림 70여 장을 정답 없이 비슷한 것끼리 넓게 묶은 **스타일 지도**(k-평균 군집)입니다.

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

The 80s cel style, clean European line, ink brush strokes, 2.5-head-tall SD, collapsed gag faces, 3D figures, and magazine posters. We have fun redrawing Haru, Sia, Moa, and the Doctor in several art styles, learning through experiment what to change and what to keep so they still read as the same character. The starting point is a **style map** (k-means clustering), a loose grouping of about 70 reference images into similar clusters, with no right answer.

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

80 年代赛璐璐、清爽的欧洲线条、黑白草稿与水墨笔触、2.5 头身 SD、崩坏的搞笑表情、3D 手办，直到杂志海报。让小春、西娅、茉雅、博士以多种画风愉快地重新绘制，在实验中学会哪些要改、哪些要保留才能看起来仍是同一个角色。出发点是把约 70 张参考图，不设标准答案，按相似性粗略归类的 **风格地图**（k-均值聚类）。

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

80年代セル画、澄んだヨーロッパ線、白黒のラフと水墨の筆線、2.5頭身SD、崩れたギャグ顔、3Dフィギュア、雑誌ポスターまで。ハル・シア・モア・博士を複数の画風で楽しく描き変えながら、何を変えて何を残せば同じキャラクターに見えるかを実験で身につけます。出発点は参考の絵70枚余りを正解なしに似たものでゆるくまとめた**スタイル地図**（k-平均クラスタリング）です。

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

80-yillar selsi, toza yevropacha chiziq, qora-oq eskiz va suvbo'yoq qalam chizigi, 2.5 boshli SD, buzilgan hazil yuzi, 3D figurka, hatto jurnal posteri. Haru, Sia, Moa va Doktorni turli chizma uslublarida quvnoq chizib, nimani o'zgartirish va nimani saqlash kerakligini, shunda ular bir xil qahramon bo'lib qolishini tajribada o'rganamiz. Boshlang'ich nuqta — 70 dan ortiq havola rasm javobsiz, o'xshashlari bo'yicha keng guruhlangan **uslub xaritasi** (k-o'rtacha klasterlash).

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

80-е целлулоид, чистые европейские линии, чёрно-белый черновик и туш кистью, 2.5 SD, карикатурная мимика, 3D-фигурка, журнальный постер. Рисуя Ха-ру, Сию, Моа и Доктора в разных стилях, весело, вы осваиваете, что менять, а что оставить, чтобы персонаж оставался тем же. Отправная точка — **карта стилей** (кластеризация k-средних): около 70 референсов широко сгруппированы по сходству без «правильных ответов».

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="en"></a>

# Structure-first drawing lab · Gag Part 2 · Variations — same characters, different pictures

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- Site: https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Languages

This series is available in the original Korean and in six translations.

- How to choose: Pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: When you first open a Korean page, if your browser language is supported, it moves you to that language's version. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or similar) to the end of the address to open it in that language right away.
- Translated files are named like `name.language-code.html`.

<!-- i18n:langtable -->
| Languages | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Contents
| Part | Page | Content |
|---|---|---|
| Contents | `index.html` | Three-line summary, style map (cluster experiment), overall flow, fixed-values table, cast, principles and sources |
| Part 1 | `01_era.html` | Era — shadow stages, eyes, amount of detail, color grading (model: Moa) |
| Part 2 | `02_line.html` | Line and region — line-weight ratio, inking method, simplification, background effect lines (model: Sia) |
| Part 3 | `03_mono.html` | Black-and-white and line art — gesture lines and roughs, halftone, hatching and brushing, brush strokes and negative space, gray values (Moa, Sia, Haru) |
| Part 4 | `04_proportion.html` | Proportion — proportion math, shrinking features together, mascot, afterimage (model: Haru) |
| Part 5 | `05_expression.html` | Expression and exaggeration — collapse stages, exaggerating one spot, adding lines, manga symbols (Sia, the Doctor) |
| Part 6 | `06_media_outfit.html` | Medium and outfit — medium, camera, outfit theme and poster, setting sheet (all three) |
| Part 7 | `07_failure_lab.html` | Eight variation failures, describing by traits, age signals |
| Part 8 | `practice/index.html` | Practice desk — variation workbench, cluster sorting board, prompt workshop, diagnosis desk |

## Principles and sources
Most reference images are other people's copyrighted works, so they aren't included on the page, and work and character titles aren't listed either. For each image, only the changed features are summarized on six axes (era, line, realism, exaggeration, medium, color) (`build/style_points.py`). Principle sources: MacQueen (1967) k-means, Pearson (1901) principal components, McCloud (1993), Thomas and Johnston (1981), ITU-R BT.601, Rombach et al. (2022). All numbers are example values for explanation.

## Build and checks
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Writing policy: `docs/WRITING_POLICY.md` · Image requests (Genspark): `docs/image_requests/` (cover 9 + body 12 + failure 8), `docs/image_requests_make/` (comparison 14), `docs/image_requests_drill/` (practice 7) · Second round: `docs/image_requests_more/` (body 13), `docs/image_requests_drill2/` (practice 17) · Persona review: `docs/persona_review.md`

The character names, settings and artwork may not be used without the permission of the copyright holder, Ahn Sangsun. Character art: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="zh"></a>

# 先画结构 研究室 · 搞笑篇 2 · 变体 —— 同一角色，不同的画

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- 网站：https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html
- 作者 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩文原版和6种外语版本。

- 选择方法：在页面最上方的菜单中的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩文页面时，若浏览器语言为受支持的语言，会自动切换到该语言版本。通过译文地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 等即可直接以该语言打开。
- 语言版文件的命名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 构成
| 部 | 页面 | 内容 |
|---|---|---|
| 目录 | `index.html` | 三行摘要、风格地图（聚类实验）、整体脉络、固定值表、登场人物、原理与出处 |
| 第1部 | `01_era.html` | 时代 — 阴影层级、眼睛、信息量、色彩校正（模特 茉雅） |
| 第2部 | `02_line.html` | 线条与地域 — 线宽比、上色方式、简化、背景效果线（模特 西娅） |
| 第3部 | `03_mono.html` | 黑白·线稿 — 动态线与草稿、网点·排线·涂黑、笔触与留白、灰度值（茉雅·西娅·哈鲁） |
| 第4部 | `04_proportion.html` | 身材比例 — 比例计算、部位同缩、吉祥物、残影（模特 哈鲁） |
| 第5部 | `05_expression.html` | 表情·夸张 — 崩坏阶段、单点夸张、加线、漫画符号（西娅·博士） |
| 第6部 | `06_media_outfit.html` | 媒介·服装 — 材质、镜头、服装主题与海报、设定表（三人全员） |
| 第7部 | `07_failure_lab.html` | 变体失败八种、用特征描述、年龄信号 |
| 第8部 | `practice/index.html` | 实战练习场 — 变体工作台、群组分类板、句子工坊、诊断台 |

## 原理与出处
参考图大多为享有版权的他人作品，因此页面中未收录，也未写出作品或角色名。仅将每张图的变化特征按六个轴（时代·线条·写实·夸张·材质·色彩）整理（`build/style_points.py`）。原理出处：MacQueen（1967）k-means、Pearson（1901）主成分、McCloud（1993）、Thomas·Johnston（1981）、ITU-R BT.601、Rombach 等（2022）。所有数字均为说明用示例值。

## 构建与检查
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
写作方针：`docs/WRITING_POLICY.md` · 图片请求（Genspark）：`docs/image_requests/`（封面9 + 正文12 + 失败8）、`docs/image_requests_make/`（对比14）、`docs/image_requests_drill/`（练习7）· 第二批：`docs/image_requests_more/`（正文13）、`docs/image_requests_drill2/`（练习17）· 角色检查：`docs/persona_review.md`

角色名称、设定与图片未经版权所有者安相善的许可不得使用。角色图片：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="ja"></a>

# 構造から描く研究室 · 笑い編2 · バリエーション — 同じキャラクター、違う絵

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- サイト：https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html
- 文 · 安相先（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーで選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスから入った場合は、そのまま開きます。
- アドレスの最後に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## 構成
| 部 | ページ | 内容 |
|---|---|---|
| 目次 | `index.html` | 三行要約、スタイルマップ（群の実験）、全体の流れ、固定値の表、登場人物、原理と出典 |
| 1部 | `01_era.html` | 時代 — 影の段階・目・情報量・色補正（モデル モア） |
| 2部 | `02_line.html` | 線と地域 — 線の太さの比・塗り方・単純化・背景の効果線（モデル シア） |
| 3部 | `03_mono.html` | モノクロ・線画 — 動きの線とラフ・網点・ハッチング・墨塗り・筆線と余白・灰色の値（モア・シア・ハル） |
| 4部 | `04_proportion.html` | 等身 — 等身の計算・部位を一緒に縮める・マスコット・残像（モデル ハル） |
| 5部 | `05_expression.html` | 表情・誇張 — 崩れの段階・一か所の誇張・線の足し算・マンガ記号（シア・博士） |
| 6部 | `06_media_outfit.html` | 媒体・衣装 — 素材・カメラ・衣装テーマとポスター・設定シート（三人とも） |
| 7部 | `07_failure_lab.html` | バリエーション失敗8種、特徴で書く、年齢のサイン |
| 8部 | `practice/index.html` | 実戦演習場 — バリエーション作業台・群分類ボード・文章工房・診断デスク |

## 原理と出典
参考の絵は著作権のある他人の作品がほとんどなので、ページには載せず、作品名・キャラクター名も書いていません。絵ごとに変わった特徴だけを六つの軸（時代・線・写実・誇張・素材・色）で整理しました（`build/style_points.py`）。原理の出典：MacQueen（1967）k平均法、Pearson（1901）主成分、McCloud（1993）、Thomas・Johnston（1981）、ITU-R BT.601、Rombach ら（2022）。すべての数字は説明用の例示値です。

## ビルドと点検
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
作成方針：`docs/WRITING_POLICY.md` · 絵の依頼（Genspark）：`docs/image_requests/`（表紙9＋本文12＋失敗8）、`docs/image_requests_make/`（比較14）、`docs/image_requests_drill/`（練習7） · 2次：`docs/image_requests_more/`（本文13）、`docs/image_requests_drill2/`（練習17） · ペルソナ検査：`docs/persona_review.md`

キャラクターの名前・設定・絵は、著作権者である安相先の許可なく使用できません。キャラクターの絵：[fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)。

---

<a id="uz"></a>

# Avval tuzilma bilan chizish laboratoriyasi · Kulgi qismi 2 · Versiyalar — bir xil qahramon, boshqa rasm

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- Sayt: https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Tillar

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi versiyada mavjud.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi versiyaga oʻtiladi. Tarjima manzili orqali kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Tillar | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilishi
| Boʻlim | Sahifa | Mazmun |
|---|---|---|
| Mundarija | `index.html` | Uch qatorli xulosa, uslub xaritasi (guruhlash tajribasi), umumiy oqim, doimiy qiymatlar jadvali, qahramonlar, prinsiplar va manbalar |
| 1-boʻlim | `01_era.html` | Davr — soya bosqichlari, koʻz, axborot hajmi, rang toʻgʻrilash (Moa modeli) |
| 2-boʻlim | `02_line.html` | Chiziq va mintaqa — chiziq qalinligi nisbati, boʻyash usuli, soddalashtirish, fon effekt chiziqlari (Sia modeli) |
| 3-boʻlim | `03_mono.html` | Qora-oq va chiziqli — harakat chiziqlari va eskiz, nuqtalar, shtrixlar, qora boʻyoq, mu chizigʻi va boʻsh joy, kulrang qiymatlar (Moa, Sia, Haru) |
| 4-boʻlim | `04_proportion.html` | Bosh proporsiyasi — bosh hisobi, qismlarni birga kichraytirish, maskot, iz qoldiruvchi tasvir (Haru modeli) |
| 5-boʻlim | `05_expression.html` | Ifoda va oshirish — buzilish bosqichlari, bir joyni oshirish, chiziq qoʻshish, komiks belgilari (Sia, doktor) |
| 6-boʻlim | `06_media_outfit.html` | Texnika va kiyim — material, kamera, kiyim mavzusi va plakat, sozlamalar varaqasi (uchala model) |
| 7-boʻlim | `07_failure_lab.html` | Versiyalar xatolari — 8 xil xato, xususiyatlar bilan yozish, yosh belgilari |
| 8-boʻlim | `practice/index.html` | Amaliyot maydoni — versiya ish stoli, guruhlar taxtasi, matn ustaxonasi, tashxis stoli |

## Prinsiplar va manbalar
Namuna rasmlarning koʻpi boshqa mualliflarning himoyalangan asarlari boʻlgani uchun sahifaga joylanmagan, asar va qahramon nomlari ham yozilmagan. Har bir rasmda oʻzgargan xususiyatlar olti oʻqda (davr, chiziq, realizm, oshirish, material, rang) jamlangan (`build/style_points.py`). Prinsip manbalari: MacQueen (1967) k-oʻrtacha, Pearson (1901) bosh komponentlar, McCloud (1993), Thomas · Johnston (1981), ITU-R BT.601, Rombach va boshqalar (2022). Barcha raqamlar tushuntirish uchun namunaviy qiymatlar.

## Yigʻish va tekshiruv
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Yozish tamoyili: `docs/WRITING_POLICY.md` · Rasm soʻrovlari (Genspark): `docs/image_requests/` (muqova 9 + asosiy 12 + xato 8), `docs/image_requests_make/` (taqqoslash 14), `docs/image_requests_drill/` (mashq 7) · 2-bosqich: `docs/image_requests_more/` (asosiy 13), `docs/image_requests_drill2/` (mashq 17) · Persona tekshiruvi: `docs/persona_review.md`

Qahramon nomlari, sozlamalari va rasmlari muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas. Qahramon rasmlari: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="ru"></a>

# Лаборатория рисования со структуры · Выпуск 2 про смех · Вариации — тот же персонаж, другая картинка

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- Сайт: https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html
- Автор · Ан Сансун (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Языки

Эта серия доступна на корейском (оригинал) и ещё на 6 языках.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы открыли адрес перевода напрямую, он откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Имена файлов языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Языки | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Состав
| Часть | Страница | Содержание |
|---|---|---|
| Оглавление | `index.html` | Три строки-резюме, карта стилей (эксперимент с кластерами), общий ход, таблица фиксированных черт, действующие лица, принципы и источники |
| Часть 1 | `01_era.html` | Эпоха — ступени теней, глаза, объём информации, цветокоррекция (модель Моа) |
| Часть 2 | `02_line.html` | Линия и зоны — соотношение толщин, способы заливки, упрощение, фоновые линии (модель Сия) |
| Часть 3 | `03_mono.html` | Ч/б и линейный рисунок — линии движения и черновик, растр, штриховка и засечки, мазки кисти, серые значения (Моа, Сия и Хару) |
| Часть 4 | `04_proportion.html` | Пропорции — расчёт головы, сжатие частей, маскот, остаточный образ (модель Хару) |
| Часть 5 | `05_expression.html` | Выражение и преувеличение — ступени «разваливания», одно преувеличенное место, добавление линий, комические знаки (Сия и Доктор) |
| Часть 6 | `06_media_outfit.html` | Медиум и одежда — материал, камера, тема одежды и постера, лист настроек (все три модели) |
| Часть 7 | `07_failure_lab.html` | 8 типов сбоев вариаций, описание признаками, признаки возраста |
| Часть 8 | `practice/index.html` | Практическая мастерская — рабочий стол вариаций, сортировочная доска кластеров, мастерская фраз, диагностический стол |

## Принципы и источники
Опорные картинки в основном защищены авторским правом и принадлежат другим авторам, поэтому на странице они не приводятся, а названия работ и персонажей не указываются. Для каждой картинки отмечены только изменённые признаки по шести осям (эпоха, линия, реализм, преувеличение, материал, цвет) (`build/style_points.py`). Источники принципов: MacQueen (1967) k-средних, Pearson (1901) главных компонент, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach и др. (2022). Все числа — примерные значения для объяснения.

## Сборка и проверка
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Политика написания: `docs/WRITING_POLICY.md` · Запросы картинок (Genspark): `docs/image_requests/` (обложка 9 + основной текст 12 + сбои 8), `docs/image_requests_make/` (сравнения 14), `docs/image_requests_drill/` (упражнения 7) · Вторая партия: `docs/image_requests_more/` (основной текст 13), `docs/image_requests_drill2/` (упражнения 17) · Проверка персон: `docs/persona_review.md`

Имена, настройки и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна. Картинки персонажей: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).

---

<a id="vi"></a>

# Vẽ cấu trúc trước · Phòng thí nghiệm · Phần hài 2 · Biến thể — cùng nhân vật, tranh khác

Phong cách Anime-Cel những năm 80, nét viền châu Âu trong trẻo, nét mực đen trắng và nét cọ thủy mặc, SD 2.5 đầu, mặt hài hước đổ vỡ, figure 3D, và poster tạp chí. Bạn sẽ vẽ lại **Haru, Sia, Moa và Tiến sĩ** bằng nhiều phong cách khác nhau một cách vui vẻ, rồi rút ra điều nào nên đổi và điều nào phải giữ để nhân vật vẫn là một. Điểm xuất phát là **bản đồ phong cách**: hơn 70 ảnh tham khảo được gom theo nhóm tương tự nhau mà không có đáp án đúng sẵn (phân cụm k-means).

- Trang web: https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html
- Tác giả · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: Chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn sẽ được ghi nhớ trong trình duyệt.
- Tự động chuyển: Khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tên file bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên file | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/drawing_lab_fun_02/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc
| Phần | Trang | Nội dung |
|---|---|---|
| Mục lục | `index.html` | Tóm tắt ba dòng, bản đồ phong cách (thí nghiệm gom nhóm), toàn bộ mạch, bảng giá trị cố định, nhân vật, nguyên lý và nguồn |
| Phần 1 | `01_era.html` | Thời đại — bậc bóng đổ, mắt, lượng thông tin, hiệu chỉnh màu (mẫu Moa) |
| Phần 2 | `02_line.html` | Nét và vùng — tỉ lệ độ dày nét, cách tô, đơn giản hóa, nét hiệu ứng nền (mẫu Sia) |
| Phần 3 | `03_mono.html` | Đen trắng và phác thảo — nét chuyển động và phác thảo, chấm lưới, gạch chéo và tô đen, nét bút và khoảng trắng, giá trị xám (Moa, Sia, Haru) |
| Phần 4 | `04_proportion.html` | Tỉ lệ cơ thể — tính tỉ lệ đầu thân, cùng thu nhỏ các bộ phận, mascot, bóng mờ (mẫu Haru) |
| Phần 5 | `05_expression.html` | Biểu cảm và phóng đại — các bậc biến dạng, phóng đại một chỗ, thêm nét, ký hiệu hoạt hình (Sia, Tiến sĩ) |
| Phần 6 | `06_media_outfit.html` | Chất liệu và trang phục — chất liệu, máy ảnh, chủ đề trang phục và áp phích, bảng thiết lập (cả ba mẫu) |
| Phần 7 | `07_failure_lab.html` | 8 kiểu thất bại của biến thể, ghi bằng đặc điểm, dấu hiệu tuổi |
| Phần 8 | `practice/index.html` | Phòng luyện tập — bàn làm biến thể, bảng phân nhóm, xưởng câu lệnh, bàn chẩn đoán |

## Nguyên lý và nguồn
Phần lớn tranh tham khảo là tác phẩm có bản quyền của người khác nên không đưa vào trang, và cũng không ghi tên tác phẩm hay nhân vật. Mỗi tranh chỉ được tóm tắt theo sáu trục đặc điểm đã thay đổi (thời đại, nét, độ thực, phóng đại, chất liệu, màu) (`build/style_points.py`). Nguồn nguyên lý: MacQueen (1967) k-means, Pearson (1901) phân tích thành phần chính, McCloud (1993), Thomas·Johnston (1981), ITU-R BT.601, Rombach và cộng sự (2022). Mọi con số chỉ là giá trị ví dụ để giải thích.

## Biên dịch và kiểm tra
```
python3 build/build.py && python3 build/check_numbers.py && python3 build/make_og.py
python3 -m http.server 8765 &   # 아래 두 점검용
python3 build/check_pages.py && python3 build/check_missions.py
```
Nguyên tắc viết: `docs/WRITING_POLICY.md` · Yêu cầu tranh (Genspark): `docs/image_requests/` (bìa 9 + bài 12 + thất bại 8), `docs/image_requests_make/` (so sánh 14), `docs/image_requests_drill/` (luyện tập 7) · Đợt 2: `docs/image_requests_more/` (bài 13), `docs/image_requests_drill2/` (luyện tập 17) · Kiểm tra nhân vật: `docs/persona_review.md`

Tên, thiết lập và tranh của nhân vật thuộc quyền của tác giả Ahn Sangsun, không được sử dụng khi chưa có sự cho phép. Tranh nhân vật: [fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions).
