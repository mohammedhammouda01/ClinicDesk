# Technical Notes

## The biggest Docker problem I faced
Pulling the MySQL image kept failing with network timeouts. I solved it by retrying the pull until all layers were downloaded (Docker caches completed layers). Another issue was the database: the project had no .sql file, so I exported the database from phpMyAdmin and imported it automatically through docker-entrypoint-initdb.d. I also changed DB_HOST from localhost to the compose service name "db".

## Most important Git/GitHub lesson
Making small, separate commits with meaningful messages, and using a feature branch with a Pull Request instead of pushing everything to main.

# Deployment Notes & Troubleshooting

## 1. Choosing a VPS / Hosting Provider
- **Issue:** The suggested provider in the assignment (**Claw Cloud**) discontinued its services and was no longer available for registration or hosting.
- **Alternative Attempt 1 (Nodaroo):** Tested free VPS options on Nodaroo, but they only provided an IPv6 address on the free tier. Checking from the local macOS terminal (`curl -6 https://ifconfig.co` and `ping6 -c 3 2606:4700:4700::1111`) returned `No route to host`, confirming the local network does not support IPv6.
- **Final Solution (iximiuz Labs):** Used the **iximiuz Labs Ubuntu 26.04 Playground** (`labs.iximiuz.com`) with Docker & Docker Compose, exposing port `8080` publicly.
  - *Note:* iximiuz Labs provides a temporary environment (session-based, ~1 hour). The live URL is only active during the running session.

## 2. Fixing Hardcoded `BASE_URL`
- **Issue:** `config/config.php` had a hardcoded `BASE_URL` pointing to `http://localhost/clinicdesk`, which breaks asset loading, redirects, and routing when deployed to a remote server URL.
- **Solution:**
  - Updated `config/config.php` to read `BASE_URL` dynamically using `getenv('BASE_URL')`.
  - Updated `docker-compose.yml` to pass `${BASE_URL:-http://localhost:8080}` from a `.env` file.
  - Created `.env` on the server with the exposed public URL before running `sudo docker compose up -d --build`.

## 3. Running Commands in the Correct Terminal
- **Issue:** Accidentally ran `git clone` on the local macOS terminal (`Mohammeds-MacBook-Air`) where the `ClinicDesk` folder already existed, instead of the remote server terminal.
- **Solution:** Switched to the remote browser terminal (`laborant@ubuntu-01`) inside iximiuz Labs and cloned the repository there.

## 4. Admin Password Reset for Testing
- **Issue:** The seeded admin account (`admin@gmail.com`) in `database/clinicdesk_db.sql` uses a bcrypt hash (`$2y$10$...`), so the plaintext password could not be read directly. Initial attempts to update the hash using shell variables and `mysql` CLI corrupted the hash because the shell expanded the `$` characters inside the bcrypt string.
- **Solution:** Executed a short PHP script directly inside the `clinicdesk-web` container using `PDO` and `password_hash("admin123", PASSWORD_BCRYPT)` with a prepared statement. This updated the database cleanly without shell escaping issues and allowed successful login verification.

## 5. Browser Terminal Hang
- **Issue:** The first browser terminal tab became unresponsive while executing `docker compose exec` commands.
- **Solution:** Opened a new terminal tab (`Term 2` / `+`) in iximiuz Labs and used `docker exec` directly against `clinicdesk-db` and `clinicdesk-web` for faster execution.

## 6. Verification Results
- Both containers started successfully (`clinicdesk-db` on MySQL 8.0 and `clinicdesk-web` showing `healthy` status, mapped `0.0.0.0:8080->80`).
- Verified the live URL in the browser and confirmed full login access to the ClinicDesk dashboard.