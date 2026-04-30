---
pdf_options:
  format: A4
  margin:
    top: 48px
    bottom: 56px
    left: 56px
    right: 56px
  printBackground: true
stylesheet: ./guide.css
---

<div class="cover">
  <img src="./assets/thumbnail.png" class="cover-full" alt="Miluim Sticker Guide" />
</div>

## 🤔 מה זה בעצם?

**Miluim Sticker** הוא *Claude Code Skill* — פקודה אחת שמוסיפה את מדבקת "עסק של מילואימניק" לאתר/דף הנחיתה שלך, בצורה אוטומטית.

הסקיל קורא את הקוד שלך, מבין את הפריימוורק, מחליט לבד איפה הכי נכון לשים את המדבקה (גודל, מיקום, זווית), ועושה את השינוי.

המדבקה נועדה לאפשר ללקוחות פוטנציאליים לדעת שהעסק שייך למילואימניק — ובכך לחזק את הקשר האנושי, לעודד אותם לבחור לעבוד איתו, ולהביע תמיכה בבעל העסק שמשרת את המדינה.

## 📥 התקנה

שתי אפשרויות:

### גלובלי — עובד בכל פרויקט

<div class="os-label os-mac">Mac / Linux</div>

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/miluim-sticker.md \
  https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md
```

<div class="os-label os-win">Windows (PowerShell)</div>

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md" `
  -OutFile "$env:USERPROFILE\.claude\commands\miluim-sticker.md"
```

> ה-Skill מותקן פעם אחת ועובד בכל פרויקט שתפתח עם Claude Code.

### לפרויקט ספציפי

<div class="os-label os-mac">Mac / Linux</div>

```bash
mkdir -p .claude/commands
curl -o .claude/commands/miluim-sticker.md \
  https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md
```

<div class="os-label os-win">Windows (PowerShell)</div>

```powershell
New-Item -ItemType Directory -Force ".claude\commands"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/leecohen14/miluim-sticker/main/.claude/commands/miluim-sticker.md" `
  -OutFile ".claude\commands\miluim-sticker.md"
```

> הרץ את הפקודה הזו מתוך תיקיית הפרויקט שלך.

## 🚀 שימוש

<div class="step">
  <div class="step-num">1</div>
  <div class="step-body">
    <strong>פתח את הפרויקט שלך ב-Claude Code</strong>
    עבור בטרמינל לתיקיית הפרויקט והרץ:
  </div>
</div>

```bash
cd /path/to/your-project
claude
```

<div class="step">
  <div class="step-num">2</div>
  <div class="step-body">
    <strong>הרץ את הסקיל</strong>
    כתוב את הפקודה הבאה ב-Claude Code:
  </div>
</div>

```
/miluim-sticker
```

<div class="step">
  <div class="step-num">3</div>
  <div class="step-body">
    <strong>ענה על שאלה אחת קצרה</strong>
    הסקיל ישאל אותך איך אתה רוצה שהמדבקה תיכנס לפרויקט. שלוש אפשרויות:
  </div>
</div>

| תשובה | מה זה אומר |
|--------|-------------|
| **1 — קישור מוכן** | המדבקה מגיעה מ-GitHub, בלי להוסיף קבצים לפרויקט |
| **2 — קובץ מקומי** | מעתיק את התמונה לתיקיית הפרויקט שלך |
| **3 — תחליט בשבילי** | לא חייבים להבין בזה — הסקיל בוחר את האופציה הפשוטה |

<div class="step">
  <div class="step-num">4</div>
  <div class="step-body">
    <strong>Claude Code עושה את השאר</strong>
    הוא יסרוק את הקוד, ימצא את המקום הנכון, יעשה את השינוי, ובסוף — אם יש לך Chrome או Chromium מותקן — גם יצלם את האתר שלך כדי שתראה איך זה יצא.
  </div>
</div>

<div class="callout callout-tip">
<strong>מה הסקיל מחליט לבד:</strong><br>
• <strong>מיקום</strong> — ליד תמונת פרופיל, ליד תמונת Hero, או פינה עליונה של ה-Hero<br>
• <strong>גודל</strong> — 68–80px בהתאם לסביבה<br>
• <strong>זווית</strong> — בין 6° ל-12° נגד כיוון השעון<br>
• <strong>RTL</strong> — לאתרים בעברית/ערבית יעדיף מיקום שמאלי<br>
• <strong>תצוגה מקדימה</strong> — אם יש Chrome/Chromium במחשב, הסקיל יפתח את האתר שלך מקומית ויצלם תמונה כדי שתראה את התוצאה
</div>

## 🌐 פריימוורקים נתמכים

הסקיל עובד עם כל דבר שאפשר לקרוא בקוד:

- **React / Next.js** — JSX עם `next/image` או `<img>` רגיל
- **Vue** — תחביר template
- **Astro / SvelteKit** — קבצי `.astro` / `.svelte`
- **Plain HTML/CSS** — inline styles

## ⚠️ דברים כדאי לדעת

<div class="callout callout-warn">
<strong>אחרי הרצת הסקיל:</strong><br>
בדוק את השינוי שנעשה לפני שאתה דוחף ל-Git. Claude Code תמיד מדווח בדיוק מה שינה ובאיזה קובץ.
</div>

- אם ה-container של התמונה לא היה `position: relative`, הסקיל יוסיף את זה אוטומטית
- ה-CDN URL חינמי לחלוטין — GitHub מגיש קבצי raw בלי עלות
- ניתן להריץ את הסקיל שוב אם רוצים לשנות מיקום

## 📞 יצירת קשר

בעיה? שאלה? רוצים שנוסיף את המדבקה לאתר שלכם?

<div class="footer">
Built by <a href="https://leecohen.ai">leecohen.ai</a> — Owner of <a href="https://clearlee.ai">Clearlee-ai</a>, a מילואימניק himself.<br><br>
GitHub: <a href="https://github.com/leecohen14/miluim-sticker">github.com/leecohen14/miluim-sticker</a>
</div>
