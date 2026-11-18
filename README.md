# OpenJob Queue — Asynchronous Consumer & Mail Sender Worker

**OpenJob Queue** adalah layanan pekerja latar belakang (*background worker service*) yang bertugas mengonsumsi pesan antrean dari **RabbitMQ** dan mengirimkan notifikasi email secara asinkron untuk ekosistem platform portal lowongan kerja [**OpenJob**](https://github.com/fikrisabiq/openjob).

---

## Arsitektur & Alur Kerja

1. **Producer (`openjob`)**: Layanan API utama mengirimkan pesan tugas ke antrean RabbitMQ setiap kali terjadi peristiwa yang membutuhkan notifikasi (seperti ekspor data atau pembaruan status lamaran).
2. **Consumer (`consumer.js` & `Listener.js`)**: Layanan ini mendengarkan (*listen*) antrean RabbitMQ secara *real-time* dan meneruskan *payload* pesan ke lapisan layanan.
3. **Data & Mail Processing (`AppsService.js` & `MailSender.js`)**: Mengambil data lamaran terkait dari database PostgreSQL dan mengirimkan email melalui protokol SMTP (Nodemailer).

---

## Teknologi yang Digunakan

- **Runtime**: Node.js
- **Message Broker**: RabbitMQ (`amqplib`)
- **Database**: PostgreSQL (`pg`)
- **Email Delivery**: Nodemailer (SMTP)

---

## Struktur Proyek

```text
openjob-queue/
├── src/
│   ├── AppsService.js       # Query pengambilan data lamaran dari PostgreSQL
│   ├── Listener.js          # Handler pemrosesan pesan yang masuk dari antrean
│   ├── MailSender.js        # Konfigurasi transporter SMTP & pengiriman email
│   └── consumer.js          # Entry point koneksi RabbitMQ & registrasi channel consumer
├── .gitignore
└── package.json
```

---

## Instalasi & Menjalankan Worker

### 1. Prasyarat
- Node.js (v18 atau terbaru)
- RabbitMQ Server (berjalan dan terhubung dengan layanan utama `openjob`)
- PostgreSQL Database (menggunakan skema database yang sama dengan `openjob`)
- Akun/server SMTP (misalnya Gmail App Password, Mailtrap, atau Brevo)

### 2. Clone Repositori & Instal Dependensi
```bash
git clone [https://github.com/fikrisabiq/openjob-queue.git](https://github.com/fikrisabiq/openjob-queue.git)
cd openjob-queue
npm install
```

### 3. Konfigurasi Environment Variables
Buat file `.env` di direktori utama dan isi konfigurasi berikut:
```env
# PostgreSQL Database
PGUSER=postgres
PGHOST=localhost
PGPASSWORD=your_password
PGDATABASE=openjob_db
PGPORT=5432

# RabbitMQ Server
RABBITMQ_SERVER=amqp://localhost

# SMTP Configuration
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your_email@example.com
SMTP_PASSWORD=your_smtp_password
```

### 4. Jalankan Consumer Worker
```bash
npm start
```

---

## Repositori Terkait

- **Main API Service (REST & GraphQL)**: [github.com/fikrisabiq/openjob](https://github.com/fikrisabiq/openjob)

---

## Kontributor

- **Fikri Fauzan Sabiq** — [LinkedIn](https://www.linkedin.com/in/fikrifauzansabiq) | [GitHub](https://github.com/fikrisabiq)
