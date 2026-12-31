# Video review guide

Last updated 31 December 2026. Take care of every point during the lineup.

## Reference shots (pastel)

### Ultra wide shot
![Ultra wide shot](https://mudigundam.github.io/video-review-guide/ref-ultra-wide-v3.jpg)

- Head space: 32% of the frame height
- Presenter scale, head to feet: 22.5% of the frame height
- Feet: 54% down from the top
- Position: Exactly centred on the platform

### Wide shot
![Wide shot](https://mudigundam.github.io/video-review-guide/ref-wide-v3.jpg)

- Head space: 26% of the frame height
- Presenter scale, head to feet: 44% of the frame height
- Feet: 70% down from the top
- Position: Exactly centred on the platform

### Mid shot
![Mid shot](https://mudigundam.github.io/video-review-guide/ref-mid-v3.jpg)

- Head space: 9 to 10% of the frame height
- Presenter scale: Hip up, cut by the bottom of the frame
- Position: Centred

### Drop shadow
![Drop shadow close-up](https://mudigundam.github.io/video-review-guide/shadow-v3.jpg)

There is one drop shadow. Use the same one in ultra wide and wide shots. It is soft and faint, spreads to both sides at foot level and fades out. No dark blob under the shoes, and no missing shadow.
- Layer: a copy of the presenter layer, placed below him and centred at his feet
- Scale: same width as the presenter, height squashed to 8% of his
- Colour: Color Overlay layer style, black, 100%
- Layer opacity: 30%
- Fast Box Blur: radius 20, iterations 41, horizontal and vertical
- Edge: Simple Choker 2.3, Channel Blur alpha 1

### CC
The frames are only to check that the shot looks the same. The CC itself comes from the separate CC file.

## Template correction
Boxes, fonts, spacing and shots must match the template.

### Boxes and text
- Identify the template of every scene. One file can mix pastel, green and others. Never carry one template's fonts or boxes into another.
- Put fractions, equations and free text in the paragraph box. There is no separate equation box. Numbers and fractions use the free text font and effects: Baloo 2 Bold with bevel and drop shadow. Question and answer boxes are different, see the next rule. Keep one size inside a box.
- In a question or answer box, numbers use the same font as the letters. Lato in the pastel template, not Baloo 2. Single space around the numbers. No space inside a mixed number.
- Set the box base to 90% opacity.
- Bring a term with its meaning as a definition box. The heading sits on the top left of the definition, not in its own centred box.
- Use the template's font and size, with text scale at 100%. Include the bevel and drop shadow.
- No faux bold on + − × ÷ or =. In every template.
- Use small arrows only on boxes about half the frame wide or more. Never on a question box. Place them slightly above the centre of the outer stroke.
- Bring text in letter by letter, as in the template. The whole line must not fade or scale up together. Definition text comes in quickly at 40%, then fills to 100% from left to right.
- Keep normal text white. Yellow is only for highlights. On a yellow box, text is black.

### Position and spacing
- Keep the main box at shirt centre. Gap from collar to box = gap from box to frame bottom. Two boxes together count as one group.
- Nothing goes above his head level. Move the whole group down.
- Equal padding on all four sides of every box. The box resizes when its content changes.
- Equal space before and after =. The same for + − ×.
- Centre the numerator over the denominator. The fraction line extends equally on both sides.
- Keep = and other fixed symbols still when numbers change.
- Never cover his face.
- Keep everything below the inner title safe clear for subtitles. The subtitle area starts right at the bottom line of the inner title safe.
- Use the free space. If small objects have room around them, make them bigger, even double.

### Shots
- Match presenter scale, CC and drop shadow to the reference shots on this page. Check all three separately in every ultra wide and wide shot. The shadow is soft and faint, not a dark blob under the shoes.
- Stand him mid centre by default. In wide shots he is exactly in the centre of the platform and stays until the scene ends.

## Content correction
What is said and shown must match the original video.

### Match the original
- Nothing from the original is missing. Title reveals, 2D animations and full-screen scenes. No footage of the original presenter may show.
- Names, wording and units match the new VO. The maths stays the same.
- Keep the original video open beside you. Match its content, order, wording, line breaks, numbers and units. Where the new VO says something different, follow the VO.
- Keep every full-screen transition from the original.
- Use British and Indian spelling. Factorise, colour, centre, even if the original has the American spelling.

### Numbers and fractions
- Stack fractions. One over five, never 1/5 with a slash.

### Voiceover
- Only the new VO is heard. The original narration is muted.
- Check the VO for repeated words, long pauses and stray sounds. Cut them out.

## Presenter and avatar generation
Decide first: a new clip, or a fix in the project file.

### Regenerate the clip
- Never let him look at the wrong side. Regenerate the clip. It is fine if he does not look at the object at all.
- Regenerate when there are two or more cuts within a few seconds. Even if each dissolve is smooth.
- Regenerate if his hand hangs down out of frame, or he turns for no reason.
- Regenerate if the lip-sync or a spoken word is wrong.
- No freeze frames. He must keep moving until the last frame.

### Fix in the project file
- Match posture and eye line before and after a cut. If he looks down before the cut, he cannot be looking straight after it. Match position and colour too.
- Keep his hands and arms in front of side pictures and boards.
- If he looks down at a graphic, it must already be there.
- Check the keying on arms and sleeves. No straight cut edges, halos or missing hands.

## VO sync correction
Every item follows the exact word in the new voiceover.

### Bring and remove
- Animations keep their original speed. Entrances, exits, transitions and highlights. Only the holds between them change to fit the new VO.
- Bring each item only when the VO says it. Start its entrance as he begins the words that name it. In "bottom by four, top by four", the lower × 4 comes on "bottom by four" and the upper × 4 on "top by four".
- Text can pause after a full word, never inside a word.
- Remove a graphic when the VO moves on. Remove the question once its numbers have moved to the equation.

### Highlights
- Highlight only what is being said. If he names only the tops, highlight only the numerators. If he names the whole fraction, use the next rule.
- When he names a whole fraction, highlight its line too. Numerator, denominator and line together.
- Remove a highlight once it is said. It can go off as the next one comes on.
- No accent highlight on headings or lines of text. No white line running around the box.
- Make highlights on pictures clearly visible. A pale tint on a cake is not enough.

### Opacity and ghosting
- Dim what is not being discussed. Dim its + or − too, and its finished result box below. Use one low opacity value throughout. When he goes to the other fraction in the same step, swap the dimming.
- Return everything to full opacity only when the step is finished. For example, when he says "so now what do I have?", not between the two fractions.
- Ghost numbers from where they are to the equation. A copy moves at full opacity from the old place to the new one, as he says the number. The first one stays until the copy lands. Match the path and speed in the original. Do the same from the working to the answer.
- Remove the lower boxes as soon as the ghost lands. Do not leave them for a second or two.
- Keep two fractions in separate boxes until the + comes. Then join them into one box.
- Keep pictures at full opacity.

## Pictures and animation
Images, cakes, number lines and transitions.

### Pictures
- Keep side pictures small and behind him. A cluttered frame means they are too big. No dot grid over the picture.
- Keep hair blackish on every character. No red or blonde hair.
- Slide tables and props up into place. Do not fade them in.

### Cutting
- Show no cut lines before the cut.
- Add a spark or flash with each cut.
- Move the piece away only after he finishes saying it.

### Number lines
- Make number lines wide and centred. 64 to 80% of the frame width. A 0 to 1 line takes 45 to 55%. Use big numbers.
- Box the number on the line as it is spoken. Use a small outline box, different from the yellow highlight.
- Bring fractions under the line one by one with the VO.

### Transitions
- Clear all graphics before the shot changes. Not on the cut.
- Swap items together. The old one leaves as the new one arrives, with no empty gap.
- Use a fade or cross dissolve, not a hard pop. Boxes and text use the template animation, and tables slide up.
- Nothing gets stuck. Look for a line, dash or box left behind.

## Final check before the render
Check the whole video once for each line.
- VO against highlights. Every highlight, word by word.
- Position, padding and spacing. Measure the gaps, do not judge by eye.
- Presenter. Lip-sync, eyes, hands and every cut.
- First and last frame of every scene. Look for black gaps, flicker, jumps and items that vanish.
- Every earlier review comment is fixed. Apply each "global" comment everywhere, not only at the marked time.

## Boxes (pastel)
- Paragraph box, purple: fractions, equations, free text and longer text. Heading centred on the top edge, with small arrows on both sides only if the box is about half the frame wide or more.
- Definition box, purple: heading box directly on the top left edge of the definition box. The definition text shows at 40% first, then fills to 100% from left to right.
- Single line text box, bright blue: a heading, a keyword or one statement.
- Label box, bright blue: the call-out box. A small circle on the object, a line, then the box with the name. Also for an extra value beside an equation.
- Text comes in letter by letter, each letter from 0 to 100% scale with a small bounce: 0.03 s apart in headings, 0.004 s in body text.

![Paragraph box](https://mudigundam.github.io/video-review-guide/box-paragraph.png)
![Definition box](https://mudigundam.github.io/video-review-guide/box-definition.png)
![Single line text box](https://mudigundam.github.io/video-review-guide/box-single.png)
![Label box (call-out)](https://mudigundam.github.io/video-review-guide/box-label.png)

## Fonts and measures

### Text (font, size, tracking)
- Heading and single line text: Lato Black, 60 px, 20
- Label: Lato Black, 60 px, 0
- Definition and paragraph text: Lato Bold, 50 px, 20
- Free text, words: Baloo 2 Bold, 100 px, 0
- Free text, numbers: Baloo 2 Bold, 50 or 75 px, 100


### Maths symbols
- + − × ÷: Times New Roman, no faux bold
- = ≠ ≤ ≥, brackets, set symbols: Mathematical Pi LT Std
- Variables: x, a, b: Bodoni MT Italic
- α β Σ: Times New Roman
- ∅ ± ∞: Cambria Math


### Head space: ultra wide, wide, mid long, mid
- Pastel: 32%, 26%, 10%, 9 to 10%
- Green studio: 39 to 41%, 16 to 18%, 10%, 10%
- Blue studio: 40%, 14 to 16%, 10%, 10%
- Geometry (grey): Not in the guide, 23%, 10%, 10%
- Data science: 28%, 16%, 6%, 6%

Text in boxes: drop shadow 30%, inner shadow 63%, outer glow 54%, bevel size 3, and a 1 px dark blue stroke at 54%.
Free text: drop shadow 30% at distance 3 with no blur, plus a bevel. Flat text means the effect is missing.
For head space, a difference of 1 to 2% is fine.
Other templates. The box, text and animation settings here come from the pastel After Effects template only. For green, blue, geometry and data science, use that template's own file. The timing, spacing and highlight rules apply to all of them.

## These are fine, do not change them
- The presenter not looking at the object he is talking about.
- A highlight that goes off a fraction of a second late.
- Boxes overlapping his body, as long as his face is clear.
- A box close to his face when several boxes are stacked and the face is not covered.
- Graphics crossing the left, right or top title-safe lines, apart from head level.
- Overlaps that last only during a transition.
- A heading that comes when the topic is first named.
- An accent highlight on a whole equation once its last part has appeared.
- Presenter scale that matches the reference shot.
- Red on a wrong value. Red means "this is wrong".
