# ClinicDesk

نظام إدارة عيادة بأدوار (Admin / Doctor / Patient)، مبني بـ PHP (MVC) و MySQL وواجهة AdminLTE v3.

## Tech Stack
- PHP 8.2 + Apache
- MySQL 8.0
- AdminLTE 3
- Docker & Docker Compose

## Run with Docker
```bash
git clone https://github.com/mohammedhammouda01/ClinicDesk.git
cd ClinicDesk
docker compose up -d --build
```
ثم افتح: http://localhost:8080

أو باستخدام Make: `make build && make run`

## Stop & Cleanup
```bash
docker compose down        # إيقاف الكونتينرات
docker compose down -v     # إيقاف وحذف بيانات الداتابيس
```

## Configuration
- Web: المنفذ 8080
- Database: `clinicdesk_db` (يتم استيراده تلقائياً من `database/clinicdesk_db.sql` عند أول تشغيل)
- متغيرات البيئة (مضبوطة في docker-compose.yml): `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`

## How to Test
1. افتح http://localhost:8080
2. سجّل الدخول بحساب موجود (اكتب هنا بريد وكلمة سر حساب تجريبي من الداتابيس)
3. تصفّح لوحة التحكم

## Attribution
المشروع من إعدادي. واجهة AdminLTE v3 (MIT License).

# ClinicDesk

Dockerized PHP/MySQL clinic management application deployed and verified on an Ubuntu Linux environment.

## Production Deployment

### Production URL
- **Live URL:** https://6b2ac60ec674d22d7cf72886-eeff33.node-eu-14f6.iximiuz.com

> **Note:** Claw Cloud discontinued its services prior to submission, so this deployment was run on an **iximiuz Labs Ubuntu 26.04 Playground** (temporary session-based environment). The URL is only active while the playground session is running.

### Environment Details
- **Provider:** iximiuz Labs (`labs.iximiuz.com`)
- **OS:** Ubuntu 26.04
- **Container Engine:** Docker & Docker Compose
- **Exposed Port:** `8080` (mapped to container port `80`)
- **Services:**
  - `clinicdesk-web` (PHP/Apache)
  - `clinicdesk-db` (`mysql:8.0`)

### Deployment Steps

1. **Install Git and Docker**
   ```bash
   sudo apt update && sudo apt install -y git curl
   curl -fsSL [https://get.docker.com](https://get.docker.com) | sudo sh
   git --version && sudo docker --version
   ```

2. **Clone the Repository**
   ```bash
   git clone [https://github.com/mohammedhammouda01/ClinicDesk.git](https://github.com/mohammedhammouda01/ClinicDesk.git)
   cd ClinicDesk
   ```

3. **Configure `BASE_URL` and `.env`**
   ```bash
   sed -i "s#^define('BASE_URL'.*#define('BASE_URL', getenv('BASE_URL') ?: 'http://localhost:8080');#" config/config.php
   sed -i 's#BASE_URL: http://localhost:8080#BASE_URL: ${BASE_URL:-http://localhost:8080}#' docker-compose.yml
   echo "BASE_URL=[https://6b2ac60ec674d22d7cf72886-eeff33.node-eu-14f6.iximiuz.com](https://6b2ac60ec674d22d7cf72886-eeff33.node-eu-14f6.iximiuz.com)" > .env
   ```

4. **Build and Start Containers**
   ```bash
   sudo docker compose up -d --build
   sudo docker compose ps
   ```

5. **Verify**
   Open the exposed public URL in a browser, log in, and confirm all pages and database operations work as expected.

### Documentation & Screenshots
- Deployment issues and fixes: `docs/notes.md`
- Deployment screenshots: `docs/screenshots/`