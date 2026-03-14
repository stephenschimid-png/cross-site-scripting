# Cross-Site Scripting (XSS) – PortSwigger Labs

This repository documents the XSS labs I have completed on PortSwigger Web Security Academy.

---

## 1️⃣ Reflected XSS into HTML context (Nothing Encoded)

### 🎯 Objective

Trigger JavaScript execution via the search functionality.

### 🔍 Vulnerability Type

Reflected Cross-Site Scripting (Reflected XSS)

### 🧠 Root Cause

User input from the search parameter was reflected directly into the HTML response without encoding.

Example vulnerable behavior:

```html
<div>
  USER_INPUT
</div>
```

If the application does not encode special characters, the browser interprets injected HTML as executable code.

### 💥 Payload Used

```html
<script>alert(1)</script>
```

Alternative payload:

```html
<img src=x onerror=alert(1)>
```

### 📌 Why It Worked

The application failed to encode user input before inserting it into the HTML response. The browser treated the injected `<script>` tag as legitimate code.

---

## 2️⃣ Stored XSS into HTML context (Nothing Encoded)

### 🎯 Objective

Submit a comment that executes JavaScript when the blog post is viewed.

### 🔍 Vulnerability Type

Stored Cross-Site Scripting (Stored XSS)

### 🧠 Root Cause

User-submitted comment content was stored in the database and rendered without output encoding.

Example vulnerable rendering:

```html
<div class="comment">
  USER_COMMENT
</div>
```

### 💥 Payload Used

```html
<script>alert(1)</script>
```

### 📌 Why It Worked

The application stored raw HTML input and later rendered it directly into the page. When users visited the page, the browser executed the injected script.

### ⚠️ Real-World Impact

Stored XSS can lead to:

* Session hijacking
* Account takeover
* Cookie theft
* Credential harvesting

---

## 3️⃣ DOM XSS in document.write sink using location.search

### 🎯 Objective

Trigger JavaScript execution by manipulating the URL.

### 🔍 Vulnerability Type

DOM-Based XSS

### 🧠 Source and Sink

* **Source:** `location.search`
* **Sink:** `document.write()`

Example vulnerable code:

```javascript
document.write(location.search);
```

### 💥 Payload Used

```
?search=<script>alert(1)</script>
```

### 📌 Why It Worked

The application used `document.write()` to insert data from `location.search` directly into the page. Since no sanitization was performed, the browser executed the injected script.

### 🔥 Key Difference

DOM XSS happens entirely in the browser. The server does not need to reflect or store the malicious input.

---

# 🧠 Core Learning

XSS occurs when:

* User input is treated as trusted code.
* Output encoding is missing.
* Input is inserted into HTML or JavaScript contexts without sanitization.

The fundamental issue is the failure to separate **data** from **executable code**.

---

# 🛡 Prevention

* Output encoding (HTML entity encoding)
* Context-aware escaping
* Avoid dangerous sinks (`innerHTML`, `document.write`)
* Use secure templating frameworks
* Content Security Policy (CSP)

---

# 📚 Platform

All labs completed on:
PortSwigger Web Security Academy

---

## 🧑‍💻 Author

Documented as part of practical web application security training.

