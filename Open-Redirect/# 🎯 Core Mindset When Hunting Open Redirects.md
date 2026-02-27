**Core_Mindset_When_Hunting_Open_Redirects.md**

```markdown
# 🎯 Core Mindset When Hunting Open Redirects

Open redirects are usually:
* Simple
* Parameter-based
* Caused by missing validation
* Sometimes underestimated (but chainable)

Your job is to find **user-controlled input that influences a redirect destination**.

---

# 🔎 1. Where to Look

## ✅ A. URL Parameters (Most Common)
Look for parameters like:

```
url=
redirect=
redirect_to=
next=
return=
return_to=
checkout_url=
continue=
dest=
destination=
r=
u=
go=
```

But don’t rely only on obvious names. As seen in the Shopify case:
* `domain_name=` was vulnerable.
* `checkout_url=` was vulnerable.
* Parameters may be non-obvious or single-letter.

👉 **Always test every parameter**, even if the name doesn’t suggest a redirect.

---

## 🌐 2. Understand How Redirects Work (Technical Clues)

### A. HTTP 3xx Status Codes

Check responses for:
* 301
* 302
* 303
* 307
* 308

Look at the:
```
Location: https://example.com
```

If the `Location` header reflects your input → 🚩 test further.

Use a proxy (Burp, OWASP ZAP) and inspect:
* Response headers
* Location header
* Reflected parameters

---

## 🧪 3. Testing Techniques

### 🔹 1. Direct External URL Injection

Replace parameter value with:
```
https://attacker.com
http://attacker.com
//attacker.com
```

If it redirects → confirmed open redirect.

---

### 🔹 2. Protocol Bypass Attempts

Sometimes filters block `http://`, so try:
```
https://attacker.com
//attacker.com
\/\/attacker.com
```

---

### 🔹 3. Partial Control Exploitation (Important – Shopify #2 Lesson)

If the site appends your input to its own domain:

Example:
```
http://mystore.myshopify.com/account/login?checkout_url=.attacker.com
```
Result:
```
http://mystore.myshopify.com.attacker.com/
```

🔑 **Key Insight:** DNS resolves from right to left. So:

```
mystore.myshopify.com.attacker.com
```
Resolves to:
```
attacker.com
```

**Characters to Try:**
* `.`
* `@`
* `//`
* `%2e`
* `%40`
* `\`
* Encoded payloads

If you only control part of the URL → try breaking context.

---

## 🧱 4. Hardcoded Prefix Bypass Testing

If backend builds URLs like:
```
https://trusted.com/ + user_input
```
Test:
```
.attacker.com
@attacker.com
//attacker.com
```
Because:
```
https://trusted.com@attacker.com
```
Actually resolves to:
```
attacker.com
```

---

# 🧠 5. Look Beyond Parameters

Open redirects also happen via:

---

## 🏷 A. HTML Meta Refresh

Example:
```html
<meta http-equiv="refresh" content="0; url=https://example.com">
```

If you can control the `content` attribute → possible redirect.

---

## 💻 B. JavaScript Redirects (DOM-Based)

Look for:
```javascript
window.location =
window.location.href =
window.location.replace()
document.location =
```

If these use:
* `location.search`
* `location.hash`
* user input

You might have **DOM-based open redirect**.

---

# 🔗 6. Third-Party Services (HackerOne + Zendesk Lesson)
This is VERY important.

From the HackerOne case:
* HackerOne trusted Zendesk URLs.
* Zendesk allowed cross-account redirects.
* Attacker injected JS inside Zendesk.
* Result → redirect to evil site.

🔑 Key lesson:
> Always check what external services the target uses.

Examples:
* Zendesk
* OAuth providers
* Payment gateways
* SSO services
* CDN redirects

Test:
* Interstitial bypass
* Trusted subdomain bypass
* Redirect chaining

---

# ⚠️ 7. Interstitial Page Bypass

Some sites show:
> “You are leaving example.com”

Try:
* Using trusted subdomains
* Chaining through trusted services
* Encoding tricks
* Double redirects

If you can bypass warning page → higher impact.

---

# 💥 8. Think About Impact (Important for Bounty)

Open redirects alone = low severity. But chain them with:
* Phishing
* OAuth token theft
* Account takeover flows
* Password reset poisoning
* Malware delivery
* SSO misconfiguration

Higher impact = higher bounty.

---

# 📚 Lessons From the 3 Reported Cases

## 🛍 Shopify Theme Install

✔ Simple parameter (`domain_name`)\
✔ No validation\
✔ Redirected offsite

**Lesson:** Sometimes it's as simple as changing a domain parameter.

---

## 🛍 Shopify Login

✔ Only partial control\
✔ Used dot (`.`) to change DNS resolution\
✔ Right-to-left DNS behavior exploited

**Lesson:** Even limited control can break redirect logic.

---

## 🏆 HackerOne + Zendesk

✔ Trusted third-party integration\
✔ Interstitial bypass\
✔ JS redirect\
✔ Combined vulnerability

**Lesson:** Chain weaknesses together. Always test third-party integrations.

---

# 🧭 Practical Workflow When Hunting

1. Crawl the site.
2. Monitor proxy for:
    * 3xx responses
    * Location headers
3. Identify parameters.
4. Test each parameter with:
    * Full external URL
    * `//attacker.com`
    * `.attacker.com`
    * `@attacker.com`
5. Test encoded variations.
6. Check JS files for:
    * window.location
    * document.location
7. Investigate third-party services.
8. Try bypassing interstitial pages.
9. Think about chaining.

---

# 🧨 Advanced Hunting Tips

* Test redirect parameters during:
    * Login
    * Logout
    * OAuth
    * Checkout
    * Password reset
    * Email verification
* Check mobile versions (`m.site.com`)
* Check subdomains
* Check staging environments
* Try open redirect inside 404 pages
* Test JSON responses (API-based redirects)

---

# 🧩 Red Flags Checklist

✔ Parameter value appears in Location header\
✔ You control part of final URL\
✔ Response returns 3xx status\
✔ JS modifies window.location using user input\
✔ Meta refresh contains user input\
✔ Third-party service redirects without validation\
✔ DNS resolution changes with dot injection

---

# 🚀 Final Advice as a Hunter

Open redirects are:
* Easy to miss
* Often ignored
* Powerful when chained

The difference between beginner and expert is:

👉 Beginners stop after finding redirect.\
👉 Experts ask: **"How can I weaponize this?"**
```