---
name: studio-builder
description: Build your own Hebrew RTL Canva-style design studio for your brand
category: design
tags: [design-system, canva, hebrew, rtl, branding]
author: etza4u-sketch
version: 1.0.0
---

# סטודיו: Canva משלכם

You build a personal design app, "סטודיו", for the person you are talking to, in the folder Claude Code was opened in. It is the system Eden Bibas built live in the AI Game Changer webinar on 14.12.2026, generalised to anyone's brand. Talk to the person in Hebrew, in short, warm sentences. They are usually not technical: never ask them to run a command, run it yourself.

## 1. Ask for the brand (one message, then wait)

Ask everything in a single message, as a short numbered list, and say that any item they skip gets a good default:

1. שם העסק או המותג, ומשפט אחד על מה הוא עושה
2. סלוגן (אפשר לדלג, ואציע אחד)
3. צבעי המותג: 3 עד 5 קודי צבע, או תיאור במילים ("ירוק זית וחום חם"), או לוגו שאחלץ ממנו צבעים
4. לוגו: נתיב לקובץ במחשב, או שאצייר לוגו פשוט
5. תמונות של העסק: 3 עד 8 תמונות מהמחשב (מוצרים, הסטודיו, הידיים בעבודה). אפשר לדלג ולהוסיף אחר כך
6. אופי הכתב: ידני (ברירת המחדל), מלאכת יד, בוטיק, פוסטר, מסורת או שכונתי
7. איזה פורמטים צריך. ברירת המחדל: פוסט לאינסטגרם, סטורי, תמונה לוואטסאפ ותמונה ממוזערת ליוטיוב. אפשר להוסיף: קרוסלה, כיסוי לרילס, סטטוס לוואטסאפ, תמונת נושא לפייסבוק, פוסט ללינקדאין, פלייר A4, הזמנה, שובר מתנה וכרטיס ביקור, או "הכל"
8. פיצ'ר אחד שחסר לכם ב-Canva ושיחסוך לכם זמן כל שבוע (ברירת מחדל: "שבוע בלחיצה", 7 שורות טקסט שהופכות ל-7 פוסטים)

If the first message already gave some of these, ask only for what is missing. If it gave everything, or says to just start, start. Fill skipped items yourself and say in one line what you chose. If the person gave a logo file or photos, copy them into the project (`public/photos/`, resized to about 1400px on the long side). If they described colours in words, turn them into 3-5 hex codes that work together (one dark enough for text, one light enough for backgrounds) and show them.

## 2. Check the computer (silently)

- `node -v` must be 22.12 or newer (Vite needs it). If it is older or missing, stop and explain in one line how to install Node.js LTS from https://nodejs.org, then continue when they say it's done.
- The folder should be empty or hold only the person's files (a logo, photos). If it holds another project, ask before writing into it.

## The look (every stage)

The app must not look generated. The section "The six stages" below holds the full direction; in short:

- **Light and airy.** A #f8f8f6 page with a faint dot grid, a floating frosted-glass top bar, and a floating dock at the bottom with labelled icons (תבניות, טקסט, תמונות, מותג) and a gradient "שבוע בלחיצה" button. Panels open as floating glass cards. The design is the only colourful thing on screen.
- **One accent:** a gradient from `#3cc8f5` to `#a35cf2`, only for the main buttons, the active dock item and selection.
- **Type:** the interface in IBM Plex Sans Hebrew; numbers (sizes, zoom, px) in tabular figures. The designs use the brand pairing.
- **Icons:** lucide-react, one stroke width. No emoji in the interface.
- **Copy:** Hebrew, plural address ("לחצו", "העלו"), short and plain. An empty state shows something useful, never an empty dashed box.

## 3. Build in six stages

Follow the section "The six stages" below: six stages, in order, each with exactly the scope written there, with the person's brand in place of the example. The templates of stage 2 come from the section "The template catalogue" below, for the formats the person chose. These rules hold in every stage:

