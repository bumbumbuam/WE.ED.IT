# 🎬 WE.ED.IT AI Director Pipeline - QUICK START GUIDE

## What is This?

State-of-the-Art Cinematic Music Video Director - An AI system that:

- **Analyzes** your music (ID3 tags, BPM, energy, song structure)
- **Indexes** your video clips with semantic understanding
- **Matches** clips to music moments using vector logic
- **Renders** a complete music video with synchronized effects
- **Scores** output for virality with actionable improvement tips

**Vision:** "Musik dirigiert. KI schneidet. Du kreierst." (Music directs. AI cuts. You create.)

---

## 📋 Prerequisites

### Required Software

- **Python 3.8+** with pip
- **ffmpeg** (for video encoding)
- Video clips organized by tags in filenames

### Required Python Packages

```bash
pip install eyed3 librosa scikit-learn numpy pandas opencv-python psutil
```

---

## 🚀 Usage

### Basic Command

```bash
python "State-of-the-Art Cinematic.py" \
  --song "path/to/your_music.mp3" \
  --clips_dir "path/to/video/clips" \
  --output_dir "path/to/output"
```

### Full Options

```bash
python "State-of-the-Art Cinematic.py" \
  --song "D:\Oidasheim\NFOs\teST\snd" \
  --clips_dir "D:\Oidasheim\NFOs\teST\9zu16" \
  --output_dir "./done" \
  --orientation landscape \
  --max_duration 90 \
  --min_segment 0.5
```

### Environment Variables (Optional)

Set once to use as defaults:

```powershell
# PowerShell
$env:OIDASHEIM_ROOT = "D:\Oidasheim"
$env:CLIPS_DIR = "H:\my_clips"
$env:AUDIO_DIR = "F:\music_library"
```

---

## 📁 Directory Structure

```
your_workspace/
├── clips/                    ← Video source pool
│   ├── wide_action_pov.mp4  ← Auto-tagged from filename
│   ├── close_face_dance.mp4
│   └── pan_landscape.mp4
├── output/                   ← Rendered videos go here
└── State-of-the-Art Cinematic.py
```

---

## 🎯 Video Clip Naming Convention

Auto-tagging extracts tags from your clip filenames:

```
Format: [shot_type]_[movement]_[emotion]_[anything].mp4

Examples:
- "wide_pan_euphoric_street.mp4"           → shot=wide, movement=pan, emotion=euphoric
- "close_face_intense_vocal_break.mp4"     → shot=close, movement=none, emotion=intense
- "drone_orbit_energetic_verse.mp4"        → shot=drone, movement=orbit, emotion=energetic

Recognized Tags:
  Shot Types: wide, close, medium, drone, pov, extreme
  Movements: pan, zoom, orbit, static, tracking, tilt
  Emotions: happy, sad, intense, euphoric, dark, angry, calm, energetic
```

---

## 🎼 Music Analysis

The system automatically extracts:

- **Title, Artist, Genre, BPM** from ID3 tags
- **Song Structure**: Intro, Verse, Chorus, Bridge, Drop, Outro
- **Energy Levels**: Per-section RMS analysis
- **Scratch Zones**: Detected for special effects
- **Semantic Vectors**: Genre + mood profiling

---

## 🧬 Vector-Based Matching

Four orthogonal vectors drive clip selection:

| Vector | Weights | Example |
|--------|---------|---------|
| **Gender** | 20% | Male artist → favor intense, energetic clips |
| **Style** | 25% | Hip-hop → favor close-ups, faster cuts |
| **Energy** | 30% | High-energy drop → favor drone/wide shots |
| **Story** | 25% | Intro narrative → favor pov/tracking shots |

Result: **Cosine similarity matching** on combined 9-dimensional semantic space.

---

## 📊 Viral Score Output

After rendering, you'll see:

```
======================================================================
🎥 VIRAL SCORE: 74/100

💡 Improvement Tips:
   +15 Potential: Increase close-up face cuts from 12% to 30%
   +12 Potential: Boost color variance with more scene cuts
   +8 Potential: Align more clips with detected musical drops

📊 Detail Metrics: {face_cuts: 12%, avg_motion: 0.63, color_var: 0.28}
======================================================================
```

