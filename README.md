# ☣️ Toxic Anime Bot 🎥

A fully offline-powered local Telegram anime bot built with ❤️ for anime lovers. Fetch anime from **4 APIs**, watch/download in **up to 4K**, get **AI-color enhanced covers**, roast yourself for fun, and much more — all directly from Telegram.

## 🚀 Features

- 🔍 `/search <anime>` — Search from 4 APIs with rich AI-enhanced cover images  
- 🎲 `/random` — Get random anime with auto-tag banners  
- 📺 `/ongoing` — View currently airing anime  
- 🔮 `/upcoming` — Check upcoming anime with countdown  
- ✅ `/finished` — Browse completed series  
- 💀 `/roastme` — Get roasted using AI, Reddit, and Twitter  
- ⚙️ `/settings` — Control:
  - Video quality: `360p`, `480p`, `720p`, `1080p`, `1440p`, `4K`
  - Dual Audio: On/Off
  - Roast Level: `Mild`, `Toxic`, `Insane`
- 📦 Auto-loaded metadata:  
  - 📦 **Title**  
  - 🎬 **Genre**  
  - 🏷️ **Studio + Sub/Dub**  
  - 🕒 **Episodes + Status**  
  - 📸 **AI-enhanced Cover Image**  
  - ▶️ **Watch Now / Download** links

## 📦 APIs Used

- [JustalK/ANIME-API](https://github.com/JustalK/ANIME-API)  
- [Oshan96/monkey-dl](https://github.com/Oshan96/monkey-dl)  
- [5rahim/seanime](https://github.com/5rahim/seanime)  
- [jakepurple13/OtakuWorld](https://github.com/jakepurple13/OtakuWorld)  
- [anidl/multi-downloader-nx](https://github.com/anidl/multi-downloader-nx) (for actual download handling)

## 🧠 AI Enhancements

- 🔧 Color reconstruction for all anime thumbnails  
- 🎨 Auto-upscaled to `1440p` and `4K` with optional dual audio  
- 🧠 Roasting powered by OpenAI, Reddit & Twitter

## 💾 Local Setup

Runs fully **offline** — no VPS or cloud dependency.

```bash
git clone https://github.com/YOUR-USERNAME/toxic-anime-bot.git
cd toxic-anime-bot
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python bot.py