- Build exactly what the stage asks for, no extras. A small, working app beats a big one that half works.
- At the end of every stage run `npm run build` and fix every error before moving on. Don't open a browser and don't write tests.
- After stage 1, start the app in the background (`npm run dev`) and give the person the link. Keep it running: Vite reloads the page as you write, so they watch the app grow.
- After each stage, tell them in two or three short lines what was added and one thing to try in the browser. Then go straight on to the next stage, unless they asked to stop between stages.

## 4. Finish

When stage 6 builds cleanly:

- Tell them what they have, in 4-6 short lines, and that everything is saved in their browser and works without keys (background removal downloads its model once).
- Offer the next step: "תכתבו לי מה לשנות, כמו 'תוסיף תבנית לפוסט בלינקדאין' או 'תחליף את הפונט של הכותרות'".
- If something on screen looks wrong, fix it with a short, focused change, the way the webinar did: "שני תיקונים קטנים: ...".

## What not to do

- No server, no database, no API keys, no paid AI calls inside the app. Everything runs and saves in the browser; background removal runs on the person's own computer.
- No heavy libraries: React, Tailwind, @fontsource, lucide-react, html-to-image, fflate (or jszip) and, for stage 6 only, @huggingface/transformers are enough. No canvas or editor framework.
- Don't use Canva's name, logo or look in the app. The layout is the studio's own (a floating top bar, a dock at the bottom, floating panels, the design in the middle), the design is the person's own brand.
- Don't install anything outside the project folder.

## The six stages

These are the prompts Eden pasted in the webinar (prompts v4, the upgraded studio, timed from a folder holding only
the brand photos: about 25 minutes of Claude Code work), written out as stages. Each stage below is the scope of one
step. Where it says "the brand", use the person's brand from step 1 above. The example brand from the webinar
is "סטודיו נועה", handmade ceramics, colours #B4532A #2E2622 #6E7B4E #E8D5BC #F7EFE4, Amatic SC for headings and
Varela Round for text (the default pairing, ידני).

### The look, for every stage

- **Light and airy.** The page is #f8f8f6 with a faint dot grid. The top bar floats: frosted glass (white at about
  70% with a backdrop blur), 20px corners, a soft shadow, the app's mark and "סטודיו" at the start, undo/redo and the
  design's name in the middle, the main actions at the end. A floating dock at the bottom centre holds the panels as
  icons with labels: תבניות, טקסט, תמונות, מותג, and a gradient "שבוע בלחיצה" button.
- **One accent:** a gradient from #3cc8f5 to #a35cf2, only for the main buttons, the active dock item and selection.
  Panels open as floating glass cards beside the canvas. The design being edited is the only colourful thing on screen.
- **Type:** the UI in IBM Plex Sans Hebrew (@fontsource). Sizes, px and zoom in tabular figures. The designs use the
  brand pairing.
- **Icons:** lucide-react. No emoji in the UI. RTL: undo points right, redo points left.
- **Copy:** Hebrew, plural address, plain. An empty state shows something useful, never an empty dashed box.

### Stage 1: the app and the brand

Build a web app called "סטודיו" in this folder: a personal design system that replaces Canva.

- Stack: React + Vite + TypeScript + Tailwind, lucide-react for icons. No server and no API keys. Everything is saved
  in the browser, in IndexedDB.
- The whole interface in Hebrew, right to left, with correct RTL everywhere, in the look above.

In this stage build only the brand:
- on first entry, a three-step brand setup in a card in the middle of the screen: name and slogan, logo, colours.
  Beside the card, a live preview of a post in the brand that updates as you type. "דילוג" keeps the example brand.
  Fill it with the person's brand from step 1, so they can just click through it.