**What This Means:**

- **74/100**: Solid viral potential (60+ is good)
- **Tips**: Concrete, actionable suggestions to improve
- **Metrics**: Debug data for fine-tuning

---

## ⚙️ Hardware Acceleration

System auto-detects your GPU and optimizes encoding:

```
📊 Hardware-Info: ✅ GPU erkannt: NVIDIA (NVIDIA GeForce RTX 3080) | ✅ Ausreichend RAM: 4K ist m��glich
```

### Supported GPUs

- **NVIDIA**: CUDA h264_nvenc, h265_nvenc
- **AMD**: ROCm hevc_amf
- **Intel**: Quick Sync h264_qsv
- **Apple**: VideoToolbox h264_videotoolbox
- **Fallback**: CPU libx264 (slower but always works)

---

## 🔥 Console Output Guide

```
🎬 Initialisiere WE.ED.IT Framework-Layer...                    ← Starting
📁 Basis-Ordner: D:\Oidasheim                                    ← Base paths
📊 Hardware-Info: ✅ GPU erkannt...                             ← GPU detected
🎥 Scanne Video-Vault mit Symlink-Support...                    ← Finding clips
🎵 Führe Vollständige Audio-Analyse durch...                    ← Analyzing music
   🎤 Artist: 089
   🎵 Titel: Afrika
   🎼 Genre: Hip-Hop | BPM: 95
   📊 Song-Struktur: intro, verse, chorus, drop, outro
   🔊 Drops erkannt: 3
   🎛️ Scratching-Zonen: 2
✂️ Erzeuge Regieschnittmuster mit Beat-Alignment...             ← Creating segments
🧬 Generiere Video aus 45 Segmenten mit Vector-Matching...     ← Rendering
   🎬 [001/045] 0.50s → 1.22s | FX: NORMAL | Clip: wide_pan_euphoric.mp4
   🎬 [002/045] 1.22s → 2.15s | FX: WOBBLE-ZOOM | Clip: close_face_intense.mp4
   ...
🎥 VIRAL SCORE: 74/100                                         ← Final score
💡 Verbesserungstipps: ...                                      ← Tips
⚡ Musikvideo erfolgreich exportiert                            ← Done!
```

---

## 🐛 Troubleshooting

### "No clips found"

→ Check `--clips_dir` path exists and contains .mp4/.mov files

### "FFmpeg not found"

→ Install ffmpeg: `choco install ffmpeg` (Windows)

### "Import error for numpy/librosa"

→ Run: `pip install --upgrade numpy librosa scikit-learn`

### "Out of memory"

→ Reduce clip resolution or use smaller file format

### "GPU not detected"

→ Install vendor SDK (NVIDIA CUDA, AMD ROCm, Intel Media Driver)

---

## 📈 Performance Tips

1. **Pre-process clips** to 1080p/30fps for faster analysis
2. **Use SSD storage** for clip pool (much faster indexing)
3. **Enable GPU acceleration** (10-20x speedup vs CPU)
4. **Run during off-peak hours** (ffmpeg uses all CPU threads)
5. **Organize clips by theme** in subdirectories for easier tagging

---

## 🎓 Advanced: Customizing Pipeline

Edit constants in the script:

```python
# Semantic vector weights (line ~850)
total_sim = (gender_sim * 0.2 +      # ← Change to 0.3 for more gender-matching
             style_sim * 0.25 +      # ← Change for style emphasis
             energy_sim * 0.3 +      # ← Primary driver of matching
             story_sim * 0.25)       # ← Narrative alignment

# Viral score formula (line ~920)
viral_score = (
    face_cut_ratio * 30 +           # ← Weight face cuts more
    avg_motion * 25 +
    ...
)
```

---

## 📞 Support

For issues, check:

1. **Clip naming** - Use standardized format
2. **Path encoding** - Avoid special characters in paths
3. **Audio format** - Must be MP3 or WAV
4. **Dependencies** - Run bootstrap install

---

**Made with ❤️ for creators. Musik dirigiert. KI schneidet. Du kreierst.**
