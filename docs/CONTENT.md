# CONTENT.md: Site copy

The only source of text for the site. Claude Code copies text from here exactly and never writes copy itself.
Anything in [square brackets] is a placeholder that hasn't been filled yet. Keep it as a visible TODO on the site (see CLAUDE.md).

Copy is written in Hebrew, in feminine forms.

---

## General details

- שם מלא: שירה שבח
- משתמשת GitHub: [github-username]
- מייל: shira.shevah@gmail.com
- סוכנות: יולי גרופ · https://www.yuligroup.com/clients/shira-shevah/
- סוכנות, פרטי קשר: +972-3-696-3030 · INFO@YULIGROUP.COM (no agent name)
- רשתות:
  - Instagram: https://www.instagram.com/shira_shevah/
  - TikTok: https://www.tiktok.com/@shira.shevach
  - Facebook: https://www.facebook.com/shira.shevah.9
- שואוריל ביוטיוב: https://youtu.be/bfiqUVGz2n8
- ספר שירה "פעם הכרתי בחורה בחורף": https://nivbook.co.il/product/%D7%A4%D7%A2%D7%9D-%D7%94%D7%9B%D7%A8%D7%AA%D7%99-%D7%91%D7%97%D7%95%D7%A8%D7%94-%D7%91%D7%97%D7%95%D7%A8%D7%A3/ (linked from the words "ספר שירה" on the home page)
- ההצגה "המוצר ששינה לי את החיים": https://www.acco-tc.com/catalog-show/the-product-that-changed-my-life/ (linked from the show title on the acting page)

## Navigation labels

דף הבית · משחק · גלריה ושואוריל (no writing page; the "כתיבה" card on the home page links to the poetry book)

---

## home: דף הבית

- `home.meta.title`: שירה שבח
- `home.meta.description`: שחקנית יוצרת
- `home.hero.title`: שירה שבח
- `home.hero.line`: שחקנית יוצרת
- `home.hero.subline`: none (removed)
- `home.doors.acting.title`: משחק
- `home.doors.acting.text`: שחקנית פעילה בתחומי הבמה, הטלוויזיה והקולנוע
- `home.doors.writing.title`: כתיבה
- `home.doors.writing.text`: יוצרת וכותבת: תסריטים, מחזות, וספר שירה
- `home.reel.caption`: none (only the link "גלריה ושואוריל")
- `home.writing-taste`: none (section removed)
- `home.contact.text`: none (removed)
- `home.contact.button`: the email address shira.shevah@gmail.com

## acting: משחק

- `acting.meta.title`: משחק
- `acting.meta.description`: משחק
- `acting.intro`: none (not needed)
- Page order on acting.html: הכשרה, טלוויזיה, קולנוע, פרסומות, במה (then contact).
- `acting.roles`: the text below is exactly what Shira supplied. Fields she didn't give are left out of the card (not shown empty). Template for any further details: תפקיד · הפקה · תיאטרון / ערוץ / פלטפורמה · במאי/ת · שנה · מדיום · תיאור · קישור לקטע.

  **במה (מדיום: תיאטרון)**
  - 2022 עד היום: יצירה ומשחק בהצגה "המוצר ששינה לי את החיים", תיאטרון עכו
  - 2019 עד 2023: תיאטרון פלייבק "מג'מועה"
  - 2023: מועמדות לשחקנית השנה, פסטיבל "קיפוד הזהב" של התיאטרון העצמאי

  **קולנוע (מדיום: קולנוע)**
  - 2025: תפקיד ראשי בסרטי סטודנטים שהוקרנו בפסטיבלים (מכללת ספיר, אוניברסיטת תל אביב)
  - 2024: משחק בשישה סרטי סטודנטים
  - 2024: וידאו ארט בתערוכה של גבריאלה וילנץ

  **טלוויזיה (מדיום: טלוויזיה)**
  - 2026: תפקיד אורח, "טיפול לילי", עונה 2
  - 2026: תפקיד אורח, "מלכת היופי של ירושלים"
  - 2025: תפקיד: ניבה, בסדרה "זרות"

  **פרסומות (מדיום: פרסומות)**
  - 2026: מקס פיננסים, משרד הרישוי
  - 2025: ויסוצקי, יין רקאנטי
  - 2024: דוריטוס, BBB
- `acting.training` (optional):
  - 2023 עד היום: תואר במשחק ויצירה למסך, מכללת ספיר
  - 2022–2023: לימודי משחק, ניסן נתיב
  - 2021–2022: לימודי משחק, תיאטרון עכו
- `acting.cta`: no sentence; just a button with the email address and a link to the agency (יולי גרופ)

## gallery: גלריה ושואוריל

- `gallery.meta.title`: גלריה ושואוריל
- `gallery.meta.description`: גלריה ושואוריל
- `gallery.intro`: none (removed)
- `gallery.reel.caption`: none (removed)
- `gallery.videos`: none (removed)
- `gallery.photos` (files in `assets/img/`; captions and order still to be decided):
  - `gallery-1.jpg` … `gallery-4.jpg` (with `-thumb` versions): צילום: דוד אבידור
  - `gallery-5.jpg`, `gallery-6.jpg` (with `-thumb` versions): צילום: קליה ליטמן כהן
  - No per-photo captions beyond the credit. Alt texts are written by Claude from the images and need Shira's approval.

## 404

- `404.text`: [שורה אחת]
- `404.link`: [טקסט הקישור לדף הבית]