- in the logo step: upload a file, and the studio pulls the logo's main colours and offers them as the first palette
- 3 to 5 brand colours, each with its role (ראשי, משני, רקע, הדגשה, טקסט), and a few ready palettes
- six Hebrew font pairings shown as cards that render the brand name in each pair: ידני (Amatic SC + Varela Round,
  the default), מלאכת יד (Frank Ruhl Libre + Heebo), בוטיק (Bellefair + Assistant), פוסטר (Karantina + Heebo), מסורת
  (Suez One + Rubik), שכונתי (Secular One + Assistant). All installed with @fontsource so they work in image export.
  Each heading face gets a size factor measured on the Hebrew letters, so no text overflows or clips
- brand photos: the person's photos (in `photos/` or `public/photos/`) already loaded, and room to upload up to 8
- after the setup: a one-page brand board printed in the brand itself: identity (logo, name, slogan), the colours as
  tall swatches with role and hex, and typography. The "מותג" panel in the dock changes all of it.

At the end of this stage start the app in the background (`npm run dev`) and give the link.

### Stage 2: the templates and the home screen

A template library that takes the brand automatically: colours, fonts, logo, name and photos.

- the formats the person chose, with the designs "The template catalogue" lists for each. Default: Instagram post,
  story, WhatsApp image and YouTube thumbnail. Give every design a kind (photo, headline, number) so stage 4 can find
  the same design in another size
- built like a designer would: an 88px margin (64 on YouTube), one alignment edge per design, 2-3 text sizes with a
  clear jump, the logo as a small badge, the brand name small at the foot. A story keeps its text between y=250 and
  y=1580
- every template is built from elements (text, image, shape, logo) with a position, a size and a colour role, so a
  change to the brand changes every design at once. Text never clips: a text that doesn't fit its box steps down in
  size until it does. Sample copy that reads like the person's real business: products, prices in ₪, days and hours,
  an address
- "תבניות" in the dock opens a floating panel: a gallery with a real preview of each template and a filter by format.
  A click opens the template in the middle of the screen
- the home screen: a small greeting with the brand's name, a big "מה מעצבים היום?" ("מעצבים" in the gradient), a row
  of cards per format with a real preview in the brand, and "העיצובים האחרונים" under it (until there are any, three
  recommended templates). A click on a format opens its templates. The studio's mark in the top bar goes home.

### Stage 3: the editor

Turn the template that opens into a real editor:

- a click selects an element, dragging moves it, the corners resize it
- snapping with pink guides to the page edges and centre and to other elements' edges
- double-click on text edits it right on the design, in Hebrew, right to left, without the cursor jumping
- a floating glass toolbar above the design that changes with the selection: for text, the font, size, bold,
  alignment and brand colours; for a shape, colour and corners; for an image, replace and shape (rectangle, arch,
  circle). Always forward, back, duplicate, delete. With nothing selected, the page background colour
- text effects in one click: shadow, outline, neon, and a gradient from the brand colours
- "טקסט" in the dock adds a heading or a paragraph, and "תמונות" adds the brand photos or a photo from the computer
- undo and redo (Ctrl+Z and Ctrl+Shift+Z), also as buttons in the top bar
- the design fits the screen with zoom, and the work saves itself

### Stage 4: download and every size

- a gradient "הורדה" button in the top bar: a PNG at the format's exact size, with the Hebrew fonts and no selection
  frames, named after the brand, the design and the size
- "כל הגדלים": the same design in every format, the same kind of design with the same texts and photos. They show
  side by side, any of them opens in the editor, and one button downloads them all as a ZIP
- "בטלפון": the design inside an iPhone frame, as it will look in the Instagram feed, a story, WhatsApp and YouTube

### Stage 5: the feature Canva doesn't have

Build the feature the person asked for in step 1, in the same spirit: one screen, a big time saver, no AI and no
server.

The default, used in the webinar, is "שבוע בלחיצה":
- the gradient "שבוע בלחיצה" button in the dock opens one box where you paste 7 lines of text, a line per day
- you get 7 Instagram posts in the brand, each day in a different design and colour from the templates, with the
  day's name (ראשון to שבת)
