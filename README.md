
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=blue)
![Code Style: Black](https://img.shields.io/badge/Code%20Style-Black-black?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-yt--dlp%20%7C%20requests%20%7C%20brotli%20%7C%20bs4%20%7C%20playwright-blue?style=for-the-badge)
![Output](https://img.shields.io/badge/Output-Video%20%7C%20Transcript%20%7C%20PDF-orange?style=for-the-badge)
![Tested](https://img.shields.io/badge/Tested-Multiple%20Courses-brightgreen?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-blueviolet?style=for-the-badge)

![GitHub Stars](https://img.shields.io/github/stars/bl4d3rvnner7/mymemberspot-dumper?style=for-the-badge)
![GitHub Forks](https://img.shields.io/github/forks/bl4d3rvnner7/mymemberspot-dumper?style=for-the-badge)
![GitHub Issues](https://img.shields.io/github/issues/bl4d3rvnner7/mymemberspot-dumper?style=for-the-badge)
![GitHub Last Commit](https://img.shields.io/github/last-commit/bl4d3rvnner7/mymemberspot-dumper?style=for-the-badge)

---

# 🎓 MyMemberspot Course Dumper

**Backup all your courses, videos, PDFs, and learning materials from any mymemberspot.de platform — all in one tool.**  
Supports **all course formats**, **video lessons**, **PDF attachments**, **chapter structures**, and **full metadata preservation**.  
Perfect for offline learning, archiving, or personal backup.

---

## 📑 Table of Contents

- [🎓 MyMemberspot Course Dumper](#-mymemberspot-course-dumper)
- [📑 Table of Contents](#-table-of-contents)
- [🚀 Features](#-features)
- [📦 Requirements](#-requirements)
- [⚙️ Installation](#️-installation)
- [📝 Todo](#-todo)
- [🚀 Usage](#-usage)
  - [Basic Usage](#basic-usage)
  - [Dump Specific Course](#dump-specific-course)
  - [Custom Output Directory](#custom-output-directory)
  - [Custom Config File](#custom-config-file)
  - [Download Only Specific Chapters](#download-only-specific-chapters)
  - [Download Only Specific Lessons (per Chapter)](#download-only-specific-lessons-per-chapter)
  - [Download Specific Lesson IDs](#download-specific-lesson-ids)
  - [Limit Download Speed](#limit-download-speed)
  - [Disable Resume (always start fresh)](#disable-resume-always-start-fresh)
  - [List Courses Without Downloading](#list-courses-without-downloading)
  - [Retry Access-Denied Chapters](#retry-access-denied-chapters)
- [📁 Output Overview](#-output-overview)
  - [Folder Structure](#folder-structure)
  - [Text File Format](#text-file-format)
  - [Access-Denied Manifest](#access-denied-manifest)
  - [Console Output Example](#console-output-example)
- [⚙️ Configuration](#️-configuration)
  - [Configuration Options](#configuration-options)
- [🔑 How to Get Your Config Values](#-how-to-get-your-config-values)
  - [Prerequisites](#prerequisites)
  - [Step 1: Get firebase_api_key](#step-1-get-firebase_api_key)
  - [Step 2: Get tenant_id](#step-2-get-tenant_id)
  - [Step 3: Get school_id](#step-3-get-school_id)
  - [Step 4: Get base_url](#step-4-get-base_url)
  - [Complete Example Configuration](#complete-example-configuration)
  - [Troubleshooting Extraction](#troubleshooting-extraction)
  - [Security Note](#security-note)
- [🧠 Internals & How It Works](#-internals--how-it-works)
- [🔧 Troubleshooting](#-troubleshooting)
  - [Common Issues](#common-issues)
  - [Getting Your Config Values (Recap)](#getting-your-config-values-recap)
- [🤝 Contributing](#-contributing)
- [⚠️ Disclaimer](#️-disclaimer)
- [📄 License](#-license)
- [⭐ Support](#-support)
- [🔗 Links](#-links)

---

## 🚀 Features

- **Complete Course Download** - Download entire courses with videos and all materials
- **Course Thumbnails** - Saves course cover images to the root folder
- **Credits File** - Creates credits.txt with tool info, GitHub link, and download timestamp
- **Smart Link Detection** - Intelligently detects files vs web links (saves .url files for links)
- **Improved Error Handling** - Better 403 response handling with fallback mechanisms
- **Progress Tracking** - Real-time progress bars for downloads
- **Chapter Limits** - Configurable limits to avoid downloading huge chapters
- **Resume Capability** - Skips already-downloaded files automatically; resumes interrupted video downloads via `.part.mp4` temp files + yt-dlp `--continue`; resumes attachments via HTTP `Range`
- **Metadata Preservation** - Saves video descriptions and content as separate files
- **Auto Authentication** - Login via email/password with Firebase Auth
- **Auto Token Refresh** - Re-authenticates automatically on `401 Unauthorized` (Firebase ID tokens expire after 1 hour)
- **Clean Organization** - Preserves chapters, modules, and lesson hierarchy
- **Video Download** - Downloads HLS streams (.m3u8) using yt-dlp
- **Attachment Support** - Downloads all PDFs and file attachments (name-based file detection, works even when URLs have no extension)
- **Colored Output** - Beautiful terminal output with progress indicators
- **Configurable** - Easy configuration via JSON file
- **Multi-threaded** - Fast parallel downloads with yt-dlp
- **Chapter / Lesson Filtering** - Download only specific chapters (`--chapters`), lessons (`--lessons`), or lesson IDs (`--lesson-ids`)
- **Download Speed Limiting** - Throttle downloads via `--limit-rate` (yt-dlp)
- **Playwright Rendering** - Extracts valid HLS tokens from the rendered `<source>` tag (Bunny CDN tokens are path-bound, so the API's `previewImg` token cannot be reused for `hls.m3u8`)
- **Access-Denied Tracking** - Chapters that return `CHAPTER_ACCESS_DENIED` are recorded in `.access_denied.json`; retry them later with `--retry-access-denied` once access is granted

---

## 📦 Requirements

```
requests>=2.31.0
yt-dlp>=2023.10.13
brotli>=1.0.9
beautifulsoup4>=4.12.0
playwright>=1.40.0
```

Install them via:

```bash
pip install -r requirements.txt
playwright install chromium
```

Also requires **ffmpeg** (required — used by yt-dlp for HLS downloads and audio/video merge) and **yt-dlp** for video downloads.

```
# Debian/Ubuntu
sudo apt install ffmpeg

# macOS
brew install ffmpeg
```

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/bl4d3rvnner7/mymemberspot-dumper.git
cd mymemberspot-dumper

# Install dependencies
pip install -r requirements.txt
playwright install chromium

# Run the tool (first run creates config.json)
python3 dumper.py --email your@email.com --password yourpassword
```

---

## 📝 Todo

- [x] Implement resume functionality for interrupted downloads
- [x] Add option to download only specific chapters
- [x] Add option to download only specific lessons
- [x] Add progress bar for overall course download
- [x] Implement token auto-refresh on 401/403 errors
- [x] Add option to skip already downloaded files (resume support)
- [x] Implement download speed limiting option
- [x] Track and retry `CHAPTER_ACCESS_DENIED` chapters
- [ ] Add GUI interface option
- [ ] Support for batch processing multiple accounts

## 🚀 Usage

### Basic Usage

```bash
python3 dumper.py --email your@email.com --password yourpassword
```

### Dump Specific Course

```bash
python3 dumper.py --email your@email.com --password yourpassword --course-id COURSE_ID
```

### Custom Output Directory

```bash
python3 dumper.py --email your@email.com --password yourpassword --output /path/to/downloads
```

### Custom Config File

```bash
python3 dumper.py --email your@email.com --password yourpassword --config myconfig.json
```

### Download Only Specific Chapters

```bash
python3 dumper.py -e your@email.com -p yourpassword --chapters 1,3,5
```

### Download Only Specific Lessons (per Chapter)

```bash
python3 dumper.py -e your@email.com -p yourpassword --lessons 1,2,5
```

### Download Specific Lesson IDs

```bash
python3 dumper.py -e your@email.com -p yourpassword --lesson-ids 3ETx6HEH0-3rdGsj_5gfG,wpssLxqTEoaJGHFySfiPN
```

### Limit Download Speed

```bash
python3 dumper.py -e your@email.com -p yourpassword --limit-rate 5M
```

### Disable Resume (always start fresh)

```bash
python3 dumper.py -e your@email.com -p yourpassword --no-resume
```

### List Courses Without Downloading

```bash
python3 dumper.py -e your@email.com -p yourpassword --list
```

### Retry Access-Denied Chapters

If a chapter returns `CHAPTER_ACCESS_DENIED` (the account doesn't have permission), it's recorded in `.access_denied.json` inside the course folder. After the course provider grants access, retry **only** those chapters:

```bash
python3 dumper.py -e your@email.com -p yourpassword --retry-access-denied
```

On success, the chapter is removed from `.access_denied.json` automatically. If still denied, the manifest timestamp is updated.

---

## 📁 Output Overview

### Folder Structure

This tool automatically generates:

| File / Folder                                | Description                                          |
| -------------------------------------------- | ---------------------------------------------------- |
| `Course Name/`                               | Main course folder                                   |
| `├── course_thumbnail.jpg`                   | Course cover image                                   |
| `├── Description.txt`                        | Course name, description & cleaned content           |
| `├── credits.txt`                            | Tool attribution & GitHub link                       |
| `├── README.md`                              | Course overview with description & metadata          |
| `├── .access_denied.json`                    | Manifest of chapters with `CHAPTER_ACCESS_DENIED`   |
| `├── 01_Chapter Name/`                       | Chapter folder with numbered prefix                  |
| `│   ├── chapter_thumbnail.jpg`              | Chapter cover image                                  |
| `│   ├── Description.txt`                    | Chapter description & metadata                       |
| `│   ├── 1. Lesson Name.mp4`                 | Video lesson with proper naming                      |
| `│   ├── 1. Lesson Name.txt`                 | Lesson description as text                           |
| `│   ├── 1. Lesson Name_content.html`        | Lesson HTML content (if available)                   |
| `│   ├── 1. Lesson Name_filename.pdf`        | Attached PDF file                                    |
| `│   ├── 1. Lesson Name_link.url`            | External link saved as URL shortcut                  |
| `│   ├── 2. Lesson Name.mp4`                 | Next video lesson                                    |
| `│   ├── 2. Lesson Name.txt`                 | Next lesson description                              |
| `│   └── 3. Lesson Name.pdf`                 | Attached file to third lesson                        |
| `└── 02_Another Chapter/`                    | Next chapter folder                                  |
| `    ├── chapter_thumbnail.jpg`              | Another chapter thumbnail                            |
| `    ├── Description.txt`                    | Another chapter description                          |
| `    └── ...`                                | Continue with lessons and files                      |

### Text File Format

Example of a formatted text file (`1. Lesson Name.txt`):

```
Title: Deine Vision
============================================================

Was ist deine Herzensvision? In dieser Lektion lernst du,
wie du deine langfristigen Ziele definierst und visualisierst.
```

### Access-Denied Manifest

When a chapter returns `CHAPTER_ACCESS_DENIED`, it's recorded in `.access_denied.json`:

```json
{
  "chapters": [
    {
      "chapter_idx": 9,
      "chapter_id": "n9xJGHVkSUONKdai9PVy",
      "chapter_name": "Modul 9 | ...",
      "lesson_count": 5,
      "error_key": "CHAPTER_ACCESS_DENIED",
      "error_message": "No rights to view this chapter",
      "recorded_at": "2027-01-02T12:34:56.789012"
    }
  ]
}
```

Use `--retry-access-denied` to retry only these chapters after access is granted. Successful chapters are automatically removed from the manifest.

### Console Output Example

```
============================================================
[+] Course: Machin Sales Academy
[+] ID: AMRr6sAycprxKDWBpCCx
============================================================
  [+] Chapters: 10
  [+] Total lessons: 373
  [+] Total duration: 427h 8m 22s

  [*] Chapter: 01_Modul 1 | Einführung und Mindset
      Description: Dein Mindset ist der Schlüssel...
      Lessons: 7

    [*] Lesson 1: Herzlich Willkommen - Deine erste Woche!
        Description saved from API: 1. Herzlich Willkommen - Deine erste Woche!.txt
        [*] Downloading...
        [+] Done: 1. Herzlich Willkommen - Deine erste Woche!.mp4 (15.23 MB) in 6.2s

  [*] Chapter: 09_... (locked)
      [i] Recorded access-denied chapter in .access_denied.json
```

---

## ⚙️ Configuration

The tool creates a `config.json` file on first run with the following structure:

```json
{
  "api_base": "https://client-api.memberspot.de",
  "firebase_api_key": "YOUR_FIREBASE_API_KEY",
  "tenant_id": "YOUR_TENANT_ID",
  "school_id": "YOUR_SCHOOL_ID",
  "base_url": "https://yoursite.mymemberspot.de",
  "app_version": "2026-04-02-2110/server-client-frontend",
  "app": "client",
  "ytdlp_threads": 4,
  "download_delay": 0.3,
  "chapter_delay": 1,
  "course_delay": 2,
  "chapter_limit": 50,
  "download_until_limit": true,
  "max_retries": 3,
  "retry_delay": 5,
  "ytdlp_retries": 10,
  "ytdlp_fragment_retries": 10,
  "rate_limit": "",
  "resume_downloads": true,
  "download_chapters": [],
  "download_lessons": [],
  "download_lesson_ids": [],
  "retry_access_denied": false,
  "debug": false
}
```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `api_base` | Memberspot API endpoint | `https://client-api.memberspot.de` |
| `firebase_api_key` | Firebase API key for authentication | (provided) |
| `tenant_id` | Your tenant ID | (provided) |
| `school_id` | Your school ID | (provided) |
| `base_url` | Your memberspot site URL | (provided) |
| `app_version` | App version header | `2026-04-02-2110/server-client-frontend` |
| `app` | App identifier header | `client` |
| `ytdlp_threads` | Number of threads for yt-dlp | `4` |
| `download_delay` | Delay between lesson downloads (seconds) | `0.3` |
| `chapter_delay` | Delay between chapters (seconds) | `1` |
| `course_delay` | Delay between courses (seconds) | `2` |
| `chapter_limit` | Maximum lessons per chapter (`0` = unlimited) | `50` |
| `download_until_limit` | Download first N lessons if exceeded (`true`) or skip chapter (`false`) | `true` |
| `max_retries` | Maximum number of retry attempts for failed downloads | `3` |
| `retry_delay` | Delay between retry attempts (seconds) | `5` |
| `ytdlp_retries` | Number of retries for yt-dlp video download | `10` |
| `ytdlp_fragment_retries` | Number of retries for HLS fragment downloads | `10` |
| `rate_limit` | Download speed limit for yt-dlp (e.g. `5M`, `500K`, `""` = unlimited) | `""` |
| `resume_downloads` | Enable resume of interrupted downloads | `true` |
| `download_chapters` | List of chapter indices to download (empty = all) | `[]` |
| `download_lessons` | List of lesson indices per chapter (empty = all) | `[]` |
| `download_lesson_ids` | List of specific lesson IDs to download | `[]` |
| `retry_access_denied` | Only retry chapters marked `CHAPTER_ACCESS_DENIED` in the manifest | `false` |
| `debug` | Enable debug output with detailed logging | `false` |

---

## 🔑 How to Get Your Config Values

To use this tool, you need to extract some values from your memberspot platform. Follow this step-by-step guide:

### Prerequisites
- A valid account on your memberspot platform
- Browser with Developer Tools (Chrome, Firefox, Edge)

---

### Step 1: Get `firebase_api_key`

1. Open your memberspot login page
2. Press **F12** to open Developer Tools
3. Go to the **Network** tab
4. Enter your email and password, then click **Login**
5. In the Network tab, look for a POST request to:
   ```
   https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=...
   ```
6. Click on this request
7. Look at the **Request URL** - you'll see a parameter `key=`
8. Copy the value after `key=`

**Example:**
```
Request URL: https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key=AIzaSyBsOSvyKi9LaUCQQSdFR3e3G_HEJanqDZ0
                                                                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                                                              This is your firebase_api_key
```

---

### Step 2: Get `tenant_id`

1. Still in the Network tab, find the same login request
2. Click on the **Payload** tab (or Request tab)
3. Look for the field `tenantId` in the request body
4. Copy its value

**Example Request Body:**
```json
{
  "returnSecureToken": true,
  "email": "user@example.com",
  "password": "********",
  "clientType": "CLIENT_TYPE_WEB",
  "tenantId": "s-V57dJFhCLVpklJx7-w7gxj"
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
              This is your tenant_id
}
```

---

### Step 3: Get `school_id`

**Method 1 - From URL (After Login):**
1. Complete the login process
2. After successful login, look for a request to:
   ```
   https://client-api.memberspot.de/school-users/user-v2/...
   ```
3. The `school_id` is the value after `user-v2/` in the URL

**Example URL:**
```
https://client-api.memberspot.de/school-users/user-v2/V57dJFhCLVpklJx7Yn8e
                                                      ^^^^^^^^^^^^^^^^^^^^
                                                      This is your school_id
```

**Method 2 - From Response (Easier):**
1. Find the same request in Network tab
2. Click on the **Response** tab
3. Look for the field `schoolId` in the JSON response
4. Copy its value

**Example Response:**
```json
{
  "_id": "...",
  "uid": "...",
  "schoolId": "V57dJFhCLVpklJx7Yn8e",
              ^^^^^^^^^^^^^^^^^^^^
              This is your school_id
  "email": "user@example.com",
  ...
}
```

---

### Step 4: Get `base_url`

This is simply the URL of your memberspot platform:

```
https://<your-domain>.mymemberspot.de/
```

**Examples:**
- `https://machinsalesacademy.mymemberspot.de`
- `https://learningsite.mymemberspot.de`
- `https://academy.mymemberspot.de`

> ⚠️ **Note:** Do not include trailing slashes or paths after the domain

---

### Complete Example Configuration

After gathering all values, your `config.json` should look like this:

```json
{
  "api_base": "https://client-api.memberspot.de",
  "firebase_api_key": "AIzaSyBsOSvyKi9LaUCQQSdFR3e3G_HEJanqDZ0",
  "tenant_id": "s-V57dJFhCLVpklJx7-w7gxj",
  "school_id": "V57dJFhCLVpklJx7Yn8e",
  "base_url": "https://machinsalesacademy.mymemberspot.de",
  "app_version": "2026-04-02-2110/server-client-frontend",
  "app": "client",
  "ytdlp_threads": 4,
  "download_delay": 0.3,
  "chapter_delay": 1,
  "course_delay": 2
}
```

### Troubleshooting Extraction

| Problem                          | Solution                                      |
| -------------------------------- | --------------------------------------------- |
| Can't find login request         | Make sure "Preserve log" is checked in Network tab |
| `tenantId` not in request body   | Try clearing cache and logging in again       |
| `schoolId` not found             | Try filtering for `user-v2` or `school-users` |
| Values don't work                | Double-check for typos, especially at the end of strings |
| Multiple tenant IDs found        | Use the one that appears in the login request |

### Security Note

- Your `config.json` contains sensitive values
- **Never share** your config file or commit it to GitHub
- The `.gitignore` file is configured to exclude `config.json`
- Keep your credentials and tokens secure

---

## 🧠 Internals & How It Works

This script:

1. **Authenticates** with Firebase using email/password
2. **Fetches user info** to get all accessible courses
3. **Retrieves course structure** including all chapters
4. **For each chapter**, requests detailed information including all posts
5. **For each lesson**, renders the page via Playwright (headless Chromium) to extract the **valid HLS token** from the `<source>` tag
   - ⚠️ The API's `video.previewImg` token is **path-bound** (valid only for `preview.jpg`), so it cannot be reused for `hls.m3u8` — the rendered HTML is the only source of a working token
6. **Downloads videos** via yt-dlp with `--downloader ffmpeg`, `--continue`, `Referer`/`Origin` headers (satisfies Bunny CDN hotlink protection), and optional `--limit-rate`
7. **Resumes partial downloads** using deterministic `.part.mp4` temp files (videos) and HTTP `Range` headers (attachments)
8. **Auto-refreshes auth** when any API call returns `401 Unauthorized` (Firebase ID tokens expire after 1 hour)
9. **Saves descriptions** as formatted text files
10. **Downloads attachments** (PDFs, files) from each lesson — file detection is based on the **attachment name** (not just the URL), since signed CDN URLs often have no `.pdf` suffix
11. **Records access-denied chapters** in `.access_denied.json` when the API returns `CHAPTER_ACCESS_DENIED`
12. **Preserves chapter numbers** and lesson numbers in filenames
13. **Creates README.md** with course overview and progress

Everything is handled inside `dumper.py` with color-coded terminal output.

---

## 🔧 Troubleshooting

### Common Issues

| Issue                          | Solution                                      |
| ------------------------------ | --------------------------------------------- |
| Login failed                   | Check email/password and config values       |
| No courses found               | Verify school_id and tenant_id in config     |
| Video download fails (403)     | Ensure `base_url` matches the course site domain — Bunny CDN checks `Referer`/`Origin` |
| Video download fails (DRM)     | Widevine-protected; cannot download with yt-dlp |
| `Live HLS` warning             | Make sure `--downloader ffmpeg` is in the yt-dlp command |
| Playwright browser not found   | Run `playwright install chromium`            |
| Content not loading            | Try `--no-headless` to see the browser; check `debug` logs |
| Attachments report failure     | Fixed in current code — resume + size-check after `with` block |
| 401 Unauthorized mid-run       | Auto-refresh added — re-logs in and retries the failed request |
| `CHAPTER_ACCESS_DENIED` (400)  | Account doesn't have permission. Recorded in `.access_denied.json` — retry later with `--retry-access-denied` |
| `.tmp_*.part.mp4` files left   | These are partial downloads. Resume-enabled runs will continue them; `--no-resume` deletes on failure |

### Getting Your Config Values (Recap)

To get your `school_id`, `tenant_id`, and `firebase_api_key`:

1. Open browser DevTools (F12) → Network tab
2. Login to your memberspot site
3. Look for requests to `identitytoolkit.googleapis.com`
4. Extract values from the request payload

---

## 🤝 Contributing

Pull requests are always welcome.

You can help with:

- GUI interface
- Batch processing for multiple accounts
- Support for more memberspot platforms
- Performance improvements

---

## ⚠️ Disclaimer

This tool is for **personal backup purposes only**. Only download content you have legitimate access to and respect copyright laws. The authors are not responsible for any misuse of this tool.

---

## 📄 License

MIT License - see LICENSE file

---

## ⭐ Support

If you like this project, consider leaving a **star** ⭐ on GitHub.
It motivates further updates and improvements.

---

## 🔗 Links

- [Report Bug](https://github.com/bl4d3rvnner7/mymemberspot-dumper/issues)
- [Request Feature](https://github.com/bl4d3rvnner7/mymemberspot-dumper/issues)
