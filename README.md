
## ⚙️ הגדרות דוקר (Docker Compose)

כדי שיהיה אפשרי לגשת לAPI, יש למפות אותה ב-`docker-compose.yml` לדוגמא:

```yaml
services:
  my-app:
    networks: 
      - logs

networks:
  logs:
    external: true
```

### גישה וקריאת מידע (Read API)

קובץ זה מיועד למי שבונה דשבורד, או למערכות אוטומטיות שצריכות לשלוף נתונים.

# 🔍 גישה לנתונים (Logging Data API)

שרת הלוגים חושף API בפורמט JSON לשליפת נתונים וחיפוש.
השרת מאזין כברירת מחדל בפורט **3001**.

**Base URL (Internal):** `http://logs:3001`

## 📡 שליפת לוגים (GET /logs)

מחזיר רשימה של לוגים ממוינים לפי זמן (החדש ביותר ראשון).

### פרמטרים לסינון (Query Params)

| פרמטר | סוג | תיאור | דוגמה |
| --- | --- | --- | --- |
| `project` | String | סינון לפי שם המערכת/פרויקט | `SmartRecords` |
| `module` | String | סינון לפי שם רכיב ספציפי | `YemotRouter` |
| `callId` | String | **מומלץ:** שליפת כל ההיסטוריה של שיחה מסוימת | `170685555.123` |
| `search` | String | חיפוש טקסט חופשי (Regex) בהודעה או במידע | `Error` |
| `limit` | Number | הגבלת כמות תוצאות (ברירת מחדל: 100) | `50` |

### דוגמאות לבקשות

**1. קבלת "תיק שיחה" מלא:**

```http
GET /logs?callId=170685555.123

```

**2. חיפוש שגיאות בפרויקט ספציפי:**

```http
GET /logs?project=SmartRecords&search=error

```

**3. צפייה בלוגים אחרונים של מודול:**

```http
GET /logs?module=BillingService&limit=10

```

### מבנה התשובה (Response Object)

התשובה היא מערך של אובייקטים במבנה הבא:

```json
[
  {
    "_id": "65cca...",
    "project": "SmartRecords",
    "module": "IVRRouter",
    "level": "info",
    "message": "לקוח זוהה במערכת",
    "callId": "170685555.123",
    
    // זמן ישראל (מחרוזת לתצוגה)
    "israelTime": "14/02/2026, 08:30:15",
    
    // זמן מערכת (למיון)
    "timestamp": "2026-02-14T06:30:15.000Z",

    // נתונים כלליים
    "data": {
      "customerName": "ישראל ישראלי",
      "balance": 50
    },

    // קיים רק אם נשמר דרך log.api()
    "api": {
      "url": "...",
      "method": "POST",
      "req": {...},
      "res": {...}
    }
  }
]

```
