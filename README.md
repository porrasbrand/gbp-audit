# GBP Audit Project

> Sanitized public version; client data and infrastructure details replaced with fictional examples.

Audit and correction of Google Business Profile optimization guidelines and client reports.

## Purpose

Our Master GBP Optimization Guide and client audit reports contain outdated advice due to rapid changes in Google's features and policies throughout 2025-2026.

This project documents:
1. **What's wrong** in our existing guidelines
2. **What changed** at Google
3. **How to fix** our recommendations

## Critical Findings

| Feature | Status | Impact |
|---------|--------|--------|
| Q&A Section | **DISCONTINUED** Dec 2025 | Remove from all guides |
| GBP Messaging/Chat | **DISCONTINUED** July 2024 | Remove from all guides |
| Call History | **DISCONTINUED** July 2024 | Remove from all guides |
| Quote Requests | **DISCONTINUED** July 2024 | Remove from all guides |

## Documents

### Guides
- `docs/master-gbp-optimization-guide-ORIGINAL.html` - Master GBP Optimization Guide (original version)
- `docs/master-gbp-optimization-guide-UPDATED.html` - Master GBP Optimization Guide (corrected 2026 version)
- `clients/sample-acme-hvac/` - Fictional sample audit report showing the report structure

### Local Files
- `docs/MASTER-GUIDELINE-CORRECTIONS.md` - Source markdown
- `docs/MASTER-GUIDELINE-CORRECTIONS.html` - Generated HTML

## Key Corrections

### 1. Q&A Strategy → Website FAQ Strategy
**Old:** Seed 10-15 Q&As directly on GBP
**New:** Create FAQ page on website with schema markup; Google AI pulls from there

### 2. Messaging → Alternative Channels
**Old:** Enable GBP messaging, earn "responsive" badge
**New:** Use phone, website forms, or WhatsApp integration (new 2025 feature)

### 3. Categories: 10 → 5-6 max
**Old:** Use up to 10 categories
**New:** Best practice is 5-6 maximum for better rankings

### 4. Review Responses Now Moderated
**Old:** Responses appear immediately
**New:** Google moderates responses (10 min to 30 days delay possible)

## Affected Client Reports

Reports that need updating:
- Acme HVAC (fictional example; Q&A section)
- Beta Plumbing (fictional example; Q&A + messaging sections)
- Any other reports using the Master Guide template

## Project Structure

```
gbp-audit/
├── README.md
├── docs/
│   ├── MASTER-GUIDELINE-CORRECTIONS.md
│   └── (additional docs)
└── clients/
    └── sample-acme-hvac/   (fictional sample report)
```

## Next Steps

1. [ ] Update Master GBP Optimization Guide HTML
2. [ ] Update Acme HVAC audit report
3. [ ] Update Beta Plumbing brief
4. [ ] Create new FAQ schema implementation guide
5. [ ] Notify clients of strategy changes

---

**Created:** February 2026
**Maintainer:** Manuel Porras


## Author

Manuel Porras — AI Agent Engineer · [manuelporras.com](https://manuelporras.com)
