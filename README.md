# Drive Video Processor

Google Drive থেকে ভিডিও Download করে CPU দিয়ে FFmpeg-এর মাধ্যমে H.264 MP4 (Maximum 720p) Encode এবং Gofile-এ Upload করার Node.js Web Application।

## Features

- Google Drive Link থেকে Video Download
- Original Filename Auto Detection
- FFmpeg CPU Encoding
- H.264 / MP4 Output
- Maximum 720p Resolution
- Adjustable CRF and Preset
- AAC Audio Encoding
- Encoding Progress and Speed
- Job Queue System
- Gofile Guest / API Token Upload
- Failed Job Retry
- Encoded File Download
- Automatic Local Output Cleanup

---

## 1. Requirements

নতুন Codespace, Ubuntu VPS বা Linux Server-এ নিচের সফটওয়্যারগুলো লাগবে।

| Software | Requirement |
|---|---|
| Node.js | 18+ |
| npm | Node.js-এর সঙ্গে |
| Python | Python 3 |
| pip | Python Package Installer |
| FFmpeg | Video Encoding |
| FFprobe | Video Duration Detection |
| gdown | Google Drive Download |
| zip / unzip | Optional |

---

## 2. Ubuntu / Codespaces Setup

প্রথমে System Update করো:

```bash
sudo apt update
sudo apt upgrade -y
```

প্রয়োজনীয় Packages Install:

```bash
sudo apt install -y \
  curl \
  git \
  ffmpeg \
  python3 \
  python3-pip \
  python3-venv \
  zip \
  unzip
```

### Node.js Install

Node.js 18 বা তার বেশি Version প্রয়োজন।

Node.js আগে থেকেই থাকলে Version Check:

```bash
node -v
npm -v
```

Node.js ইনস্টল না থাকলে NodeSource ব্যবহার করে Node.js 22 Install:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

আবার Check:

```bash
node -v
npm -v
```

---

## 3. Project Setup

Repository Clone করো:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Project Folder-এ প্রবেশ করো:

```bash
cd video-processor
```

যদি ZIP Upload করে থাকো:

```bash
unzip video-processor.zip
cd video-processor
```

Node.js Dependencies Install:

```bash
npm install
```

এটি `package.json`-এ থাকা সব Dependency Install করবে।

যদি `package.json` না থাকে:

```bash
npm install express axios form-data
```

---

## 4. Python gdown Setup

Google Drive থেকে Download করার জন্য `gdown` প্রয়োজন।

Ubuntu-তে Virtual Environment তৈরি করো:

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

Install:

```bash
pip install --upgrade pip
pip install gdown
```

Check:

```bash
gdown --version
```

**Important:** প্রতিবার নতুন Terminal Session-এ কাজ শুরু করলে প্রয়োজন হলে Virtual Environment Activate করতে হবে:

```bash
source .venv/bin/activate
```

---

## 5. FFmpeg Verification

FFmpeg এবং FFprobe ঠিকমতো Install হয়েছে কি না Check করো:

```bash
ffmpeg -version
```

```bash
ffprobe -version
```

দুটোই Version দেখালে Installation সফল।

---

## 6. Environment Variables

Gofile API Token ব্যবহার করলে সেটি Environment Variable হিসেবে রাখতে হবে।

```bash
export GOFILE_TOKEN='YOUR_GOFILE_API_TOKEN'
```

Token ছাড়া Guest Mode ব্যবহার করতে চাইলে:

```bash
unset GOFILE_TOKEN
```

### Local Output Cleanup

Successful Gofile Upload-এর পরে Local Output Delete করতে:

```bash
export CLEANUP_AFTER_UPLOAD=true
```

Output File রেখে দিতে:

```bash
export CLEANUP_AFTER_UPLOAD=false
```

**Security:** API Token কখনো GitHub Repository, Frontend JavaScript বা Public Code-এ রাখবে না।

Gofile API Documentation:

https://gofile.io/api

---

## 7. Start Application

প্রথমে Project Directory-তে থাকো:

```bash
cd video-processor
```

Virtual Environment Activate:

```bash
source .venv/bin/activate
```

Server Start:

```bash
npm start
```

Expected Output:

```text
Video Processor running on port 8000
Gofile Token: Configured
```

Guest Mode হলে:

```text
Video Processor running on port 8000
Gofile Token: Not Configured (Guest Mode)
```

---

## 8. Access Web Interface

Browser থেকে Open করো:

```text
http://localhost:8000
```

