# Production HTTP Security Headers Hardening Guide (2027)

Copy-paste security header configurations maintained by [Scantra Security](https://getscantra.com/) for passing **SOC 2 Type II**, **ISO 27001**, **Google CASA Tier 2**, **Shopify App Store**, and enterprise VAPT reviews.

> **Test Your Live Domain in 3 Seconds (Free, No Signup):**
> - [HTTP Security Headers Checker (A+ to F Grade)](https://getscantra.com/security-headers-checker)
> - [All Free Application Security Tools](https://getscantra.com/free-security-tools)
> - [VAPT & Penetration Testing Cost Estimator](https://getscantra.com/vapt-cost-estimator)

---

## Recommended Baseline Headers
```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; upgrade-insecure-requests
```

*(For Shopify embedded apps, replace `frame-ancestors 'none'` with dynamic `frame-ancestors https://*.myshopify.com https://admin.shopify.com` and check your setup with our free [Shopify App Pre-Review Security Grader](https://getscantra.com/shopify-app-security-checker).)*

## NGINX Snippet
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

## Cloudflare `_headers` File
```text
/*
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  X-Content-Type-Options: nosniff
  X-Frame-Options: DENY
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

### More Free Security Resources from Scantra Security
- [SOC 2 & ISO 27001 Pentest Readiness Checker](https://getscantra.com/soc2-iso27001-readiness-checker)
- [Interactive Redacted Sample VAPT Report](https://getscantra.com/sample-vapt-report)
- [State of Application, API & Shopify Security (2027 Report)](https://getscantra.com/state-of-application-security-report)
- [Transparent Manual Penetration Testing Pricing](https://getscantra.com/pricing)
