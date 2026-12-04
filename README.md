# UniteX
# 🚀 UniteX Ecosystem (`unitex-ecosystem`)

> **Startaplar, dasturchilar, dizaynerlar va investorlarni bitta nuqtada birlashtiruvchi modulli Super App ekotizimi.**  
> *G‘oyadan tayyor jamoagacha, MVP’dan sarmoya va B2B buyurtmalargacha.*

---

## 1. Ekotizim Arxitekturasi

UniteX **Modulli Monolit** tamoyili asosida qurilgan bo‘lib, kelajakda yuqori yuklamali qismlarni (real-time chat, AI matching) alohida mikroservislarga ajratish imkonini beradi.

```mermaid
graph TD
    Org["🏢 unitex-ecosystem (GitHub)"]
    
    Org --> GH[".github<br/>(Shablonlar, CI, README)"]
    Org --> BE["⚙️ core-backend<br/>(Python / FastAPI)"]
    Org --> WEB["🌐 web-platform<br/>(Next.js / TypeScript)"]
    Org --> MOB["📱 mobile-app<br/>(Flutter / Dart)"]
    Org --> INF["🛠️ infra / docs<br/>(Docker, CI, ADR, Diagrammalar)"]

    BE <-->|"REST + OpenAPI kontrakt"| WEB
    BE <-->|"REST + OpenAPI kontrakt"| MOB

    BE --> PG[("🐘 PostgreSQL<br/>(Asosiy ma'lumotlar)")]
    BE --> RD[("⚡ Redis<br/>(Kesh & Pub/Sub)")]

    RD --> WRK["🔄 Background Worker<br/>(GitHub Sync)"]
    RD --> RT["💬 realtime-service (Go)<br/>(2-bosqich: Chat Gateway)"]
📦 Repozitoriylar Tuzilmasi
.github — Tashkilot profili, Issue/PR shablonlari va umumiy CI/CD qoidalari.

core-backend — Asosiy biznes mantiq, autentifikatsiya, matching va REST API.

web-platform — Next.js asosidagi veb-platforma va admin panel.

mobile-app — Flutter (iOS / Android) mobil ilovasi.

realtime-service (2-bosqich) — Go tilida yozilgan mustaqil WebSocket chat shlyuzi.

docs — Tizim arxitekturasi, ADR (Architecture Decision Records) va OpenAPI spetsifikatsiyalari.

2. Texnologik Stek va Vazifalar Taqsimoti
Texnologiya / Til	Qo‘llaniladigan qism	Asosiy texnik maqsad va amaliyot
Python (FastAPI)	core-backend, GitHub sync worker	Clean Architecture, asinxron dasturlash (async/await), unit va integratsion testlash (pytest).
PostgreSQL (SQL)	Asosiy ma'lumotlar bazasi	Normallashtirilgan sxema, migratsiyalar (alembic), indekslar, CTE, Window funksiyalar va EXPLAIN tahlili.
TypeScript	web-platform (Next.js)	OpenAPI asosida type-safe API klient, SSR (Server-Side Rendering) va zamonaviy UI.
Go (Golang)	realtime-service (Chat Gateway)	Yuqori konkurentlik (goroutines), WebSocket ulanishlar va Redis Pub/Sub.
Dart (Flutter)	mobile-app	Kross-platforma mobil interfeys (iOS/Android) va State Management.
Bash / Docker	infra, CI/CD	Konteynerizatsiya (Docker Compose), GitHub Actions avtomatizatsiyasi va Linux serverga deploy.
C / C++ (ixtiyoriy)	unitex-cli	Tizim monitoringi yoki tezkor CLI vositasi (vaqtga qarab).
3. core-backend Papka Tuzilmasi (Clean / Modular Architecture)
Plaintext
core-backend/
├── pyproject.toml            # Loyiha bog'liqliklari va linter sozlamalari (ruff, mypy)
├── docker-compose.yml        # Lokal muhit: API + PostgreSQL + Redis
├── Dockerfile                # Production konteyner obrazi
├── alembic/                  # Ma'lumotlar bazasi migratsiyalari
├── src/
│   └── unitex/
│       ├── main.py           # FastAPI ilova nuqtasi va routerlarni ulash
│       ├── config.py         # Muhit o'zgaruvchilari (Pydantic Settings)
│       ├── shared/           # Umumiy komponentlar: db, security, errors, events
│       └── modules/
│           ├── identity/     # Users, Auth, GitHub OAuth2, JWT (RBAC)
│           ├── profiles/     # Foydalanuvchi profillari va tasdiqlangan ko'nikmalar
│           ├── projects/     # Startap loyihalar, bo'sh rollar va arizalar
│           ├── reputation/   # Sharhlar (reviews) va ishonch reytingi (Karma)
│           └── matching/     # Loyiha va mutaxassisni moslashtirish (Scoring)
│               └── # Har bir modul ichida: domain/ | application/ | infrastructure/ | api/
└── tests/
    ├── unit/                 # Biznes mantiq testlari
    └── integration/          # API va ma'lumotlar bazasi testlari
⚠️ Arxitektura Qoidasi: Bir modul boshqa modulning ma'lumotlar bazasi jadvallariga to‘g‘ridan-to‘g‘ri murojaat qilmaydi — barcha aloqa faqat modulning application interfeysi (servislar/kontraktlar) orqali amalga oshiriladi. Bu kelajakda istalgan modulni alohida mikroservisga og‘riqsiz ajratishni ta'minlaydi.

4. Rivojlanish Yo‘l Xaritasi (Roadmap)
Loyiha qat'iy ketma-ketlikdagi bosqichlarga bo‘lingan. Har bir bosqich yakunida ishlaydigan va amalda ko‘rsatish mumkin bo‘lgan natija olinadi.

🔹 M0. Poydevor (Foundation)
Natija: Toza tashkilot tuzilmasi va yashil CI/CD konveyeri.

[ ] unitex-ecosystem tashkiloti, repozitoriylar va .github ichida Issue/PR shablonlari.

[ ] core-backend skeleti va Docker Compose (api, postgres, redis).

[ ] GitHub Actions CI sozlamalari (ruff, mypy, pytest).

[ ] README.md ichida tizim arxitekturasi diagrammasi.

🔹 M1. Identity (Autentifikatsiya va Xavfsizlik)
Natija: GitHub orqali xavfsiz kirish va rollar tizimi.

[ ] GitHub OAuth2 integratsiyasi.

[ ] JWT Access + Refresh Token Rotation mexanizmi.

[ ] users jadvali va RBAC (Role-Based Access Control) asosi.

[ ] Auth oqimi uchun integratsion testlar.

🔹 M2. Profil va Tasdiqlangan Ko‘nikmalar
Natija: GitHub statistikasi asosida avtomatik tasdiqlangan dasturchi profili.

[ ] profiles, skills, profile_skills ma'lumotlar bazasi jadvallari.

[ ] Background Worker: GitHub API orqali tillar, repozitoriylar va faollikni sinxronlash.

🔹 M3. Loyihalar va Arizalar Oqimi
Natija: To‘liq ishlaydigan "Jamoa yig‘ish" mexanizmi.

[ ] projects, project_roles, applications jadvallari va CRUD API.

[ ] Ariza holatlari boshqaruvi (pending ➔ accepted / rejected).

[ ] To‘liq hujjatlashtirilgan OpenAPI (Swagger) spetsifikatsiyasi.

🔹 M4. Reputatsiya va Matching v1
Natija: Ma'lumotlarga asoslangan "aqlli" moslashtirish tizimi.

[ ] reviews va manipulyatsiyaga qarshi himoyalangan Karma reyting formulasi.

[ ] SQL asosidagi qoidali moslashtirish (matching scoring algoritmi).

🔹 M5. Web-Platform (MVP Demo)
Natija: Foydalanuvchilar va investorlarga ko‘rsatish mumkin bo‘lgan jonli veb-ilova.

[ ] Next.js: GitHub orqali kirish, profil sahifasi, loyihalar lentasi va ariza yuborish.

[ ] Serverga deploy qilish va ochiq demo havolani ishga tushirish.

🔹 M6. Real-Time Servis (Go)
Natija: Ikkinchi dasturlash tilidagi mustaqil yuqori yuklamali servis.

[ ] Go tilida WebSocket Chat Gateway.

[ ] core-backend bilan umumiy JWT autentifikatsiya va Redis Pub/Sub integratsiyasi.

🔹 M7+. Ekotizim Kengayishi (Keyingi Shoxlar)
[ ] Mobile App: Flutter (iOS / Android) ilovasi.

[ ] Workspace: Jamoalar uchun ichki Kanban Task Tracker.

[ ] Legal & Venture: Raqamli ulush (Equity) shablonlari, B2B Squads birjasi va investorlar moduli.


---

### GitHub'da chiroyli ko‘rinishi uchun kichik maslahat:
GitHub **Mermaid** diagrammalarini (` ```mermaid ... ``` `) hech qanday qo‘shimcha dastursiz o‘zi chiroyli grafik sxemaga aylantirib ko‘rsatadi. Shuningdek, yo‘l xaritasidagi `- [ ]` belgilari GitHub’da bosiladigan **interaktiv checkbox** ko‘rinishida chiqadi — har bir bosqichni tugatganingda `- [x]` qilib belgilab borasan.
