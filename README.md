# 📜 MMF Logs - מערכת לוגים מרכזית

## 🔍 חלק 2: גישה וקריאת נתונים (Read API)

שרת הלוגים חושף API בפורמט JSON לשליפת נתונים וחיפוש עבור דשבורדים או מערכות אוטומטיות.

### ⚙️ הגדרות דוקר (Docker Compose)

כדי ששירות אחר יוכל לגשת ל-API של הלוגים, הוא חייב להיות באותה רשת דוקר:

```yaml
services:
  my-dashboard-app:
    networks: 
      - logs

networks:
  logs:
    external: true

```

### 📡 פרטי התחברות

* **פורט ברירת מחדל:** `3001`
* **כתובת פנימית (בדוקר):** `http://logs:3001`

### שליפת לוגים (GET /logs)

ה-Endpoint מחזיר רשימה של לוגים ממוינים לפי זמן (החדש ביותר ראשון).

#### פרמטרים לסינון (Query Params)

| פרמטר | סוג | תיאור | דוגמה |
| --- | --- | --- | --- |
| `project` | String | סינון לפי שם המערכת/פרויקט | `SmartRecords` |
| `module` | String | סינון לפי שם רכיב ספציפי | `YemotRouter` |
| `callId` | String | **מומלץ:** שליפת כל ההיסטוריה של שיחה מסוימת | `170685555.123` |
| `search` | String | חיפוש טקסט חופשי (Regex) בהודעה או במידע | `Error` |
| `limit` | Number | הגבלת כמות תוצאות (ברירת מחדל: 100) | `50` |

#### דוגמאות לבקשות

**1. קבלת "תיק שיחה" מלא (כל הלוגים של שיחה אחת):**

```http
GET http://logs:3001/logs?callId=170685555.123

```

**2. חיפוש שגיאות בפרויקט ספציפי:**

```http
GET http://logs:3001/logs?project=SmartRecords&search=error

```

**3. צפייה בלוגים אחרונים של מודול:**

```http
GET http://logs:3001/logs?module=BillingService&limit=10

```

#### מבנה התשובה (Response Object)

התשובה מתקבלת כמערך JSON:

```json
[
  {
    "_id": "65cca...",
    "project": "SmartRecords",
    "module": "IVRRouter",
    "level": "info",
    "message": "לקוח זוהה במערכת",
    "callId": "170685555.123",
    
    // זמן ישראל (מחרוזת לתצוגה נוחה)
    "israelTime": "14/02/2026, 08:30:15",
    
    // זמן מערכת (למיון כרונולוגי)
    "timestamp": "2026-02-14T06:30:15.000Z",

    // נתונים כלליים שנשמרו
    "data": {
      "customerName": "ישראל ישראלי",
      "balance": 50
    },

    // קיים רק אם נשמר דרך הפונקציה log.api()
    "api": {
      "url": "https://api.exapmle.co.il/check",
      "method": "POST",
      "req": {"body": "..."},
      "res": {"status": 200}
    }
  }
]

```
