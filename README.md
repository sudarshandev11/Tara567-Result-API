# Tara567 API Documentation

**Base URL:** `https://tara567original.online/api/v1/`

## Authentication

Every request requires an API key. Get yours by contacting the admin.

**Two ways to pass the key:**

```
# Option 1: Query parameter
GET /api/v1/results?api_key=YOUR_API_KEY

# Option 2: Header (recommended)
GET /api/v1/results
Header: X-API-Key: YOUR_API_KEY
```

## Rate Limiting

Each API key has a daily request limit (default: 100/day). If exceeded, you'll get a `429` response. Counter resets at midnight IST.

---

## Endpoints

### 1. Get Market Results

```
GET /api/v1/results
```

**Parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `api_key` | Yes | Your API key |
| `market` | No | Filter by market name (e.g., `KALYAN`) |
| `date` | No | Filter by date in `dd/mm/yyyy` format. Defaults to today |

**Example Request:**
```
GET /api/v1/results?api_key=abc123&market=KALYAN&date=17/03/2026
```

**Success Response (200):**
```json
{
  "status": "success",
  "timestamp": "2026-03-17 16:30:00",
  "developer": "John's App",
  "total_results": 1,
  "data": [
    {
      "market": "KALYAN",
      "date": "17/03/2026",
      "open_panna": "123",
      "open_digit": "6",
      "close_panna": "456",
      "close_digit": "5",
      "result": "123-65-456",
      "open_time": "10:00 AM",
      "close_time": "5:00 PM",
      "is_open": "0",
      "is_close": "0",
      "market_status": "Closed"
    }
  ]
}
```

**Result format:** `open_panna - open_digit close_digit - close_panna`

- When result not declared: `"***-**-***"`
- When only open declared: `"123-6*-***"`
- When both declared: `"123-65-456"`

---

### 2. Get All Games (Markets)

```
GET /api/v1/games
```

**Parameters:**

| Parameter | Required | Description |
|-----------|----------|-------------|
| `api_key` | Yes | Your API key |
| `type` | No | Filter: `manual` or `new` |

**Example Request:**
```
GET /api/v1/games?api_key=abc123
```

**Success Response (200):**
```json
{
  "status": "success",
  "timestamp": "2026-03-17 16:30:00",
  "developer": "John's App",
  "total_games": 5,
  "data": [
    {
      "market": "KALYAN",
      "type": "manual",
      "open_time": "10:00 AM",
      "close_time": "5:00 PM",
      "is_open": "1",
      "is_close": "1",
      "status": "Open",
      "active": "1",
      "special_days": [
        {
          "day": "SUNDAY",
          "status": "CLOSED"
        }
      ]
    }
  ]
}
```

**Status values:** `Open`, `Closed`, `Holiday`

---

## Error Responses

| Code | Message | Meaning |
|------|---------|---------|
| `401` | Invalid or missing API key | Key not provided or doesn't exist |
| `403` | API key deactivated | Admin disabled your key |
| `405` | Method not allowed | Use GET only |
| `429` | Rate limit exceeded | Exceeded daily limit, wait till midnight IST |
| `500` | Server error | Contact admin |

**Error format:**
```json
{
  "status": "error",
  "message": "Invalid API key.",
  "code": 401
}
```

---

## Code Examples

### PHP (cURL)
```php
<?php
$api_key = "YOUR_API_KEY";

$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, "https://tara567original.online/api/v1/results?api_key=" . $api_key);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
$response = curl_exec($ch);
curl_close($ch);

$data = json_decode($response, true);
print_r($data);
?>
```

### JavaScript (Fetch)
```javascript
const API_KEY = "YOUR_API_KEY";

fetch(`https://tara567original.online/api/v1/results`, {
    headers: { "X-API-Key": API_KEY }
})
.then(res => res.json())
.then(data => console.log(data));
```

### Python
```python
import requests

API_KEY = "YOUR_API_KEY"
url = "https://tara567original.online/api/v1/results"

response = requests.get(url, headers={"X-API-Key": API_KEY})
data = response.json()
print(data)
```

### Android (Kotlin)
```kotlin
val client = OkHttpClient()
val request = Request.Builder()
    .url("https://tara567original.online/api/v1/results")
    .addHeader("X-API-Key", "YOUR_API_KEY")
    .build()

client.newCall(request).enqueue(object : Callback {
    override fun onResponse(call: Call, response: Response) {
        val json = response.body?.string()
        // Parse JSON
    }
    override fun onFailure(call: Call, e: IOException) { }
})
```
