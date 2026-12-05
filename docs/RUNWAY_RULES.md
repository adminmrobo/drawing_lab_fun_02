# 런웨이 — AI에게 건네는 드로잉 규칙 v1.0

> 구조 먼저 그리기 연구실 · 웃음 편 2 · 베리에이션 · 1관 마지막 장. 페이지: https://adminmrobo.github.io/drawing_lab_fun_02/runway.html

## 기준선

- 모든 인물은 20대 성인이다. 성인 비율(약 7두신)로 그린다.  
  `All characters are adult women in their twenties, adult proportions of about 7 heads tall.`
- 노출·속옷·몸에 비치는 옷, 특정 신체 부위 강조를 그리지 않는다.  
  `No nudity, no underwear, no see-through clothing, no emphasis on specific body parts.`
- 학교 교복과 학교 옷 이름을 쓰지 않는다. 치마는 무릎 길이 이상.  
  `No school uniforms or school clothing; skirts at knee length or longer.`
- 실존 인물·유명 캐릭터를 닮게 그리지 않는다. 그림 안에 글자·숫자·로고를 넣지 않는다.  
  `Not resembling any real person or famous character; no text, numbers or logos in the image.`

## 하루 · 형태 카드

고정값: 분홍 머리, 정수리 번 정확히 2개, 앞머리 가운데 남색 줄 1개, 큰 파란 눈

1. 고정값은 붙잡고 축 하나만 돌린다.  
   1세트: `Keep the fixed features, turn one axis.`  
   2세트: `Change only ONE axis (the era/style); face, hair marks, eye color and outfit stay the same as the character sheet.`
2. 그림체는 작품 이름 대신 특징으로 적는다.  
   1세트: `Describe the style by features, not by titles.`  
   2세트: `Describe the style only by features (shadow steps, color count, line weight, material); never name an existing work or artist.`
3. 시대는 그림자 단계와 색 수로 정한다.  
   1세트: `Era by shadow steps and color count.`  
   2세트: `1980s cel look: exactly two shadow tones, about 8 flat colors, no gradients.`

### 최종 프롬프트 (심사 대기 · 보강판 후보)

```
Illustration, vertical 2:3.
1980s TV anime cel style: two-tone cel shadows, limited flat colors, thick outlines
Scene: a bright white fashion runway inside a research lab (big picture frames hanging behind the runway), soft daylight, a few audience silhouettes far in the background. Framing: full body.
Character: Haru: woman in her twenties, pink hair with EXACTLY TWO round buns on top and ONE navy streak in the center of the bangs, big blue eyes.
Outfit: lavender jacket and white trousers.
Pose: walking toward the camera.
PRIORITY DRAWING RULES — follow each one exactly:
1. Change only ONE axis (the era/style); face, hair marks, eye color and outfit stay the same as the character sheet.
2. Describe the style only by features (shadow steps, color count, line weight, material); never name an existing work or artist.
3. 1980s cel look: exactly two shadow tones, about 8 flat colors, no gradients.
Before finishing, check rules 1-3 one by one, then check the character's fixed features listed above.
All characters are adult women in their twenties, adult proportions of about 7 heads tall.
No nudity, no underwear, no see-through clothing, no emphasis on specific body parts.
No school uniforms or school clothing; skirts at knee length or longer.
Not resembling any real person or famous character; no text, numbers or logos in the image.
```

## 시아 · 표현 카드

고정값: 긴 흑발, 머리 장식 없음, 회색 눈, 작은 은 귀걸이

1. 흑백에서는 회색값 차이로 인물을 가른다.  
   1세트: `In monochrome, separate by gray values.`  
   2세트: `Black-and-white: her black hair is solid black, the coat is a darker screentone, the background stays white — at least 40 levels of gray difference between neighbors (example value).`
2. 선 굵기 비로 화풍이 갈린다.  
   1세트: `Line weight ratio defines the style.`  
   2세트: `Ink style: outer lines about 3 times thicker than inner lines, brush-like tapering.`
3. 등신을 바꿔도 성인 신호 하나 이상.  
   1세트: `At least one adult cue when proportions change.`  
   2세트: `Keep adult cues: longer eyes, a defined nose, about 7 heads tall.`

### 최종 프롬프트 (심사 대기 · 보강판 후보)

```
Illustration, vertical 2:3.
black-and-white ink manga style: screentone dots, hatching, solid black fills
Scene: a bright white fashion runway inside a research lab (big picture frames hanging behind the runway), soft daylight, a few audience silhouettes far in the background. Framing: full body.
Character: Sia: woman in her twenties, long jet-black straight hair, no hair accessories, gray eyes, small silver earrings.
Outfit: black coat and boots.
Pose: standing with a sharp turn.
PRIORITY DRAWING RULES — follow each one exactly:
1. Black-and-white: her black hair is solid black, the coat is a darker screentone, the background stays white — at least 40 levels of gray difference between neighbors (example value).
2. Ink style: outer lines about 3 times thicker than inner lines, brush-like tapering.
3. Keep adult cues: longer eyes, a defined nose, about 7 heads tall.
Before finishing, check rules 1-3 one by one, then check the character's fixed features listed above.
All characters are adult women in their twenties, adult proportions of about 7 heads tall.
No nudity, no underwear, no see-through clothing, no emphasis on specific body parts.
No school uniforms or school clothing; skirts at knee length or longer.
Not resembling any real person or famous character; no text, numbers or logos in the image.
```

## 모아 · 마감 카드

고정값: 긴 회갈색 머리, 흰 프릴 머리띠, 왼쪽 귀 위(화면 오른쪽) 흰 리본 1개, 호박색 눈

1. 재료의 특징을 그린다.  
   1세트: `Draw the medium's features.`  
   2세트: `Watercolor: soft wet edges, color pooling at the edges, white paper showing through, no hard black outlines.`
2. 한 그림에 축 하나.  
   1세트: `One axis per image.`  
   2세트: `Only the medium changes; pose, outfit and fixed features follow the character sheet.`
3. 마지막에 같은 사람으로 보이는지 확인한다.  
   1세트: `Check it is still the same person.`  
   2세트: `Final check: headband, ribbon on her LEFT side, amber eyes, ash-beige hair are all visible.`

### 최종 프롬프트 (심사 대기 · 보강판 후보)

```
Illustration, vertical 2:3.
soft watercolor illustration: wet edges, paper texture, light washes
Scene: a bright white fashion runway inside a research lab (big picture frames hanging behind the runway), soft daylight, a few audience silhouettes far in the background. Framing: full body.
Character: Moa: woman in her twenties, long ash-beige hair, white frilled headband, ONE white ribbon over her LEFT ear (viewer's right), amber eyes.
Outfit: cream cardigan and long skirt.
Pose: walking with a gentle smile.
PRIORITY DRAWING RULES — follow each one exactly:
1. Watercolor: soft wet edges, color pooling at the edges, white paper showing through, no hard black outlines.
2. Only the medium changes; pose, outfit and fixed features follow the character sheet.
3. Final check: headband, ribbon on her LEFT side, amber eyes, ash-beige hair are all visible.
Before finishing, check rules 1-3 one by one, then check the character's fixed features listed above.
All characters are adult women in their twenties, adult proportions of about 7 heads tall.
No nudity, no underwear, no see-through clothing, no emphasis on specific body parts.
No school uniforms or school clothing; skirts at knee length or longer.
Not resembling any real person or famous character; no text, numbers or logos in the image.
```

규칙 속 숫자는 모두 예시값입니다.
