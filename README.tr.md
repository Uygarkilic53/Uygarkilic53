<div align="center">
  <a href="./README.md">
    <img src="https://img.shields.io/badge/English-00599C?style=for-the-badge&logo=google-translate&logoColor=white" alt="English"/>
  </a>
  <a href="./README.tr.md">
    <img src="https://img.shields.io/badge/T%C3%BCrk%C3%A7e-C8102E?style=for-the-badge&logo=google-translate&logoColor=white" alt="Turkish"/>
  </a>
</div>

# Uygar Kılıç

**Full Stack & Backend Geliştirici**

Backend mimarileri, gerçek zamanlı sistemler, REST API'ler, veritabanı performansı ve üçüncü parti servis entegrasyonlarına odaklanarak ölçeklenebilir web ve mobil uygulamalar geliştiriyorum.

Ana teknoloji yığınım **TypeScript, Node.js, Next.js, React, Vue.js ve Go** üzerine kurulu; ürünleri ilk sistem tasarımından konteynerleştirme, yük testi ve canlıya alma aşamalarına kadar uçtan uca geliştiriyorum.

---

## Teknoloji Yığını

### Programlama Dilleri

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white&style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![C](https://img.shields.io/badge/C-283593?logo=c&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white&style=for-the-badge)
![C#](https://img.shields.io/badge/C%23-68217A?logo=csharp&logoColor=white&style=for-the-badge)

### Frontend & Mobil

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=next.js&logoColor=white&style=for-the-badge)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white&style=for-the-badge)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white&style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=for-the-badge)

