<div align="center">

# صيانة · Siyana

**Maintenance system: work orders, preventive schedule and asset tree**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/siyana) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Siyana screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**صيانة الأصول والمرافق** · 2026

نموذج تفاعلي لإدارة صيانة المباني: من استقبال البلاغ وإسناده إلى الفني، ثم تنفيذه وصرف قطع الغيار، حتى إغلاقه بتقرير. ويمكن البدء بأصولك وفنييك.

**المشكلة:** تضيع البلاغات بين المكالمات والرسائل، ولا يعرف المشرف أي أمر يوشك أن يتجاوز مهلته.

**الحل:** لوحة واحدة ترتب الأوامر بحسب قرب انتهاء مهلتها، وتربط كل أمر بأصله وقطعه وفنيه، وتصدرها ملف CSV.

### أبرز المزايا

- شارة عد تنازلي لكل أمر تتغير حالتها عند قرب انتهاء المهلة أو تجاوزها
- دورة أمر العمل كاملة من البلاغ إلى الإغلاق بتقرير، مع نسخ نص الأمر للفني
- تقويم للصيانة الوقائية يحول العمل المجدول إلى أمر عمل
- شجرة أصول بالمواقع والمناطق مع سجل الأوامر لكل أصل
- شاشة فني بحجم الهاتف لبدء المهمة وصرف قطع الغيار من المخزن

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
