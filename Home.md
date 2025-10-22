# 🧭 DVEA Versioning Policy

DVEA uses a simplified **MAJOR.MINOR** versioning scheme for clarity and ease of use.

## 📦 Format


| Segment | Meaning | Example |
|----------|----------|----------|
| **MAJOR** | Major architectural or framework changes | `1.0 → 2.0` |
| **MINOR** | New vulnerabilities, labs, or improvements | `1.0 → 1.1` |

---

## 🚀 Rules

- **Increase MAJOR** when breaking or structural changes occur (new Electron base, redesigned lab framework, etc.).  
- **Increase MINOR** when new vulnerabilities, exploit modules, or documentation updates are added.  
- Every release must update `CHANGELOG.md` and tag GitHub with `vMAJOR.MINOR`.  

---

## 🧪 Pre-Releases

Use suffixes for non-final builds:

- `1.1-beta` — Beta version for testing  
- `1.1-rc` — Release candidate  
- `1.1-dev` — Internal development snapshot  

---

## ✅ Summary

- Versions follow the **major.minor** pattern (e.g., `1.1`, `1.2`, `2.0`).  
- Each version should represent a meaningful milestone.  
- Keep changelog and tags consistent across all releases.