### Backend & Gerçek Zamanlı Sistemler

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white&style=for-the-badge)
![Express.js](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white&style=for-the-badge)
![Fastify](https://img.shields.io/badge/Fastify-000000?logo=fastify&logoColor=white&style=for-the-badge)
![Go Fiber](https://img.shields.io/badge/Go_Fiber-00ACD7?logo=go&logoColor=white&style=for-the-badge)
![Go Echo](https://img.shields.io/badge/Go_Echo-00ACD7?logo=go&logoColor=white&style=for-the-badge)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white&style=for-the-badge)
![REST API](https://img.shields.io/badge/REST_API-02569B?style=for-the-badge)

### Veritabanları & Önbellekleme

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white&style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white&style=for-the-badge)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white&style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=for-the-badge)
![Microsoft SQL Server](https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?logo=microsoftsqlserver&logoColor=white&style=for-the-badge)

### DevOps, Test & Araçlar

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=for-the-badge)
![k6](https://img.shields.io/badge/k6-7D64FF?logo=k6&logoColor=white&style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white&style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?logo=postman&logoColor=white&style=for-the-badge)

---

## Öne Çıkan Projeler

### Traceline — Gerçek Zamanlı Çok Kiracılı (Multi-Tenant) Görev Takip Platformu

Eşzamanlı ekip çalışması, sıkı kiracı izolasyonu ve gerçek zamanlı pano senkronizasyonu için geliştirilmiş, Linear esintili çok kiracılı bir Kanban ve görev takip platformu.

**Temel özellikler:**

- Birleşik (composite) PostgreSQL yabancı anahtarları ve rol tabanlı erişim kontrolü (RBAC) ile güçlendirilmiş çalışma alanı ve proje izolasyonu
- Go WebSocket Hub, Redis Pub/Sub dağıtımı ve tek kullanımlık Redis WebSocket biletleri ile gerçek zamanlı Kanban pano senkronizasyonu
- Otomatik sütun yeniden dengelemeli kesirli indeksleme (fractional indexing) sürükle-bırak yapısı, WIP limitleri ve İyimser Eşzamanlılık Kontrolü (OCC — `409 Conflict` kurtarma)
- Argon2id parola özetleme ve yeniden kullanım tespitli (reuse detection) HttpOnly refresh token rotasyonu ile özel kimlik doğrulama
- Sprint döngüleri (Cycles), düzenlenebilir yorumlar, değiştirilemez çalışma alanı/görev denetim kayıtları, telemetri metrikleri ve global `Cmd+K` komut paleti

**Teknolojiler:** Go (Echo), Vue 3, TypeScript, Pinia, PostgreSQL, Redis, WebSockets, Tailwind CSS, Docker

[Depoyu Görüntüle](https://github.com/Uygarkilic53/TraceLineWeb)

---

### VeloStream — Polyglot Canlı Yayın Platformu

Temel API iş akışlarını yüksek eşzamanlılıklı gerçek zamanlı iş yüklerinden ayırmak için polyglot backend mimarisiyle tasarlanmış Twitch tarzı canlı yayın web uygulaması.

**Temel özellikler:**

- Kimlik doğrulama ve REST API'ler için Node.js (Fastify), yüksek eşzamanlılıklı gerçek zamanlı işlemler için Go (Fiber) kullanan polyglot mikroservis mimarisi
- Canlı yayın akışları ve gerçek zamanlı izleyici etkileşimi
- PostgreSQL ile ilişkisel veri modelleme
- Konteynerleştirilmiş geliştirme ortamı ve k6 ile yük/duman testi akışı

**Teknolojiler:** Go (Fiber), Node.js (Fastify), React, PostgreSQL, Docker, k6

[Depoyu Görüntüle](https://github.com/Uygarkilic53/VeloStreamWeb)

---

### CHATUKMOBILE — Gerçek Zamanlı Mobil Mesajlaşma Uygulaması

Önbellekleme ve yerel çevrimdışı kalıcılık desteğiyle hızlı ve güvenilir iletişim için tasarlanmış çapraz platform mobil mesajlaşma uygulaması.

**Temel özellikler:**

- Gerçek zamanlı mesajlaşma mimarisi
- Düşük gecikmeli veri erişimi için Redis önbellekleme katmanı
- Çevrimdışı öncelikli (offline-first) mesaj depolama için yerel SQLite kalıcılığı
- React Native ile geliştirilmiş çapraz platform mobil arayüz
- Ölçeklenebilir Node.js backend API

**Teknolojiler:** React Native, Node.js, Redis, SQLite, WebSockets

[Depoyu Görüntüle](https://github.com/Uygarkilic53/CHATUKMOBILE)

---

### E-Ticaret Yönetim Platformu

Birden fazla e-ticaret mağazasını ve pazaryerini tek bir operasyonel çalışma alanında birleştirmek için tasarlanmış merkezi çok kanallı SaaS platformu.

**Temel özellikler:**

- Çoklu mağaza ürün, sipariş, stok ve müşteri senkronizasyonu
- Pazaryeri, e-ticaret ve kargo firması API entegrasyonları
- Şifrelenmiş API anahtarı ve kimlik bilgisi yönetimi
- Rol tabanlı erişim kontrolü, denetim kayıtları (audit log) ve KPI panoları
- Gönderi yönetimi ve otomatik arka plan iş akışları

**Entegrasyonlar:** Shopify, Amazon, BigCommerce, WooCommerce, Trendyol, Hepsiburada, İkas, PrestaShop, IdeaSoft ve Kargomucuz.

**Teknolojiler:** Next.js, TypeScript, Node.js, Express.js, MongoDB, REST API

---

### CinemaHall — Sinema Rezervasyon Platformu

Ayrı kullanıcı ve yönetici panelleri ile yapay zeka destekli öneri akışına sahip tam yığın sinema rezervasyon uygulaması.

**Temel özellikler:**

- JWT tabanlı kimlik doğrulama ve rol bazlı yetkilendirme
- Gerçek zamanlı rezervasyon akışına sahip etkileşimli salon ve koltuk seçimi
- Film, salon ve rezervasyon yönetimi için yönetici panoları
- Gemini AI destekli sinema asistanı
- MongoDB kalıcılığına sahip REST API backend

**Teknolojiler:** React, Node.js, Express.js, MongoDB, Mongoose, JWT, Tailwind CSS, Gemini API

[Depoyu Görüntüle](https://github.com/uygarkilic53/cinemahallMERN)

---

## Odak Alanlarım

- Full-stack web ve çapraz platform mobil geliştirme
- Polyglot backend mimarileri (Node.js & Go)
- REST API tasarımı, mikroservisler ve üçüncü parti pazaryeri entegrasyonları
- Gerçek zamanlı sistemler (WebSockets / Socket.IO) ve önbellekleme stratejileri (Redis)
- İlişkisel ve NoSQL veritabanı tasarımı (PostgreSQL, MongoDB, SQLite)
- Konteynerleştirme, Linux ortamları ve performans testleri (Docker, k6)
- SaaS platformları, yönetim panoları ve temiz, sürdürülebilir kod

---

## GitHub İstatistikleri

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=uygarkilic53&show_icons=true&theme=tokyonight" alt="GitHub Stats" height="180px"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=uygarkilic53&layout=compact&theme=tokyonight" alt="Top Languages" height="180px"/>
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=uygarkilic53&theme=tokyonight" alt="GitHub Streak" height="180px"/>
</p>

---

## İletişim

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=for-the-badge)](https://www.linkedin.com/in/uygar-k%C4%B1l%C4%B1%C3%A7-5700761a9/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=for-the-badge)](mailto:uygarkilic1@gmail.com)

---

<p align="center">
  <i>Modern web ve backend teknolojileriyle pratik, ölçeklenebilir yazılımlar geliştiriyorum.</i>
</p>