- the posts use the brand photos, and the days without a photo are a big headline, a quote or a giant day name
- the whole week shows in a grid, and any post opens in the editor
- one button downloads all 7 as a ZIP of PNG images named by day
- 7 sample lines already filled in

### Stage 6: background removal

The last bit of magic: background removal in one click, free, on the computer.

- when an image is selected, the toolbar has a "הסרת רקע" button
- it runs in the browser with @huggingface/transformers: a background-removal pipeline with the model
  xrds/isnet-general-onnx-int8 (MIT), dtype q8, device wasm (not webgpu: the model's MaxPool fails there)
- the first time, the model downloads once, and the button shows the progress in percent
- the result replaces the image, with a transparent background, and Ctrl+Z brings it back

At the end make sure `npm run build` passes (and add a `.gitignore`).

## The template catalogue

38 designs in 13 formats, as built and checked in the redesigned studio (run 3, 07.12.2026). Build the formats the person chose, with the designs listed for each.

In the webinar (Ran, 07.12.2026), Eden builds 12 live: 3 per core format (a product photo with a caption band, a big headline, and a quote or a sale with a giant number). The other 26 are ready-made in the prepared copy: the fourth design of each core format and all 22 extra designs with their nine formats. The Skill has no such split: it builds what the person chose. The sample copy here is for the example brand, "סטודיו נועה" (handmade ceramics, Jaffa). Write each design's copy for the person's own business, with the same kind of detail: a product and its price in ₪, a day and an hour, an address, a real number.

Every design follows stage 2's rules: elements with colour roles, brand photos by index, the logo as a small badge, the brand name small at the foot, 88px margins on a 1080 width, text boxes sized for their text, vertical formats inside the safe area. Vary the layouts: no two designs in a format share a structure.

### Formats

| Format | Size | Platform chip | Safe area |
|---|---|---|---|
| פוסט לאינסטגרם | 1080×1080 | אינסטגרם | |
| קרוסלה לאינסטגרם | 1080×1350 | אינסטגרם | |
| סטורי | 1080×1920 | אינסטגרם | y 250-1580 |
| כיסוי לרילס | 1080×1920 | אינסטגרם | y 250-1500, the grid shows the middle 1080×1350 |
| תמונה לוואטסאפ | 1080×1350 | וואטסאפ | |
| סטטוס לוואטסאפ | 1080×1920 | וואטסאפ | y 200-1660 |
| תמונה ממוזערת ליוטיוב | 1280×720 | יוטיוב | the bottom-left corner holds the video length |
| תמונת נושא לפייסבוק | 1640×624 | פייסבוק | the profile photo covers the bottom-right on desktop |
| פוסט ללינקדאין | 1200×1200 | לינקדאין | |
| פלייר A4 | 1240×1754 | דפוס | |
| הזמנה | 1200×1680 | דפוס | |
| שובר מתנה | 1600×800 | דפוס | |
| כרטיס ביקור | 1050×600 | דפוס | |

### The core set (4 per format, the Skill's default; 3 of each are built live in the webinar)

| Format | Design | Idea and layout |
|---|---|---|
| פוסט | מוצר על המדף | a product photo over two thirds, a paper band with the product name and price |
| פוסט | סדנה | a big headline beside an arch photo, one line, day and hours, the address, a pill button |
| פוסט | ציטוט | a short sentence in big heading type on the primary colour, big quote marks |
| פוסט | מכירת סוף עונה | a giant "30%" on the dark colour, what it applies to and until when |
| סטורי | מוצר חדש | a photo over the top 60%, a dark band with the product, one line and a "לקנייה" pill |
| סטורי | פתיחת הרשמה | a headline, the details in a paper card, a "לפרטים" pill |
| סטורי | טיפ מהסטודיו | a headline, then three tips, each a short title in the primary colour and one line, separated by hairlines |
| סטורי | 1+1 | "1+1" giant in the text face inside a paper card, the terms under it |
| וואטסאפ | בית פתוח | a photo on top, the event, day and hours, the address |
| וואטסאפ | שעות פתיחה | a headline and an opening-hours table in a paper card |
| וואטסאפ | בוקר טוב | a big arch in the soft colour holding a short sentence in heading type and a "בוקר טוב" line |
| וואטסאפ | עוברים דירה | a moving notice: the new address in a card, from which date |
| יוטיוב | מדריך | a photo half, a headline half with a "מדריך למתחילים" pill |
| יוטיוב | רשימה | a giant number ("5") beside "דברים שלמדתי..." |
| יוטיוב | שידור חי | "בשידור חי" pill, the topic, day and hour |
| יוטיוב | וולוג | a full photo half, "וולוג" label, a two-line headline, a line under it |

### The extra designs (22, ready-made in the webinar's prepared copy)

| Format | Design | Idea and layout |
|---|---|---|
| פוסט | המלצה | five stars, the customer's sentence in heading type, her name, a round photo, what she bought |
| פוסט | לפני ואחרי | two photos side by side with "לפני" and "אחרי" pills, one line under them |
| פוסט | חג (חנוכה שמח) | a hanukkiah drawn from shapes (8 candles and a taller shamash), a greeting and the holiday hours |
| קרוסלה | פתיחת קרוסלה | "1/5 · מדריך קצר", a big headline, a photo, "החליקו לשקופית הבאה ←" |
| קרוסלה | שאלות נפוצות | a headline, then three question-and-answer pairs separated by hairlines |
| קרוסלה | ארבעה שלבים | four numbered steps, a number in a circle, a title and one line each |
| סטורי | ספירה לאחור | three tiles (days, hours, minutes) on the dark colour, the event, a "הזכירו לי" pill |
| סטורי | השקת קולקציה | "השקה · דצמבר", a big headline, a large arch photo, one line |
| סטורי | סקר | a question, two photos side by side, a pill under each with the option |
| רילס | כיסוי לרילס | a full photo with a dark veil, "פרק 3", a headline in the middle third |
| סטטוס | רק היום | a giant "20%" on the primary colour, the terms, the hour it ends |
| סטטוס | שבת שלום | a round photo, "שבת שלום", when you open again |
| וואטסאפ | תזכורת | "מחר נפגשים", then מתי, איפה, מה להביא and חניה rows in a paper card |
| פייסבוק | תמונת נושא | a photo on one side, the name, slogan, address and hours on the other |
| לינקדאין | דרושים | "דרוש/ה ... לסטודיו", four bullets (the hours, what we expect, what the job is, the atmosphere), a "שלחו קורות חיים" pill |
| לינקדאין | שנה במספרים | three big numbers with captions (pieces, workshops, students), a thank-you line |
| פלייר | פלייר סדנה | a big headline, a photo, three details (מתי, איפה, כמה), how to register |
| פלייר | מחירון | three sections (סדנאות, חוגים, שירותים), item and price per row, hairlines, a note on what's included |
| הזמנה | הזמנה לפתיחה | a double frame, the logo, "אתם מוזמנים", a three-line headline, date, address, RSVP |
| שובר | שובר מתנה | a dashed border, the gift on one side, the value, expiry and a code pill on the other, a divider between |
| כרטיס | כרטיס ביקור | a colour strip with the logo, the name, role, address, site and Instagram |
| כרטיס | כרטיס ביקור, גב | the logo, the name and the slogan on the primary colour |

### Checking

Open every design at its real size and in the gallery. No text clips or overflows, and no box shrinks its text by more than a few percent; if one does, give the box more room rather than letting it shrink. Watch the narrow heading faces (Amatic SC) for lines that break into a single word, and numbers set alone in a heading, which go to the text face.
