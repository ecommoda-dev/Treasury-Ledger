<div dir="rtl" style="text-align: right;">

# Treasury-Ledger

![version](https://img.shields.io/badge/version-v1.0.1-blue)

أداة EcomModa لتأكيد توريد التحصيل للخزنة: موظف الخزنة بيكتب المبلغ اللي عدّه لكل جلسة تحصيل، والأداة بتقارنه بالمتوقع من D1 — مطابق بالقرش يتسجّل في دفتر append-only، وأي فرق التسجيل فيه ممنوع.

- **Worker وبس:** `index.js` + `wrangler.toml` — **الدفتر:** `schema.sql`. الواجهة في ريبو `Management-Center` (`Treasury-Ledger.html`).
- السياق الكامل والقرارات والمهام قبل النشر → [`CLAUDE.md`](CLAUDE.md)

```bash
npm test
```

آخر تحديث: 04-11-2026 — 09:40

</div>
