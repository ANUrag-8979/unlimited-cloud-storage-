# PygaMasher Web App — Complete Project Documentation

Written on 26 April 2026. If you are reading this a decade later — hello future self. This document contains everything you need to understand, run, rebuild, or explain this project from scratch.

---

## Table of Contents

1. [What Is PygaMasher?](#1-what-is-pygamasher)  
2. [The Core Idea — How It Works](#2-the-core-idea--how-it-works)  
3. [System Architecture](#3-system-architecture)  
4. [Technology Stack](#4-technology-stack)  
5. [The C++ Core — PygaMasher Binary](#5-the-c-core--pygamasher-binary)  
6. [The Backend — Spring Boot](#6-the-backend--spring-boot)  
7. [The Frontend — Next.js](#7-the-frontend--nextjs)  
8. [Security — End-to-End Encryption](#8-security--end-to-end-encryption)  
9. [Database Schema](#9-database-schema)  
10. [API Reference](#10-api-reference)  
11. [File Flow — Upload](#11-file-flow--upload)  
12. [File Flow — Download](#12-file-flow--download)  
13. [Configuration](#13-configuration)  
14. [How to Run](#14-how-to-run)  
15. [Known Limitations](#15-known-limitations)  
16. [What Still Needs to Be Done](#16-what-still-needs-to-be-done)

---

## 1. What Is PygaMasher?

PygaMasher is a web application that allows users to store any file — documents, images, videos, code, archives — on YouTube, completely for free, with unlimited storage, protected by end-to-end encryption.

The name comes from the original desktop C++ application "PygaMasher" built by the developer. The web app is a full-stack wrapper around that core binary, adding Google OAuth authentication, per-user YouTube storage, a modern web interface, and client-side AES-256 encryption.

### The Elevator Pitch

Store any file secretly on YouTube. Your files are encrypted in your browser before they ever leave your device. YouTube stores them as ordinary-looking pixel videos. Only you — with your password — can get them back.

### Why YouTube?

YouTube offers unlimited video storage for free. No other mainstream platform offers this. By encoding file data as black and white pixel patterns in video frames, any file can be disguised as a video and stored on YouTube indefinitely, for free, at any scale.

---

## 2. The Core Idea — How It Works

### Encoding (Upload)

A file is treated as a stream of bytes. Each byte (8 bits) is represented as 8 pixels in a video frame — black pixel for 0, white pixel for 1. The pixels are arranged in chunks across 1280x720 frames. Multiple frames are used for larger files. The resulting PNG frames are assembled into an MP4 video using ffmpeg.

Before encoding, the original filename is embedded in a header:

[4 bytes]  magic         : "PYGA"

[2 bytes]  filename len  : uint16_t

[N bytes]  filename      : original filename with extension

[rest]     actual file data

This header allows automatic detection of the original filename on decode — no metadata needs to be stored separately.

Before the header is written, the data is passed through a **Reed-Solomon error correction codec** (RS-8-32) which adds redundancy. This means even if some pixels are corrupted during YouTube's compression, the original data can be mathematically reconstructed.

### Decoding (Download)

The process is reversed. The video is downloaded from YouTube. ffmpeg extracts each frame as a PNG image. Each pixel block is read and converted back to a bit. The bits form bytes. The RS codec corrects any errors introduced by compression. The header is stripped. The original file is returned.

### Client-Side Encryption

Before the file is sent to the server for encoding, the browser encrypts it using AES-256-GCM — the strongest symmetric encryption available in web browsers natively. The encryption key is derived from a user-supplied password using PBKDF2 with 100,000 iterations and SHA-256.

The server never sees the original file. It only ever handles encrypted bytes. Even if the server, the database, or YouTube itself were compromised, the files would be unreadable without the user's password.

The encrypted file format is:

[4 bytes]   exact payload size (to strip RS padding on decode)

[12 bytes]  salt  (random, generated per upload)

[12 bytes]  IV    (random, generated per upload)

[rest]      AES-256-GCM encrypted file data

---

## 3. System Architecture

Browser (Next.js — localhost:3000)

         │

         │  1. User selects file + enters password

         │  2. Browser encrypts file with AES-256-GCM

         │  3. Encrypted bytes sent to backend

         │

         ▼

Spring Boot Backend (localhost:8080)

         │

         ├── Spring Security ── Google OAuth 2.0

         │       Handles login, session, token storage

         │

         ├── PygaMasher Service

         │       Calls C++ binary via ProcessBuilder

         │       Encodes encrypted bytes → pixel video

         │

         ├── YouTube Service

         │       Uploads encoded video to user's YouTube

         │       Downloads video for decode

         │       Deletes video on file delete

         │

         ├── File Service

         │       Manages FileRecord entries in database

         │

         └── SQLite Database

               Users table — stores Google ID, email, OAuth token

               Files table — stores filename ↔ YouTube video ID mapping

### Key Design Decision — Per-User YouTube

Each user's files are stored in their own YouTube account using their own OAuth token. This means:

- Each user has their own 10,000 YouTube API units per day  
- Videos are stored as unlisted on the user's own channel  
- Even the server operator cannot access another user's files without their OAuth token  
- Storage is truly unlimited per user (YouTube allows unlimited uploads)

---

## 4. Technology Stack

### Backend

| Component | Technology | Version |
| :---- | :---- | :---- |
| Framework | Spring Boot | 3.2.5 |
| Language | Java | 17 |
| Security | Spring Security + OAuth2 Client | 6.2.4 |
| Database ORM | Spring Data JPA + Hibernate | 6.x |
| Database | SQLite | 3.45.3 |
| YouTube Integration | Google YouTube Data API v3 | v3-rev20240514 |
| Build Tool | Maven | 3.9.x |

### Frontend

| Component | Technology |
| :---- | :---- |
| Framework | Next.js 14 |
| Language | JavaScript (no TypeScript) |
| Styling | TailwindCSS |
| Encryption | Web Crypto API (built-in browser) |

### Core Binary

| Component | Technology |
| :---- | :---- |
| Language | C++17 |
| GUI (original desktop) | GTK3 / gtkmm |
| Image I/O | stb_image + stb_image_write |
| Video I/O | ffmpeg (called via subprocess) |
| Error Correction | libfec (Reed-Solomon) |
| Video Download | yt-dlp |

### Infrastructure (local/development)

| Component | Details |
| :---- | :---- |
| OS | macOS (Apple M1) |
| ffmpeg | Installed via Homebrew at /opt/homebrew/bin/ffmpeg |
| yt-dlp | Installed via Homebrew at /opt/homebrew/bin/yt-dlp |
| Binary Path | ~/Desktop/PygaMasher/build/PygaMasher |

---

## 5. The C++ Core — PygaMasher Binary

The C++ binary is the heart of the system. It was originally a GTK3 desktop GUI application. A CLI mode was added so the Spring Boot backend can call it as a subprocess.

### CLI Interface

# Encode a file to video

PygaMasher mash <inputFile> <outputVideo.mp4>

# Decode a video back to original file

PygaMasher recover <inputVideo.mp4> <outputDirectory>

If no arguments are provided, the original GTK GUI launches (desktop mode).

### Reed-Solomon Codec Parameters

RsCodec<8, 32>

  symsize = 8   (8-bit symbols)

  nroots  = 32  (32 parity symbols per block)

  nn      = 255 (total block size)

  kk      = 223 (data symbols per block)

This means for every 223 bytes of data, 32 bytes of error correction parity are added. Up to 16 byte errors per 255-byte block can be corrected.

### Chunk Size

`chunkSize = 32`

Each bit of data is represented as a 32x32 pixel block in the video frame. This large chunk size was chosen specifically to survive YouTube's video transcoding and downscaling. After YouTube compresses a 1280x720 video, each 32x32 block may be reduced to 16x16 or smaller — but remains readable because the pixel reading uses a majority vote across a 3x3 grid of sample points within each chunk.

### Pixel Reading Strategy

When decoding, each chunk is sampled using a 3x3 majority vote:

- 9 pixels are sampled from the center area of each chunk  
- If more than 4 are bright (>127 brightness average across RGB channels) → bit is 1  
- Otherwise → bit is 0

This makes the decoder robust against YouTube's yuv420p color space conversion which can shift individual pixel brightness values slightly. 
Chunk size kahta hai ki error nahi ane dunga higher the chunk size less bits curropted 
and our read solomn parameters are like we can tolerate 16 bytes of error in 255 bytes block

### Temp Files

During operation the binary creates a working directory `PygaMasher_wd` in the current directory for intermediate PNG frames. This is cleaned up after encoding/decoding completes.

---

## 6. The Backend — Spring Boot

### Package Structure

com.pygamasher.backend

├── BackendApplication.java          Main entry point

├── config/

│   └── SecurityConfig.java          CORS, OAuth2, security rules

├── controller/

│   ├── AuthController.java          /api/auth/* endpoints

│   ├── FileController.java          /api/files/* endpoints

│   └── TestController.java          Temporary test endpoints (remove in production)

├── model/

│   ├── User.java                    JPA entity for users

│   └── FileRecord.java              JPA entity for file records

├── repository/

│   ├── UserRepository.java          JPA repository for users

│   └── FileRepository.java          JPA repository for file records

├── security/

│   ├── OAuth2UserService.java       Handles Google OAuth user creation/update

│   └── OAuth2SuccessHandler.java    Saves full OAuth token after login

└── service/

    ├── UserService.java             User lookup helpers

    ├── FileService.java             File record CRUD

    ├── PygaMasherService.java       Calls C++ binary via ProcessBuilder

    └── YouTubeService.java          YouTube API upload/download/delete

### OAuth2 Token Handling

A critical implementation detail: Spring's OIDC user service by default gives access to the ID token (identity only — no YouTube scopes). The full OAuth2 access token with YouTube scopes must be retrieved separately from `OAuth2AuthorizedClientService` in the success handler.

The `OAuth2SuccessHandler` explicitly fetches the authorized client after login and saves the full access token to the database. This token is what gets passed to the YouTube API for uploads.

### YouTube Upload — Chunked Resumable Upload

YouTube videos are uploaded using Google's resumable upload protocol with 10MB chunks:

request.getMediaHttpUploader().setChunkSize(10 * 1024 * 1024);

request.getMediaHttpUploader().setDirectUploadEnabled(false);

This breaks large files into 10MB pieces and sends them one at a time with acknowledgement from YouTube between each chunk. If a chunk fails, the upload retries up to 3 times with increasing delays (10s, 20s, 30s).

### YouTube Download — yt-dlp

YouTube's API does not support downloading videos. yt-dlp is used instead. The format selector is critical:

bestvideo[vcodec^=avc1][height=720]/bestvideo[ext=mp4]/bestvideo/best

This forces yt-dlp to download the video stream only (no audio) at the highest available quality. Getting an audio-only stream (which YouTube sometimes serves as "best mp4") would result in decode failure because there are no pixel frames in an audio file.

### Process Management

Both encode and decode operations have a 10-minute timeout:

boolean finished = process.waitFor(10, TimeUnit.MINUTES);

if (!finished) {

    process.destroyForcibly();

    throw new RuntimeException("PygaMasher process timed out");

}

Working directories are created in `/tmp/pygamasher/<UUID>/` and cleaned up after each operation regardless of success or failure.

---

## 7. The Frontend — Next.js

### Pages

**`/` (index.js)** — Landing page. Checks if user is already logged in via `/api/auth/me`. If logged in, redirects to dashboard. If not, shows login page with Google OAuth button.

**`/dashboard` (dashboard.js)** — Main application. Shows file upload component and file list. Handles logout.

### Components

**`FileUpload.js`** — Drag-and-drop file upload with password field. Encrypts file in browser using Web Crypto API before sending to server. Shows stage-by-stage progress ("Encrypting your file...", "Encoding and uploading to YouTube...").

**`FileList.js`** — Shows all user's files in a table (desktop) or card layout (mobile). Download button shows a password modal before fetching — decryption happens entirely in the browser after the encrypted bytes arrive. Delete confirms before removing from YouTube and database.

**`Navbar.js`** — App name, user email, logout button.

### Authentication

All API calls use `credentials: 'include'` to send the session cookie. If any API returns 401, the user is redirected to the login page. Sessions are managed server-side by Spring Security.

### Encryption Flow (Browser)

**Upload:**

File selected

    → Generate random 12-byte salt

    → Generate random 12-byte IV

    → Derive AES-256 key from (password + salt) using PBKDF2

    → Encrypt file bytes with AES-GCM

    → Prepend 4-byte size header + salt + IV to encrypted bytes

    → Send as .enc file to server

**Download:**

Password entered in modal

    → Fetch encrypted bytes from server

    → Read 4-byte size to know exact payload length

    → Extract salt (bytes 4-15) and IV (bytes 16-27)

    → Derive same AES-256 key from (password + salt)

    → Decrypt remaining bytes

    → Trigger browser download with original filename

---

## 8. Security — End-to-End Encryption

### What Is Protected

- The server never sees the original file content — only encrypted bytes  
- The database only stores filenames and YouTube video IDs  
- YouTube only stores pixel videos of encrypted data  
- The encryption key is derived entirely from the user's password — never stored or transmitted

### What Is Not Protected

- Filenames are stored in plaintext in the database (the `.enc` extension reveals the file was encrypted)  
- File sizes are stored in the database  
- Upload dates are stored  
- The fact that a user has files at all is visible to the server operator

### Encryption Strength

- Algorithm: AES-256-GCM (authenticated encryption — detects tampering)  
- Key derivation: PBKDF2 with SHA-256, 100,000 iterations, random 12-byte salt  
- IV: Random 12 bytes per upload (never reused)  
- Authentication tag: 128 bits (built into AES-GCM)

### Password Loss

If a user forgets their password, the file cannot be recovered. There is no password reset, no key escrow, no backdoor. This is intentional — it is the security guarantee.

---

## 9. Database Schema

### Users Table

CREATE TABLE users (

    user_id      INTEGER PRIMARY KEY AUTOINCREMENT,

    google_id    TEXT NOT NULL UNIQUE,

    email        TEXT NOT NULL,

    name         TEXT,

    access_token TEXT,

    refresh_token TEXT

);

### Files Table

CREATE TABLE files (

    file_id        INTEGER PRIMARY KEY AUTOINCREMENT,

    user_id        INTEGER NOT NULL REFERENCES users(user_id),

    original_name  TEXT NOT NULL,

    youtube_id     TEXT NOT NULL,

    file_size_bytes INTEGER,

    upload_date    DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP

);

The database file is created at `backend/pygamasher.db` on first run. JPA with `ddl-auto: update` creates and updates tables automatically.

---

## 10. API Reference

### Auth Endpoints

| Method | Path | Description | Auth Required |
| :---- | :---- | :---- | :---- |
| GET | /oauth2/authorize/google | Initiate Google OAuth login | No |
| GET | /login/oauth2/code/google | OAuth callback (handled by Spring) | No |
| GET | /api/auth/me | Get current user info | Yes |
| POST | /api/auth/logout | Logout | Yes |

### File Endpoints

| Method | Path | Description | Auth Required |
| :---- | :---- | :---- | :---- |
| GET | /api/files | List user's files | Yes |
| POST | /api/files/upload | Upload + encode + YouTube | Yes |
| GET | /api/files/{id}/download | Download + decode | Yes |
| DELETE | /api/files/{id} | Delete from YouTube + DB | Yes |

### Error Response Format

{

  "success": false,

  "error": "Human readable error message",

  "errorType": "NO_YOUTUBE_CHANNEL",

  "steps": [

    "1. Go to youtube.com",

    "2. Create a channel",

    "..."

  ]

}

Known `errorType` values: `NO_YOUTUBE_CHANNEL`, `UPLOAD_LIMIT_EXCEEDED`

---

## 11. File Flow — Upload

1. Browser: User selects file + enters password

2. Browser: Generate random salt (12 bytes) + IV (12 bytes)

3. Browser: Derive AES-256 key from password + salt via PBKDF2

4. Browser: Encrypt file bytes with AES-GCM

5. Browser: Prepend [4-byte size][salt][IV] to encrypted data

6. Browser: POST /api/files/upload with encrypted .enc file

7. Server: Save encrypted file to /tmp/pygamasher/<UUID>/filename.enc

8. Server: Call PygaMasher binary: mash filename.enc output.mp4

9. C++ Binary: Write PYGA header + filename + encrypted bytes to temp file

10. C++ Binary: RS encode temp file → RS encoded file

11. C++ Binary: Convert RS encoded bytes to black/white pixel PNG frames

12. C++ Binary: ffmpeg assembles PNG frames into output.mp4

13. Server: Upload output.mp4 to user's YouTube (chunked, 10MB per chunk)

14. Server: Save FileRecord (originalName, youtubeId, fileSize) to SQLite

15. Server: Clean up /tmp/pygamasher/<UUID>/

16. Server: Return {success, fileId, originalName, youtubeId}

17. Browser: Show success message

---

## 12. File Flow — Download

1. Browser: User clicks Download → password modal appears

2. Browser: User enters password

3. Browser: GET /api/files/{id}/download

4. Server: Look up FileRecord by ID + user (security check)

5. Server: Create /tmp/pygamasher/<UUID>/

6. Server: Call yt-dlp to download YouTube video → downloaded.mp4

   (retries up to 5 times with 30s wait if YouTube still processing)

7. Server: Call PygaMasher binary: recover downloaded.mp4 outputDir/

8. C++ Binary: ffmpeg extracts PNG frames from video

9. C++ Binary: Read each frame — majority vote pixel sampling

10. C++ Binary: RS decode → corrects any errors from YouTube compression

11. C++ Binary: Strip PYGA header → write encrypted .enc bytes to outputDir/

12. Server: Stream .enc bytes back to browser as binary response

13. Server: Clean up /tmp/pygamasher/<UUID>/

14. Browser: Receive encrypted bytes as ArrayBuffer

15. Browser: Read 4-byte size prefix to get exact payload length

16. Browser: Extract salt (bytes 4-15) and IV (bytes 16-27)

17. Browser: Derive AES-256 key from password + salt via PBKDF2

18. Browser: Decrypt remaining bytes with AES-GCM

19. Browser: Create Blob from decrypted bytes

20. Browser: Trigger download with original filename (strips .enc)

---

## 13. Configuration

### application.yml

server:

  port: 8080

spring:

  datasource:

    url: jdbc:sqlite:pygamasher.db

    driver-class-name: org.sqlite.JDBC

  jpa:

    database-platform: org.hibernate.community.dialect.SQLiteDialect

    hibernate:

      ddl-auto: update

  security:

    oauth2:

      client:

        registration:

          google:

            client-id: YOUR_GOOGLE_CLIENT_ID

            client-secret: YOUR_GOOGLE_CLIENT_SECRET

            scope:

              - openid

              - email

              - profile

              - https://www.googleapis.com/auth/youtube.upload

              - https://www.googleapis.com/auth/youtube

            authorization-grant-type: authorization_code

            prompt: consent

  servlet:

    multipart:

      enabled: true

      max-file-size: 500MB

      max-request-size: 500MB

  mvc:

    async:

      request-timeout: 3600000

pygamasher:

  binary-path: /path/to/PygaMasher

  temp-dir: /tmp/pygamasher

app:

  frontend-url: http://localhost:3000

  token-encryption-key: YOUR_32_CHAR_KEY

### Google Cloud Console Setup

1. Create project at console.cloud.google.com  
2. Enable YouTube Data API v3  
3. Create OAuth 2.0 Client ID (Web application type)  
4. Authorized redirect URI: `http://localhost:8080/login/oauth2/code/google`  
5. Authorized JavaScript origin: `http://localhost:8080`  
6. OAuth consent screen: External, add test users or publish app  
7. Verify YouTube channel at youtube.com/verify (raises daily upload limit from 6 to 100)

---

## 14. How to Run

### Prerequisites

# Install Java 17

# Install Maven

brew install maven

# Install ffmpeg

brew install ffmpeg

# Install yt-dlp

brew install yt-dlp

# Build PygaMasher C++ binary

cd ~/Desktop/PygaMasher/build

cmake ..

cmake --build .

### Backend

cd ~/Desktop/pygamasher-web/backend

mvn spring-boot:run

# Runs on http://localhost:8080

### Frontend

cd ~/Desktop/pygamasher-web/frontend

npm install

npm run dev

# Runs on http://localhost:3000

### Usage

1. Open `http://localhost:3000`  
2. Click "Login with Google"  
3. Approve YouTube permissions  
4. Upload any file with an encryption password  
5. Download it back — enter the same password

---

## 15. Known Limitations

### YouTube Transcoding

YouTube aggressively transcodes uploaded videos — changing color spaces, downscaling resolution, and recompressing with lossy codecs. The system is designed to survive this through large chunk sizes (32x32 pixels per bit) and majority-vote pixel reading. However, extremely aggressive transcoding (e.g., YouTube downscaling to 144p instead of 720p) can still cause decode failures.

### Institutional Google Accounts

Google Workspace accounts managed by organizations (colleges, companies) have YouTube API access disabled by their IT administrators. Users with `@iiita.ac.in` or similar institutional emails cannot use the YouTube upload feature.

### YouTube Upload Limits

Unverified YouTube channels: 6 videos per day. Verified channels (phone number verified at youtube.com/verify): 100 videos per day.

### YouTube Processing Delay

After uploading, YouTube takes 30 seconds to 5 minutes to process a video before it can be downloaded. The download endpoint retries up to 5 times with 30-second waits to handle this automatically.

### Password Recovery

If a user forgets their encryption password, their files cannot be recovered. This is by design.

### Large File Performance

A 100MB original file becomes approximately 800MB-1GB of encoded video after RS encoding and pixel conversion. Encoding takes 5-15 minutes. Uploading depends on internet speed. Decoding similarly takes several minutes.

### Access Token Expiry

Google OAuth access tokens expire after approximately 1 hour. If a user is logged in for more than an hour, their token may expire and YouTube uploads will fail with 401. The user needs to log out and log back in to refresh the token. A proper implementation would use refresh tokens — this is noted as a future improvement.

---

## 16. What Still Needs to Be Done

### High Priority

- **Refresh token implementation** — Store and use refresh tokens so users don't need to log in every hour. Currently the access token expires and YouTube calls fail silently.  
- **Progress reporting** — Encoding and uploading can take 10-30 minutes for large files. The frontend shows a spinner but no actual progress. A WebSocket or Server-Sent Events connection could stream real progress from the server to the browser.  
- **Error recovery** — If encoding succeeds but YouTube upload fails, the temp files are cleaned up but no record is saved. The user gets a vague error with no way to retry without re-uploading.

### Medium Priority

- **Multiple file upload** — Currently only one file can be uploaded at a time.  
- **File search and filtering** — As the file list grows, users need search and filter by date/name/size.  
- **Storage usage display** — Show how many YouTube API units are used today out of the daily quota.  
- **Folder organization** — Allow users to organize files into folders (stored as metadata in database).

### Low Priority / Nice to Have

- **Shared files** — Allow a user to share a file with another PygaMasher user (generate a share link, recipient uses their own password to re-encrypt after download).  
- **File versioning** — Keep previous versions of uploaded files.  
- **Mobile app** — React Native frontend using the same backend.  
- **Browser extension** — Right-click any file in Chrome → "Upload to PygaMasher".  
- **Multiple encryption passwords** — Allow different passwords for different files (currently assumed one password per upload).

### Production Readiness

- Move secrets out of `application.yml` into environment variables or a secrets manager  
- Add rate limiting on API endpoints  
- Add request logging and monitoring  
- Deploy backend to a cloud server (AWS, GCP, Heroku)  
- Deploy frontend to Vercel or Netlify  
- Use a proper production database (PostgreSQL) instead of SQLite  
- Add HTTPS / SSL certificate  
- Implement proper refresh token flow for long-lived sessions

---

*Document last updated: 26 April 2026* *Author: Anurag Sikarwar* *Project: PygaMasher Web App*  
