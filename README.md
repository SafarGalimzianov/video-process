# video-process
Useful commands for processing videos

## Commands Used
```bash
ffmpeg -i "input.mp4" -c:v libx265 -preset slow -crf 32 -vf scale=1280:720 -c:a aac -b:a 96k "output.mp4"
```

for muting clips change audio flags to
```bash
ffmpeg -i "input.mp4" -c:v libx265 -preset slow -crf 32 -vf scale=1280:720 -an "output.mp4"
```
---

## Parameter Breakdown

### 1. Input/Output Parameters
| Parameter | Description |
|-----------|-------------|
| `-i "input.mp4"` | Specifies the input video file path |
| `"output.mp4"` | Specifies the output video file path |

### 2. Video Codec Settings (`-c:v libx265`)
- **What it does**: Sets the video codec to H.265 (HEVC)
- **Why H.265**: 
  - 50% better compression than H.264
  - Maintains quality at lower bitrates
  - Modern standard for efficient video compression
- **Alternative**: `-c:v libx264` (H.264, more compatible but larger files)

### 3. Encoding Preset (`-preset slow`)
Controls speed vs compression efficiency trade-off:

| Preset | Speed | File Size | Use Case |
|--------|-------|-----------|----------|
| `ultrafast` | Fastest | Largest | Real-time streaming |
| `fast` | Fast | Medium-Large | Quick encoding |
| `medium` | Balanced | Medium | Default balance |
| `slow` | **Our choice** | **Smaller** | **Better compression** |
| `veryslow` | Slowest | Smallest | Maximum compression |

**Why we chose `slow`**: Best balance of compression efficiency and reasonable encoding time.

### 4. Quality Control (`-crf 32`)
CRF (Constant Rate Factor) controls visual quality:

| CRF Range | Quality | File Size | Use Case |
|-----------|---------|-----------|----------|
| 18-22 | Visually lossless | Very large | Professional/archival |
| 23-26 | High quality | Large | High-quality streaming |
| 27-30 | Good quality | Medium | Standard streaming |
| **31-34** | **Acceptable** | **Small** | **Our choice - aggressive compression** |
| 35+ | Poor quality | Very small | Emergency compression |

**Why CRF 32**: Aggressive compression for maximum size reduction while maintaining acceptable quality.

### 5. Video Scaling (`-vf scale=1280:720`)
- **What it does**: Resizes video to 1280x720 (720p HD)
- **Original resolution**: 1068x480
- **Effect**: Actually increased vertical resolution while standardizing to common format
- **Benefits**:
  - Standardized resolution
  - Compatible with most devices
  - Reasonable quality for file size

**Other scaling options**:
```bash
-vf scale=1920:1080    # 1080p Full HD
-vf scale=854:480      # 480p
-vf scale=iw*0.5:ih*0.5  # 50% of original size
```

### 6. Audio Codec (`-c:a aac`)
- **What it does**: Sets audio codec to AAC
- **Why AAC**: 
  - Universal compatibility
  - Good compression efficiency
  - Standard for MP4 containers
- **Alternative**: `-c:a copy` (copies original audio without re-encoding)

### 7. Audio Bitrate (`-b:a 96k`)
Controls audio quality vs file size:

| Bitrate | Quality | Use Case |
|---------|---------|----------|
| 320k | Excellent | Music/high-fidelity |
| 192k | Very good | Standard music |
| 128k | Good | General video content |
| **96k** | **Acceptable** | **Our choice - speech/general** |
| 64k | Poor | Voice-only content |

**Why 96k**: Sufficient for general video content, saves space.

---

## Compression Results Analysis

### File Size Reduction: 92.72%
- **Original**: 32.59 MB
- **Compressed**: 2.37 MB
- **Savings**: 30.22 MB

### What Contributed to Size Reduction:
1. **H.265 codec**: ~30-50% size reduction vs H.264
2. **High CRF (32)**: Aggressive quality reduction for size savings
3. **Low audio bitrate (96k)**: Reduced audio file size
4. **Resolution standardization**: Optimized pixel count

### Quality Trade-offs:
- ✅ Resolution maintained at acceptable HD level
- ⚠️ Some visual quality loss due to high CRF
- ✅ Audio quality sufficient for speech/general content
- ✅ Compatible with most modern devices

---

## Alternative Settings for Different Use Cases

### For Better Quality (Larger File)
```bash
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 26 -vf scale=1280:720 -c:a aac -b:a 128k output.mp4
```

### For Maximum Compression (Lower Quality)
```bash
ffmpeg -i input.mp4 -c:v libx265 -preset fast -crf 35 -vf scale=854:480 -c:a aac -b:a 64k output.mp4
```

### For Balanced Approach
```bash
ffmpeg -i input.mp4 -c:v libx265 -preset medium -crf 28 -vf scale=1280:720 -c:a aac -b:a 128k output.mp4
```

### For Best Compatibility (H.264)
```bash
ffmpeg -i input.mp4 -c:v libx264 -preset medium -crf 26 -vf scale=1280:720 -c:a aac -b:a 128k output.mp4
```

---

## Tips for Optimization

1. **Test with small clips first**: Try different settings on 30-second clips
2. **Consider content type**: Animation compresses better than live-action
3. **Monitor encoding time**: `slow` preset can take 2-3x longer than `medium`
4. **Check compatibility**: H.265 requires newer devices/players
5. **Backup originals**: Always keep original files before compression

---

## Understanding the Output

During encoding, FFmpeg shows:
- **fps**: Frames processed per second
- **speed**: Encoding speed relative to playback speed
- **bitrate**: Target bitrate being achieved
- **size**: Current output file size

The final summary shows: