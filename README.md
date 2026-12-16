# معرض أعمال أحمد بدران — Ahmed Badran Portfolio

الموقع الشخصي ومعرض أعمال **أحمد بدران**، مصمم واجهات وتجربة المستخدم (UX/UI).
يعرض الموقع نبذة تعريفية، منهجية العمل، دراسات حالة لثلاثة مشاريع مختارة، ووسائل التواصل المباشرة.

🔗 **الموقع الحي:** [ahmedbadran.site](https://ahmedbadran.site/)

---

## المحتوى

- **نبذة عني:** تعريف مختصر ومجالات التركيز والاهتمام.
- **الإحصائيات:** سنوات الخبرة، العملاء، والمشاريع المكتملة (يمكن إظهارها/إخفاؤها من `src/config.ts`).
- **منهجية العمل:** أربع خطوات للتصميم من البحث حتى النماذج التفاعلية.
- **المشاريع:** ثلاثة مشاريع (ملعبي، ثروة، سكني) مع مودال تفاصيل لكل مشروع يحتوي معرض صور، التحديات، والحلول.
- **التواصل:** البريد الإلكتروني (نسخ بنقرة واحدة)، واتساب، LinkedIn، Behance، X، GitHub، وإنستجرام.

## التقنيات

- [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- [Vite 6](https://vite.dev/)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Motion](https://motion.dev/) للأنيميشن
- [Lucide React](https://lucide.dev/) للأيقونات
- خط **ثمانية** (Thmanyah Serif Text) مستضاف محلياً داخل `src/assets/fonts`

## التشغيل المحلي

**المتطلبات:** Node.js 18+

```bash
npm install
npm run dev      # تشغيل محلي على http://localhost:3000
npm run build    # بناء نسخة الإنتاج في dist/
npm run preview  # معاينة نسخة الإنتاج
npm run lint     # فحص TypeScript
```

## النشر

الموقع يُنشر على **GitHub Pages** من الفرع `gh-pages` مع الدومين المخصص `ahmedbadran.site` (الملف `public/CNAME`).

```bash
npm run deploy   # يبني المشروع ويرفعه على فرع gh-pages
```

بعد أي تعديل محتوى، ارفع التغييرات أولاً على `main` ثم نفّذ `npm run deploy`.

## هيكل المشروع

```
public/                  ملفات ثابتة (CNAME، robots، sitemap، favicons، og-image، 404)
src/
  App.tsx                الصفحة الرئيسية وكل الأقسام والمودال
  Maintenance.tsx        صفحة الصيانة (تُفعّل من config.ts)
  data.ts                كل المحتوى: البيانات الشخصية، المشاريع، التواصل
  config.ts              مفاتيح التحكم (وضع الصيانة، إظهار الإحصائيات)
  types.ts               تعريفات الأنواع
  index.css              إعدادات Tailwind والخطوط
  assets/
    fonts/               خطوط ثمانية (woff2)
    images/              صور المشاريع وصورة البروفايل
index.html               وسوم SEO وOpen Graph وSchema.org
```

## التعديل على المحتوى

كل النصوص والروابط والصور موجودة في `src/data.ts`:

- `designerInfo` — الاسم، المسمى، النبذة، رابط السيرة الذاتية، الصورة.
- `statsData` — أرقام الإحصائيات.
- `methodologySteps` — خطوات منهجية العمل.
- `projectsData` — المشاريع (العنوان، الوصف، التحدي، الحل، الصور، الروابط، الوسوم).
- `contactInfo` — اسم المستخدم، واتساب، البريد الإلكتروني.

## التواصل

- **البريد:** ahmedalibadran6@gmail.com
- **GitHub:** [@ahmedbadranz](https://github.com/ahmedbadranz)
- **Behance:** [@ahmedbadranz](https://www.behance.net/ahmedbadranz)
- **LinkedIn:** [@ahmedbadranz](https://www.linkedin.com/in/ahmedbadranz)
