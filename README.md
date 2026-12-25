# לימוד קליל 🎓

**עוזר הלימודים האישי שלך — סיכומים, פתרון מטלות, מבחני תרגול וכרטיסיות, מבוסס בינה מלאכותית.**

תוכנה למחשב (Windows ו-Mac) שעוזרת לך ללמוד חכם יותר ולהיות סטודנט/ית מצטיין/ת.

---

## 🇬🇧 In English

**Limod Kalil** ("easy studying") is a desktop study assistant for Windows and macOS that I designed, built and ship on my own. Students add their course material (PDF, Word, PowerPoint, lecture recordings, photos of exercise sheets) and get summaries, step-by-step solutions, end-of-semester practice exams, flashcards and a course-aware tutor chat. The interface is fully in Hebrew (RTL).

**How it works**

- **Python backend** – a Flask server running locally on a free port, wrapped in a native window with pywebview.
- **LLM integration** – Anthropic's Claude API with streamed responses (Server-Sent Events), prompt caching of course material, JSON-schema structured output for exams and flashcards, and image input for photographed exercises. Users can connect an API key or sign in with their own Claude subscription through the Claude Code CLI.
- **Speech-to-text** – lecture recordings are transcribed locally on the CPU with faster-whisper (int8), so audio never leaves the computer.
- **Document parsing** – text extraction from PDF, DOCX and PPTX (pypdf, python-docx, python-pptx).
- **Usage meter** – token and cost tracking per model, shown in the sidebar.
- **Local-first data** – courses and settings are stored as JSON in the user's app-data folder.
- **Packaging & CI** – PyInstaller builds for Windows and macOS; a GitHub Actions workflow builds the macOS app on every push.

**Stack:** Python · Flask · pywebview · Anthropic API · faster-whisper · pypdf · python-docx · python-pptx · PyInstaller · GitHub Actions · HTML/CSS/JavaScript

The source code is kept in a private repository; this repository holds the public releases and screenshots. I'm happy to walk through the code on request.

---

## ⬇️ הורדה

[**עברו לעמוד ה-Releases**](../../releases/latest) והורידו לפי המערכת שלכם:

### 🪟 Windows
הורידו את `LimodKalil-Setup.zip`, חלצו, והריצו את `LimodKalil.exe`.

> בהפעלה הראשונה Windows עשוי להציג "Windows protected your PC" — זה נורמלי לתוכנה חדשה. לחצו **More info** ואז **Run anyway**.

### 🍎 Mac (Apple Silicon — M1 ואילך)
הורידו את `LimodKalil-mac.zip`, חלצו (לחיצה כפולה), והעבירו את `LimodKalil.app` לתיקיית **Applications**.

> בהפעלה הראשונה macOS יחסום תוכנה לא-חתומה. אם רואים "האפליקציה פגומה / לא ניתן לפתוח":
> 1. פתחו **Terminal** והדביקו: `xattr -cr /Applications/LimodKalil.app` ואז Enter.
> 2. או: לחיצה ימנית על האפליקציה ← **Open** ← **Open**.

---

## 📸 איך זה נראה

![מסך הבית — הקורסים שלך](screenshots/01-welcome.png)

![העלאת חומרי לימוד וסיכום לכל חומר בנפרד](screenshots/02-materials.png)

![יצירת סיכום — אפשר לבחור אילו חומרים לסכם](screenshots/03-summary.png)

---

## ✨ מה התוכנה עושה

| | |
|---|---|
| 🎙️ **הקלטות הרצאה** | מעלים הקלטת אודיו → תמלול אוטומטי → סיכום של ההרצאה |
| 📝 **סיכומים חכמים** | סיכום מסודר של החומר, עם נקודות מפתח ושאלות לבדיקה עצמית |
| ✏️ **פתרון מטלות** | פתרון צעד-אחר-צעד עם הסברים — אפשר גם להעלות צילום של דף תרגילים |
| 🎯 **מבחני תרגול** | מבחן ברמת סוף סמסטר, עם ציון ומשוב על כל שאלה |
| 🃏 **כרטיסיות זיכרון** | לשינון מהיר של מושגים ונוסחאות |
| 💬 **מורה פרטי** | צ'אט שמכיר את חומרי הקורס שלך ועונה על כל שאלה |

---

## 🔑 מה צריך כדי להשתמש

חשבון Claude. אפשר להתחבר באחת משתי דרכים (בוחרים בהגדרות ⚙):

- **חשבון Claude שלך (Pro/Max)** — מתחברים פעם אחת, בלי מפתח ובלי תשלום נוסף. דורש את התוכנה הרשמית Claude Code.
- **מפתח API** — מדביקים מפתח מ-[platform.claude.com](https://platform.claude.com); השימוש לפי המחירון של Anthropic.

בכל מקרה הפרטים נשמרים רק במחשב שלך, ובסרגל הצד יש **מד ניצול** שמראה כמה השתמשת החודש.

---

*כל הזכויות שמורות.*
