# Android Photo Recovery (rooted phone)

Recover recently-deleted photos from a **rooted Android** phone over USB.

> **Honest expectations:** Modern Android encrypts internal storage (FBE), so
> byte-level "carving" of deleted originals usually **fails** (the data is
> crypto-shredded on delete). The real wins come from the **trash** and
> **thumbnail** steps below — photos deleted in the last ~30 days are often
> still physically on disk, just renamed `.trashed-...`. Run those first.
>
> This is NOT "AI" — photo recovery is a data/forensics task, not an AI one.
> Anyone selling "AI photo recovery" is mostly marketing.

## 1. One-time setup

1. **Install ADB (platform-tools)**
   - Download: https://developer.android.com/tools/releases/platform-tools
   - Unzip somewhere, e.g. `C:\platform-tools`
   - Add that folder to your Windows PATH (or just `cd` into it before running).
   - Verify in a new terminal: `adb version`

2. **Enable USB debugging on the phone**
   - Settings → About phone → tap *Build number* 7× to unlock Developer Options.
   - Settings → Developer options → enable **USB debugging**.
   - Plug phone into PC, tap **Allow** on the "Allow USB debugging?" popup.

3. **Confirm root** (you said the phone is rooted)
   - The script runs commands via `su -c '...'`. When prompted on the phone by
     your root manager (Magisk), tap **Grant**.

## 2. Run it (in order — stop when you get your photos)

```powershell
cd c:\xampp\htdocs\laravel_project\android_photo_recovery

python recover.py check                       # verify adb + device + root
python recover.py trash       --out recovered # BEST: .trashed-* + app trash
python recover.py thumbnails  --out recovered # lower-res cached copies
```

Recovered files land in `recovered\trashed\` and `recovered\thumbnails\`.

### Last resort: raw partition carving (low odds on encrypted phones)

```powershell
python recover.py image  --out userdata.img            # dump partition (slow, huge)
python recover.py carve  userdata.img --out recovered  # scan it for JPEG/PNG
```

`carve` also works on **any** disk image or SD-card image you make yourself,
with no phone attached.

## What it recovers, by file type

| Type                         | Best step      | Odds (deleted 2 days ago) |
|------------------------------|----------------|---------------------------|
| 📷 Photos (jpg/png/heic/...) | `trash`        | **High** — full originals |
| 🎥 Videos (mp4/mkv/3gp/...)  | `trash`        | **Good** if trashed; carving is unreliable |
| 📄 Documents (pdf/docx/xls)  | `trash`+`carve`| Low–medium — only PDFs carve cleanly |

The `trash` and `thumbnails` steps now scan for photos, videos **and**
documents. The `carve` step extracts photos (jpg/png/gif) and **PDF** documents;
videos and Office files (docx/xlsx) rarely carve cleanly, so recover those via
`trash`.

## What actually works, ranked

| Step          | What it finds                              | Odds (deleted 2 days ago) |
|---------------|--------------------------------------------|---------------------------|
| `trash`       | Full-quality originals renamed `.trashed-` | **High**                  |
| Google Photos | Cloud backup (check photos.google.com)     | **Highest, if backup on** |
| `thumbnails`  | Low-res cached previews                     | Medium                    |
| `image`+`carve` | Carved photos + PDFs from raw bytes      | Low (encrypted phones)    |

## Also check (no tool needed)
- **Recently Deleted / Trash** folder inside the Gallery / Google Photos app
  (keeps deleted photos ~30–60 days — often the instant fix).
- **photos.google.com** → Trash, if Google Photos backup was ever on.
- Samsung Cloud / Mi Cloud / OneDrive gallery sync.

## Troubleshooting
- `adb not found` → platform-tools isn't on PATH. Reopen terminal after editing PATH.
- `no device detected` → USB debugging off, cable is charge-only, or popup not accepted.
- `Could NOT get root` → approve the Magisk/su prompt on the phone screen.
- Pulls fail on `/data/media` → root not granted; `/sdcard` paths may still work.
```
