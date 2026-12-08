# מאגר מטפלים מומלצים

אתר סטטי (קובץ `index.html` אחד) לחיפוש מטפלים לפי מקצוע, מיקום, תחום התמחות וגיל, עם פידבק אנונימי ומסך ניהול.

- **אתר ציבורי:** `https://<שם-משתמש>.github.io/<שם-הריפו>/`
- **מסך ניהול:** אותה כתובת עם `#admin` בסוף

## שלב 1: העלאה ל-GitHub Pages

1. ב-GitHub: **New repository**, נותנים שם (למשל `therapists`), ובוחרים Public.
2. **Add file → Upload files**, ומעלים את `index.html`, `firestore.rules` ו-`README.md`. אחר כך **Commit**.
3. **Settings → Pages**. תחת *Build and deployment* בוחרים **Deploy from a branch**, ואז `main` ו-`/ (root)`. אחר כך **Save**.
4. אחרי דקה-שתיים האתר עולה בכתובת שמופיעה באותו מסך.

בשלב הזה האתר פועל **במצב הדגמה**: אפשר לחפש, לנסות את מסך הניהול (סיסמה `1234`) ולהשאיר פידבק. אבל כל שינוי נשמר רק בדפדפן של מי שביצע אותו. כדי שכולם יראו את אותם נתונים, ממשיכים לשלב 2.

## שלב 2: חיבור מסד נתונים משותף (Firebase, חינמי)

1. נכנסים ל-<https://console.firebase.google.com>. אחר כך **Create project**. Google Analytics לא נדרש.
2. **הוספת אפליקציית Web:** במסך הפרויקט לוחצים על סמל `</>`, נותנים שם ולוחצים **Register**. מעתיקים את האובייקט `firebaseConfig` (apiKey, authDomain, projectId, appId).
3. **מסד נתונים:** בתפריט **Build → Firestore Database → Create database**, בוחרים מיקום (למשל `europe-west`) ו-**production mode**.
4. **כללי אבטחה:** בלשונית **Rules** של Firestore מדביקים את תוכן הקובץ `firestore.rules`. מחליפים את `ADMIN_EMAIL_HERE` במייל המנהל ולוחצים **Publish**.
5. **משתמש מנהל:** **Build → Authentication → Get started**. בלשונית Sign-in method מפעילים **Email/Password**. בלשונית **Users → Add user** יוצרים משתמש עם המייל של המנהל וסיסמה.
6. **דומיין מורשה:** **Authentication → Settings → Authorized domains → Add domain**, ומוסיפים `<שם-משתמש>.github.io`.
7. **עדכון `index.html`:** בראש הקובץ, בחלק `CONFIG`, מחליפים את `firebase: null` באובייקט שהועתק, וממלאים את `adminEmail`:

   ```js
   firebase: {
     apiKey: "AIza...",
     authDomain: "my-project.firebaseapp.com",
     projectId: "my-project",
     appId: "1:123:web:abc"
   },
   adminEmail: "admin@example.com",
   ```

   שומרים ב-GitHub. אפשר לערוך את הקובץ ישירות באתר עם סמל העיפרון.
8. **טעינת הרשימה:** נכנסים ל-`#admin`, מתחברים עם סיסמת המנהל מ-Firebase, ובלשונית **גיבוי וייבוא** לוחצים **טעינת הרשימה ההתחלתית**.

> מפתח ה-`apiKey` של Firebase אינו סוד. הוא מיועד להיות גלוי בקוד הדף. האבטחה מגיעה מכללי ה-Firestore: רק המנהל יכול לשנות את רשימת המטפלים, להסתיר פידבק או למחוק אותו.

## מה יש במסך הניהול

- **מטפלים:** הוספה, עריכה ומחיקה. בעת מחיקה נמחקים גם הפידבקים על המטפל. מטפלים בלי טלפון מסומנים.
- **פידבקים:** הסתרה או הצגה של פידבק (למשל אם יש בו פרטים מזהים או שפה לא ראויה), ומחיקה לצמיתות.
- **גיבוי וייבוא:** הורדת כל הנתונים כ-JSON, ייבוא רשימה מקובץ, וטעינת הרשימה ההתחלתית.

## הערות

- האתר מסומן `noindex`, כך שמנועי חיפוש לא יציגו אותו. כדי שיופיע בחיפוש, מוחקים את השורה `<meta name="robots" ...>` מ-`index.html`.
- מגבלה רכה נגד הצפה: מאותו דפדפן אפשר להשאיר פידבק על כל מטפל פעם ב-12 שעות.
- המכסה החינמית של Firebase (Spark) מספיקה בהרבה לקהילה בגודל כזה.
