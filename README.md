# ds — הקישור הקצר ליומן שיבוץ חדר הדיסקציות

דף redirect סטטי, ציבורי וקטן:

**https://yakirbm.github.io/ds/** ← אפליקציית ה-Web App החיה (Google Apps Script, `/exec`)

- אין במאגר זה קוד אפליקציה, נתוני תלמידים, צילומי מסך או סודות — רק דף מעבר.
- `index.html` מעביר ל-URL של ה-Web App עם `location.replace()` ושומר על
  פרמטרי query (`?…`) ועל hash (`#…`).
- `404.html` מפנה כל נתיב לא מזוהה תחת `/ds/` חזרה ל-`/ds/` (גם עם query/hash).
- `robots.txt` + `noindex` — הדף אינו מיועד לאינדוקס.

## היעד הנוכחי

```
https://script.google.com/macros/s/AKfycbwglb4tbo8NAzLM8h5LCZTBy9PGlsFHmhDj5cpIWlgdtDbPTZnh2nqH4SvZXQcaoZqG/exec
```

זהו ה-URL הקבוע של פריסת Apps Script הקיימת. שני קבצים מכילים את ה-URL: `index.html`
(הקבוע `TARGET` + קישור ידני + meta refresh ב-`noscript`) ו-`404.html` (רק `/ds/`).
המקור המתוחזק בפרויקט הראשי: `tools/redirect-site/`.

## עדכון היעד

1. ערכו את `TARGET` ב-`index.html` (וגם את `href` של `#manual-link` ואת ה-`noscript`).
2. עדכנו את `tools/redirect-site/` במאגר הפרטי `YakirBM/dissection-room-scheduler`.
3. דחפו ל-`main` של מאגר זה. GitHub Pages בונה מחדש תוך דקות (cache של Pages עד ~10 דקות).

אין להשתמש כאן ב-`yakirbm.com` או בשירות קיצור קישורים חיצוני; הכתובת הציבורית
היחידה היא זו של GitHub Pages.

## מגבלות

- שימור query/hash דורש JavaScript (ברירת המחדל בכל הדפדפנים). ללא JavaScript ה-meta
  refresh מפנה ל-`/exec` בלי פרמטרים.
- `/ds/` הוא נתיב תחת `github.io`; אין דומיין מותאם.
- הדף אינו אוסף נתונים, אינו טוען משאבים חיצוניים ואינו מציג מידע אישי.

© 2026 YakirBM — שיבוץ חדר דיסקציות. שימוש פנימי/אקדמי; הקוד והנתונים במאגר הפרטי בלבד.
