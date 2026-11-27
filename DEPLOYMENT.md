# نشر دار الخماسة — GitHub + Vercel + Supabase

## مهم قبل النشر

- لا ترفع `.env.local` أو `.data/db.json` أو مجلد `.git` القديم.
- لا ترفع `node_modules` أو `.next` أو ملفات السجل.
- `.data/db.json` قد يحتوي بيانات زبائن وطلبات وتوكنات؛ احتفظ به محلياً كنسخة احتياطية.
- هذه النسخة تحتوي ملف `.env.example` بقيم توضيحية فقط. ضع القيم الحقيقية في Vercel Environment Variables.
- لا تدفع المستودع القديم إلى GitHub: تاريخ Git السابق احتوى ملف `.env.example` ببيانات دخول. أنشئ مستودعاً جديداً من هذه النسخة النظيفة.

## 1) تجهيز Supabase

في Supabase افتح مشروعك ثم **SQL Editor → New query**، وشغّل:

```sql
create table if not exists public.store_state (
  id text primary key,
  data jsonb not null,
  updated_at timestamptz default now()
);

alter table public.store_state enable row level security;
grant all on table public.store_state to service_role;
```

الكود يستخدم جدول `store_state` لتخزين حالة المتجر كوثيقة JSONB. لا تشغّل `0001_init.sql` لهذا المسار؛ فهو مخطط علائقي منفصل لا تستخدمه طبقة التخزين الحالية.

يُنشئ التطبيق حاوية Supabase Storage باسم `product-images` عند أول رفع صورة، باستخدام المفتاح السري من الخادم.

## 2) متغيرات Vercel

أضف هذه المتغيرات في **Vercel → Project → Settings → Environment Variables** (لـ Production، وأيضاً Preview إذا أردت):

| المتغير | القيمة |
|---|---|
| `ADMIN_EMAIL` | بريد الإدارة الذي تختاره |
| `ADMIN_PASSWORD` | كلمة مرور قوية وفريدة |
| `SESSION_SECRET` | قيمة عشوائية طويلة لا تقل عن 32 حرفاً |
| `NEXT_PUBLIC_SUPABASE_URL` | رابط مشروع Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | مفتاح Supabase السري للخادم فقط؛ لا تضف `NEXT_PUBLIC_` |
| `NEXT_PUBLIC_SITE_URL` | رابط الموقع النهائي على Vercel |
| `DHD_API_BASE_URL` | `https://api.dhd.dz` إذا كان هذا هو عنوان API المعتمد لحسابك |
| `DHD_API_TOKEN` | توكن DHD؛ اتركه فارغاً إلى حين التحقق من وثائق DHD |
| `DHD_SANDBOX` | `true` للاختبار أو `false` للإنتاج بعد التحقق |

الكود الحالي لا يستخدم `NEXT_PUBLIC_SUPABASE_ANON_KEY`، لذلك لا يلزم إضافته لهذا المسار.

## 3) البيانات الحالية والصور

**البيانات المحلية لا تنتقل تلقائياً إلى Supabase.** عند تشغيل نسخة Vercel بدون صف `current` في `store_state`، قد يبدأ التطبيق ببيانات افتراضية. قبل فتح المتجر للزبائن، تأكد من ترحيل قاعدة البيانات المحلية المطلوبة إلى صف `id = current` في Supabase، ومن نقل أي ملفات صور محلية مستخدمة إلى Storage. لا ترفع ملف `.data/db.json` إلى GitHub.

## 4) GitHub Desktop (بدون أوامر Terminal)

1. فك ضغط `Khamasa_GitHub_Ready.zip` في مجلد جديد.
2. افتح GitHub Desktop.
3. اختر **File → Add Local Repository** وحدد المجلد الجديد. إذا طلب إنشاء مستودع، وافق على إنشاء مستودع جديد في هذا المجلد.
4. اكتب رسالة Commit مثل `Prepare Dar El Khamasa for deployment` ثم **Commit to main**.
5. اختر **Publish repository**، وفعّل **Keep this code private**، ثم انشره.

## 5) Vercel

1. افتح Vercel واختر **Add New → Project**.
2. استورد المستودع الجديد من GitHub.
3. اترك Framework على **Next.js** وأمر البناء الافتراضي `npm run build`.
4. أضف متغيرات البيئة المذكورة أعلاه قبل النشر.
5. اضغط **Deploy**، ثم اختبر تسجيل دخول الإدارة وصفحة المنتج وإنشاء طلب تجريبي.
6. لا ترسل طلباً حقيقياً إلى DHD قبل التأكد من وضع Sandbox وإعدادات API.

## 6) تحديث الموقع

بعد تعديل الملفات، افتح GitHub Desktop، أنشئ Commit ثم **Push origin**. سيبدأ Vercel نشر تحديث جديد تلقائياً.
