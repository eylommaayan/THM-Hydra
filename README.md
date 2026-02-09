# THM---Hydra
Hydra הוא כלי "פריצה" (Cracking) מהיר המיועד לביצוע מתקפות Brute Force על שירותי התחברות (Logins) ברשת.



<img width="771" height="382" alt="image" src="https://github.com/user-attachments/assets/ad7e2264-deab-4ed9-b04d-d2b893047040" />


זהו מדריך בעברית המבוסס על ה-Walkthrough של החדר **"Hydra"** ב-TryHackMe. המדריך מיועד למי שרוצה להבין איך להשתמש ב-Hydra לפריצת סיסמאות (Brute Force) לשירותי רשת וטפסי אינטרנט.

---

# מדריך: פריצת סיסמאות עם Hydra (TryHackMe)

**Hydra** הוא כלי "Offensive Security" מהיר במיוחד המיועד לפיצוח סיסמאות אונליין. הוא תומך בעשרות פרוטוקולים כמו SSH, FTP, HTTP ועוד.

---

## שלב 1: הכנות ומושגים בסיסיים

לפני שמתחילים, ודאו שפרסתם את המכונה ב-TryHackMe ושמרתם את ה-**IP** שלה.

### דגלים (Flags) חשובים ב-Hydra:

* `-l`: שם משתמש ספציפי (למשל `molly`).
* `-P`: נתיב לקובץ רשימת סיסמאות (למשל `rockyou.txt`).
* `-t`: מספר תהליכונים (Threads) – ככל שהמספר גבוה יותר, ההתקפה מהירה יותר (מומלץ להתחיל ב-4).
* `-V`: מצב Verbose – מראה כל ניסיון בטרמינל.

---<img width="706" height="677" alt="image" src="https://github.com/user-attachments/assets/1f37a81a-5034-495b-9f6e-44d007af6c99" />


## שלב 2: פריצת טופס אינטרנט (Web Form)

במשימה זו, עלינו למצוא את הסיסמה של **molly** באתר האינטרנט של המכונה.

### ניתוח הטופס:

כשניכנס לכתובת ה-IP בדפדפן, נראה דף התחברות. עלינו לדעת שלושה דברים:

1. **הנתיב:** `/login`
2. **שמות השדות:** `username` ו-`password`.
3. **הודעת שגיאה:** "Your username or password is incorrect."

### הפקודה לביצוע:

בטרמינל של ה-AttackBox, הריצו:

```bash
hydra -l molly -P /usr/share/wordlists/rockyou.txt <TARGET_IP> http-post-form "/login:username=^USER^&password=^PASS^:Your username or password is incorrect."

```

* **הסבר:** הידרה מחליפה את `^USER^` ב-molly ואת `^PASS^` בכל סיסמה מהרשימה. אם היא **לא** רואה את הודעת השגיאה, סימן שהיא הצליחה.

**התוצאה:** הסיסמה שנמצאה היא **sunshine**.
**דגל 1:** התחברו לאתר עם המשתמש והסיסמה וקבלו את הדגל הראשון.

---

## שלב 3: פריצת SSH

כעת עלינו להשיג גישה למכונה דרך שירות ה-SSH (גישה מרחוק למערכת ההפעלה).

### הפקודה לביצוע:

פרוטוקול SSH פשוט יותר להגדרה ב-Hydra:

```bash
hydra -l molly -P /usr/share/wordlists/rockyou.txt <TARGET_IP> -t 4 ssh

```

**התוצאה:** הסיסמה שנמצאה היא **butterfly**.

---

## שלב 4: השגת דגל 2 (Flag 2)

לאחר שמצאנו את סיסמת ה-SSH, עלינו להתחבר למכונה באמת:

1. **התחברות:** ```bash
ssh molly@<TARGET_IP>
```

```


2. הזינו את הסיסמה: `butterfly`.
3. **חיפוש הדגל:** לאחר הכניסה, נבדוק אילו קבצים קיימים בתיקיית הבית:
```bash
ls -la
cat flag2.txt

```



---

## סיכום התשובות (לעיון בלבד):

* **Flag 1:** `THM{2673a7dd116de68e85c48ec0b1f2612e}`
* **Flag 2:** `THM{c8eeb0468febbadea859baeb33b2541b}`

---

### 💡 טיפ מקצועי:

אם Hydra איטית מדי, נסו להגדיל את ה-Threads (למשל `-t 16`), אבל היזהרו – חלק מהשרתים יחסמו אתכם אם תשלחו יותר מדי בקשות בבת אחת (Rate Limiting).

**תרצה עזרה בהבנת הפקודה `http-post-form` לעומק? זה החלק הכי מאתגר בכלי.**
