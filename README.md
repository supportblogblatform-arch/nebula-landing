# نيبولا — صفحة هبوط عربية

صفحة هبوط عربية RTL لمنصة نيبولا للتخزين السحابي، مبنية بـ Astro + TypeScript + Tailwind CSS v4 + أيقونات Lucide.

## التشغيل
```bash
npm install
npm run dev      # تطوير محلي
npm run build    # بناء الإنتاج في dist/
npm run preview  # معاينة البناء
```

## النشر على Vercel
1. ارفع المشروع إلى GitHub ثم استورده في Vercel، أو شغّل `npx vercel` من مجلد المشروع.
2. إعدادات البناء الافتراضية تكفي: Build Command ‏`npm run build` وOutput Directory ‏`dist`.
3. لربط الدومين: Vercel > Project > Settings > Domains، أضف الدومين واتبع تعليمات DNS المعروضة هناك.

## ملاحظات
- أزرار التسجيل والدخول تربط بصفحات نيبولا الحقيقية.
- نموذج التواصل يتحقق محلياً ويعرض رسالة نجاح؛ ربطه بخادم بريد يحتاج نقطة API خاصة بك.
