# STARTUP CLUB | BULOQBOSHI

Buloqboshi tumani uchun o‘zbek tilidagi startup ekotizimi platformasi. React + Vite interfeysi, Express REST API va MongoDB/Mongoose persistent bazasidan foydalanadi.

## Talablar

- Node.js 20 yoki undan yangi versiya
- MongoDB 6+ (mahalliy server yoki MongoDB Atlas)

## O‘rnatish va ishga tushirish

1. Loyihaning ildizida `.env.example` faylidan `.env` nusxa yarating.
2. `MONGODB_URI` qiymatiga MongoDB ulanish manzilini, `JWT_SECRET`ga esa tasodifiy uzun maxfiy kalitni kiriting.
3. Birinchi super-admin hisobini avtomatik yaratish uchun `ADMIN_EMAIL` va kuchli `ADMIN_PASSWORD` belgilang.
4. `npm install`
5. Mahalliy ishlab chiqish: `npm run dev` (Vite `5173`, API `5000`).
6. Ishlab chiqarish build: `npm run build`; API: `npm start`.

API ishga tushishi uchun haqiqiy MongoDB ulanishi va JWT maxfiy kaliti kerak. Baza mavjud bo‘lmasa server ataylab start olmaydi; ulangan deb ko‘rsatuvchi soxta statistika yoki sinov ma’lumotlari yo‘q. Frontend Vite proxy orqali `/api` so‘rovlarini `localhost:5000` ga uzatadi.

## Asosiy sahifalar

- `/` — bosh sahifa va bazadan olinadigan statistika.
- `/startups`, `/startups/:id` — tasdiqlangan loyihalar katalogi va tafsilotlari.
- `/ariza` — validatsiyali loyiha arizasi.
- `/tadbirlar`, `/imkoniyatlar`, `/biz-haqimizda`.
- `/admin/login`, `/admin` — JWT bilan himoyalangan boshqaruv paneli, arizalarni ko‘rib chiqish, qaror, CSV eksport, tadbir/imkoniyat/startap CRUD, foydalanuvchilar va tahlil.

## Xavfsizlik va ma’lumotlar

- Parollar bcrypt bilan hash qilinadi; JWT rollar asosida himoyalangan marshrutlarni tekshiradi.
- Kirish va ariza yuborish endpointlarida tezlik cheklovi, Mongoose validatsiyasi va markazlashtirilgan xatolar boshqaruvi bor.
- Rollar: `super_admin`, `admin`, `mentor`, `user`. Dastlabki super-admin `.env` orqali o‘rnatiladi.
- Ruxsat etilgan brauzer manbasi `CLIENT_ORIGIN` orqali belgilanadi.

## Muhim API yo‘llari

- `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- `GET /api/public/stats`, `GET /api/startups`, `GET /api/events`, `GET /api/opportunities`
- Har bir tadbir `/tadbirlar/:id` alohida sahifasiga ega; ishtirokchilar shu sahifadan ism-familiya, telefon, yosh, maktab va rolini yuborib ro‘yxatdan o‘tadi. Startap asoschisi rolida loyiha nomi va sohasi ham kiritiladi.
- Tadbir posteri uchun admin panelidagi `Tadbir rasmi URL manzili` maydoniga rasmning to‘liq HTTPS havolasini kiriting. Admin tadbir kartasidan alohida sahifani ochishi va ishtirokchilar ro‘yxatini ko‘rishi mumkin.
- `POST /api/applications` — loyiha arizasi.
- `GET /api/admin/dashboard`, `GET /api/admin/analytics`, `GET /api/admin/applications/export`
- Admin CRUD: `/api/startups`, `/api/events`, `/api/opportunities`; ariza qarori `/api/admin/applications/:id/status`.
- Tadbir qatnashuvchilari: `POST /api/events/:id/register`, `GET /api/admin/events/:id/registrations`.
- `GET /api/health` — API va MongoDB ulanish holati.

Tadbirlar uchun avtorizatsiya qilingan foydalanuvchi `POST /api/events/:id/register` endpointidan foydalanadi. Mahsulotni internetga joylashdan oldin HTTPS, doimiy fayl saqlash xizmati va ishlab chiqarish muhitidagi `CLIENT_ORIGIN` sozlanishi kerak.
