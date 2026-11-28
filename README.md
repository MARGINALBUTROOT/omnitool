<div align="center">
  <img src="assets/omnitool-banner.svg" alt="OmniTool — media toolkit" width="100%" />
</div>

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![ffmpeg](https://img.shields.io/badge/ffmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

</div>

# OmniTool

**OmniTool** is a bilingual media toolkit that brings download, conversion, compression, cutting and video creation into one web app.

---

## Features

- **Downloader** — download video/audio from YouTube, Instagram, TikTok, Twitter/X, SoundCloud and more; save as MP4 or MP3.
- **Compressor** — reduce video size while keeping quality.
- **File tools** — convert video/audio formats, create and extract ZIP archives.
- **PDF converter** — convert images, text and Word documents to PDF.
- **Document editor** — edit TXT/DOCX files in the browser and save as TXT or DOCX.
- **Creator tools** — download Twitch/Kick VODs, cut a selected range, and build slideshow videos from photos with music.
- **Video cutter** — cut uploaded or downloaded videos by time range.

---

## Quick start

```bash
npm install
npm start
```

The server runs at `http://localhost:3000` by default. On first run, `yt-dlp` and the DejaVu Sans font are downloaded automatically.

---

## Environment variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Server port (default `3000`) |
| `YOUTUBE_API_KEY` | No | If set, uses the official YouTube API for video metadata |
| `COOKIE_ADMIN_TOKEN` | No | If set, protects the `/api/cookies` endpoint |

---

## Notes

- `cookies.txt` / `kick.txt` are created at runtime and ignored by `.gitignore`.
- **Never commit real cookie data or credentials.**
- Video/audio processing uses `ffmpeg` (bundled static binary) and `yt-dlp` (downloaded on first run).
- Railway deployment is ready via `railway.json` (`node server.js`).

---

## Tech stack

Node.js, Express, yt-dlp, ffmpeg, pdf-lib, mammoth, docx, archiver/adm-zip, vanilla HTML/CSS/JS.

---

## License

See the repository for license details.

---

<details>
<summary><b>🇹🇷 Türkçe</b></summary>

<br />

# OmniTool

**OmniTool**, video/ses indirme, dönüştürme, sıkıştırma, kesme ve video oluşturma işlerini tek bir sitede toplayan iki dilli bir medya araç setidir.

## Özellikler

- **İndirici** — YouTube, Instagram, TikTok, Twitter/X, SoundCloud ve daha fazlasından video/ses indirir; MP4 veya MP3 olarak kaydeder.
- **Sıkıştırıcı** — video dosyalarını kaliteyi koruyarak küçültür.
- **Dosya araçları** — video/ses formatlarını dönüştürür, ZIP oluşturur/açar.
- **PDF dönüştürücü** — resim, metin ve Word belgelerini PDF’ye çevirir.
- **Belge düzenleyici** — TXT/DOCX dosyalarını tarayıcıda düzenler.
- **Yayın araçları** — Twitch ve Kick VOD’larını indirir, istenen bölümü keser.
- **Video kesici** — yüklenen veya indirilen videoyu zaman aralığına göre keser.
- **Video yapıcı** — fotoğraflardan geçiş efektli, arka plan müzikli slayt videosu oluşturur.

## Kurulum

```bash
npm install
npm start
```

Varsayılan adres: `http://localhost:3000`

## Notlar

- `cookies.txt` / `kick.txt` çalışma zamanında oluşur ve `.gitignore` içindedir.
- **Gerçek çerez verisi veya kimlik bilgisi commit etmeyin.**
- `ffmpeg` ve `yt-dlp` otomatik olarak hazırlanır.
- Railway deploy için `railway.json` hazırdır.

</details>

---

<div align="center">

**Built by [_rootx_](https://github.com/MARGINALBUTROOT)**  
[GitHub](https://github.com/MARGINALBUTROOT) · [Website](https://www.thisrootx.online/)

</div>
