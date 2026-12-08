# 5TRACK · מדריך העלאה לאוויר

מערכת מעקב פיתוח עובדים של תנועת חמש אצבעות, כאתר עצמאי.
האתר רץ על **GitHub Pages**, והנתונים והכניסה נשמרים ב-**Firebase** (חינמי בהיקף הזה).

## הקבצים

| קובץ | מה הוא | עולה ל-GitHub? |
|---|---|---|
| `index.html` | המערכת עצמה | כן |
| `firebase-config.js` | פרטי החיבור ל-Firebase (ממלאים בשלב 4) | כן |
| `firestore.rules` | כללי האבטחה, מדביקים ב-Firebase בשלב 3 | לא חובה |
| `README.md` | המדריך הזה | לא חובה |
| `5track-data.json` | הנתונים מגרסת Claude | **לא! לעולם לא להעלות ל-GitHub** |

---

## שלב 1 · פתיחת פרויקט ב-Firebase (כ-3 דקות)
1. נכנסים ל-https://console.firebase.google.com עם חשבון Google של התנועה.
2. **Create a project** › שם: `5track` › ממשיכים.
3. את Google Analytics אפשר לכבות › **Create project**.

## שלב 2 · הפעלת כניסה עם סיסמה
1. בתפריט הצד: **Build › Authentication › Get started**.
2. בלשונית **Sign-in method** בוחרים **Email/Password** › מפעילים את המתג הראשון › **Save**.

## שלב 3 · יצירת מסד הנתונים והדבקת כללי האבטחה
1. **Build › Firestore Database › Create database**.
2. מיקום: `eur3 (europe-west)` › **Next** › **Start in production mode** › **Create**.
3. בלשונית **Rules** מוחקים את מה שכתוב, מדביקים את כל התוכן של הקובץ `firestore.rules` › **Publish**.

## שלב 4 · פרטי החיבור
1. גלגל השיניים ליד **Project Overview** › **Project settings**.
2. למטה, תחת **Your apps**, לוחצים על הסמל `</>` (Web).
3. כינוי: `5track` › **Register app** (בלי Firebase Hosting).
4. מופיע קוד עם `firebaseConfig`. מעתיקים את הערכים (apiKey, authDomain, projectId וכו') לתוך הקובץ `firebase-config.js`, במקום כל `REPLACE_ME`.

> הפרטים האלה לא סודיים, מותר שיהיו באתר. מה ששומר על הנתונים הם כללי האבטחה משלב 3.

## שלב 5 · העלאה ל-GitHub Pages
1. ב-GitHub: **New repository** › שם: `5track` › **Public** › **Create repository**.
2. **uploading an existing file** › גוררים את `index.html` ו-`firebase-config.js` › **Commit changes**.
3. **Settings › Pages** › Source: **Deploy from a branch** › Branch: `main` / `(root)` › **Save**.
4. אחרי דקה-שתיים האתר זמין בכתובת: `https://<שם-המשתמש-שלך>.github.io/5track/`

## שלב 6 · אישור הכתובת ב-Firebase
**Authentication › Settings › Authorized domains › Add domain** › מוסיפים `<שם-המשתמש-שלך>.github.io`.

## שלב 7 · הפעלה ראשונה (לעשות מיד אחרי ההעלאה)
1. נכנסים לאתר. מופיע מסך **הגדרה ראשונית** – יוצרים את חשבון המנהל (למשל `ido.benyosef`).
   המסך מופיע פעם אחת בלבד, ומי שיוצר בו חשבון הופך למנהל המערכת, לכן כדאי לעשות את זה מיד.
2. **ניהול משתמשים › ייבוא נתונים** › בוחרים את `5track-data.json` › כל העובדים, הנקודות והדוחות עוברים.
3. **ניהול משתמשים** › מוסיפים כל מנהל עם שם משתמש, שם לתצוגה וסיסמה ראשונית, ושולחים לו את הכתובת.

---

## מה יש באתר
- מסך כניסה, מסך בית עם רמזור, מציאת עובד לפי מחלקות ותתי-מחלקות.
- כרטיס עובד: ציר זמן, יעדים, מסמכים (PDF/תמונה עד 8MB), הסמכות, פעילויות, מדדים, משובים וחניכה, רמזור, מתאמנים וקבוצות, פרופיל פיתוח, סיכום רבעון.
- ניהול משתמשים: לכל משתמש "כל הארגון" או עד 10 מחלקות/תתי-מחלקות. ההגבלה נאכפת בכללי האבטחה של Firestore.
- הסיכום האוטומטי של Claude עוד לא מחובר באתר.

## מבנה הנתונים
- `users/{uid}`: שם משתמש, שם תצוגה, תפקיד (admin/member), פעיל, `scopeAll`, `scope`.
- `track/{id}`: עובדים ורשומות. לכל רשומה `scopeKeys` – המחלקות שהיא שייכת אליהן.
- `files/{id}` + `fileChunks/{id}_{n}`: קבצים מצורפים, שמורים בחלקים בתוך Firestore.

## אחריות על המידע
המערכת מחזיקה מידע אישי על עובדים, והתנועה אחראית עליו: מי מקבל גישה, גיבויים (Firestore › Import/Export) והתאמה לחוק הגנת הפרטיות.