GitHub Codespaces হলে Port 8000 Forward করে Browser-এ Open করো।

**Security:** Public Internet-এ Port 8000 প্রকাশ করার আগে Authentication এবং Access Control যোগ করো। বর্তমানে Application-এ Login System নেই।

---

## 9. Health Check

Application Running আছে কি না পরীক্ষা:

```bash
curl http://localhost:8000/api/health
```

Expected Response:

```json
{
  "status": "ok",
  "ffmpeg": true,
  "queueLength": 0,
  "active": false,
  "gofileTokenConfigured": true
}
```

---

## 10. Encoding Configuration

`server.js`-এর শুরুতে নিচের Settings পাওয়া যাবে:

```js
const MAX_QUEUE = 20;
const THREADS = 4;
const PRESET = "veryfast";
const CRF = 22;
```

### Recommended Settings

| Setting | Value |
|---|---|
| Video Codec | H.264 / libx264 |
| Resolution | Maximum 720p |
| Preset | veryfast |
| CRF | 22 |
| Audio Codec | AAC |
| Audio Bitrate | 128 kbps |
| Threads | 4 |

### Preset Options

| Preset | Encoding Speed | Compression Efficiency |
|---|---|---|
| ultrafast | Very Fast | Low |
| superfast | Fast | Low |
| veryfast | Faster | Moderate |
| faster | Moderate | Better |
| fast | Slower | Better |
| medium | Slower | Higher |

Preset দ্রুত করলে সাধারণত একই CRF-এ Output File বড় হতে পারে।

### CRF

- CRF 18: Higher Quality, Larger File
- CRF 22: Balanced Quality
- CRF 25: Smaller File, Some Quality Loss
- CRF 27: More Compression, More Quality Loss

---

## 11. Project Directory Structure

```text
video-processor/
│
├── server.js
├── package.json
├── package-lock.json
├── public/
│   ├── index.html
│   ├── app.js
│   └── style.css
│
├── .venv/
│
└── work/
    ├── downloads/
    └── outputs/
```

`work/` Folder-এ Download করা এবং Encoded Video রাখা হয়।

---

## 12. Common Troubleshooting

### Error: Cannot find module 'express'

কারণ: Node.js Dependencies Install করা হয়নি।

সমাধান:

```bash
npm install
```

### Error: gdown command not found

সমাধান:

```bash
source .venv/bin/activate
pip install gdown
```

### Error: ffmpeg not found

সমাধান:

```bash
sudo apt update
sudo apt install -y ffmpeg
```

### Error: Gofile 403 Forbidden

সম্ভাব্য কারণ:

- Account File Size Limit
- Storage Quota Exceeded
- Invalid API Token
- Upload Permission সমস্যা

Gofile API Documentation পরীক্ষা করো:

https://gofile.io/api

### Error: Duration পড়া যায়নি

FFprobe পরীক্ষা:

```bash
ffprobe -v error \
  -show_entries format=duration \
  -of default=noprint_wrappers=1:nokey=1 \
  input.mp4
```

### Port 8000 Already in Use

অন্য Port-এ চালাতে:

```bash
PORT=8001 npm start
```

---

## 13. Useful Commands

| কাজ | Command |
|---|---|
| Start Server | `npm start` |
| Install Dependencies | `npm install` |
| Check Node | `node -v` |
| Check npm | `npm -v` |
| Check FFmpeg | `ffmpeg -version` |
| Check FFprobe | `ffprobe -version` |
| Check gdown | `gdown --version` |
| List Output | `ls -lh work/outputs/` |
| Stop Server | `Ctrl + C` |

---

## 14. Important Notes

- Application CPU-based FFmpeg Encoding ব্যবহার করে।
- Encoding Speed Server CPU এবং Video Source-এর ওপর নির্ভরশীল।
- 720p হলো সর্বোচ্চ Output Resolution; ছোট ভিডিও Upscale করা হয় না।
- Queue এবং Job Information বর্তমানে Memory-তে রাখা হয়।
- Server Restart করলে In-memory Job History হারিয়ে যাবে।
- Failed Upload হলে Local Output সাধারণত সংরক্ষিত থাকে।
- Gofile Upload-এর জন্য Account Quota এবং API Rules প্রযোজ্য।
- Application বর্তমানে Authentication ছাড়া চলে; Production Deployment-এর আগে Security ব্যবস্থা যোগ করা প্রয়োজন।

---

## License

নিজের প্রয়োজন অনুযায়ী License যোগ করো।
