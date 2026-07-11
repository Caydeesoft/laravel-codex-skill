# Brand File Specification

Projects should expose a file named:

brand.json

Example:

```json
{
  "name": "CommHub",
  "logo": "/images/logo.svg",
  "favicon": "/favicon.ico",
  "colors": {
    "primary": "#0057D9",
    "secondary": "#0F2B46",
    "accent": "#2FA8FF",
    "success": "#16A34A",
    "warning": "#F59E0B",
    "danger": "#DC2626",
    "background": "#F8FAFC",
    "surface": "#FFFFFF",
    "text": "#172B4D"
  },
  "font": "Inter",
  "radius": "12px",
  "spacing": 8
}
```

The skill should always prefer this file over inferred branding.

If a project exposes both `brand.json` and inferred styles from existing UI,
the explicit brand file wins.
