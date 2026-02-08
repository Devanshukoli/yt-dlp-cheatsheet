# yt-dlp-cheatsheet
my findings of `yt-dlp` 


### Question: If you want to download any **segment** of long youtube video. then here's the way you can do that...
- Use `--download-sections`
yt‑dlp has a flag that lets you specify start and end times:

```powershell
yt-dlp https://youtu.be/{youtube_number} --download-sections "*3725-3800" --recode-video mp4
```

- `--download-sections "*3725-3800"` → downloads only from **3725 seconds (1h 2m 5s)** to **3800 seconds (1h 3m 20s)**.  
- You can adjust the end time (`3800`) to whatever you want.  
- `--recode-video mp4` → ensures the output is MP4 (requires ffmpeg).  

👉 The `*` means “apply to all streams.” You can also use `video` or `audio` instead of `*` if you only want one.

