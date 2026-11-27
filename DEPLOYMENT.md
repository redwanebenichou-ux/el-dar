# 🚀 نشر دار الخماسة على الإنترنت (GitHub + Vercel + Supabase)

## ⚠️ قبل النشر — 준비 واحد إلزامي

المشروع يحتاج **Supabase فعّالاً** قبل النشر على Vercel، لأن Vercel لا يحتفظ بالملفات بين النسخ.

### الخطوة 1 — Supabase: منح صلاحية الكتابة (30 ثانية)
افتح [SQL Editor](https://supabase.com/dashboard/project/avggfsffansngdidgzoh/sql/new) والصق وشغّل:

```sql
grant all on public.store_state to service_role;
```

(الجدول موجود بالفعل — فقط الصلاحية كانت مرفوضة. بعد هذا الأمر يعمل الحفظ على السحابة.)

### الخطوة 2 — GitHub
1. سجّل دخولك على github.com → New repository → اسم: `dar-el-khamasa` → **Private** → Create
2. في مشروعك المحلي نفّذ (استبدل USERNAME باسمك):

```bash
git remote add origin https://github.com/USERNAME/dar-el-khamasa.git
git push -u origin main
```

## 🌐 النشر على Vercel

1. سجّل دخولك على [vercel.com](https://vercel.com/new) → **Add New Project** → Import `USERNAME/dar-el-khamasa`
2. Framework: **Next.js** (يُكتشف تلقائياً) → Deploy
3. بعد أول نشر، اذهب إلى **Settings → Environment Variables** وضع هذه القيم (من ملف `.env.local` لديك — أو أنشئها):

| المفتاح | القيمة |
|---|---|
| `ADMIN_EMAIL` | بريد entering الإدارة |
| `ADMIN_PASSWORD` | كلمة مرور قوية جديدة |
| `SESSION_SECRET` | أي نص عشوائي طويل ≥ 32 حرفاً |
| `NEXT_PUBLIC_SUPABASE_URL` | `https://avggfsffansngdidgzoh.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `sb_publishable_...` (موجود في .env.local) |
| `SUPABASE_SERVICE_ROLE_KEY` | `sb_secret_...` (موجود في .env.local) |
| `DHD_API_TOKEN` | توكن DHD الخاص بك |
| `DHD_API_BASE_URL` | `https://api.dhd.dz` (افتراضي — Ewc) |
| `NEXT_PUBLIC_SITE_URL` | رابط Vercel النهائي (مثال: `https://dar-el-khamasa.vercel.app`) — needed for OG share cards |

4. أعد النشر (Redeploy) بعد إضافة المتغيرات
5. set `NEXT_PUBLIC_SITE_URL` to the final Vercel URL and redeploy once more (لبطاقات المشاركة)

## ✅ التحقق بعد النشر

- [ ] `https://YOUR-APP.vercel.app/p/abaya` تعمل وتظهر المنتج
- [ ] طلب جديد من الصفحة يظهر في `/admin/orders` فوراً
- [ ] الصور المرفوعة من الإدارة تظهر (تذهب Supabase Storage تلقائياً)
- [ ] تسجيل الدخول للإدارة يعمل بكلمة المرور الجديدة
- [ ] زر "إرسال إلى DHD" ينشئ شحنة حقيقية

## 🔁 تحديثات مستقبلية

أي تعديل في الكود → `git add -A && git commit -m "..." && git push` → Vercel ينشر تلقائياً (Auto-deploy).

## 🧯 في حال tavern

- إذا ظهرت أخطاء 500: اقرأ **Vercel → Deployments → Logs**
- تأكد أن `SUPABASE_SERVICE_ROLE_KEY` موجود في Vercel (بدونه يعمل النظام محلياً فقط وتضيع البيانات بين النسخ)
