# Simple Slideshow Movie Maker (SSMM) - Brief User Guide

This guide provides a quick overview of the requirements and best practices for using the Simple Slideshow Movie Maker.

## Project Folder Setup

- Create one project folder that contains the slide-deck PDF and any audio/video files used with it.
- **Exactly one PDF** must exist at the top level of the project folder. If multiple PDFs are found there, the app will raise an error.
- Subfolders are ignored when searching for the slide-deck PDF, so you may place other assets (including extra PDFs) inside subfolders without affecting detection.

---

## File & Asset Requirements

### PDF Requirements

- All pages in your PDF should ideally be the same size and aspect ratio.
- For best results, the PDF’s aspect ratio should match the target video resolution (16:9 or 4:3). Otherwise, black bars (letterboxing) will be added to make it fit.
- Do not use a password-protected or encrypted PDF, as the application will be unable to open it.

### Audio Requirements

- **Supported formats**: WAV, AAC, MP3, FLAC.
- Files using uncommon or proprietary encodings may not be supported.
- Multichannel audio is accepted; it will be automatically conformed to the output video’s channel count (e.g., downmixed to stereo).

### Video Requirements (for Picture-in-Picture)

- **Supported formats**: MP4, MOV, and AVI are the recommended container formats.
- **Variable Frame Rate (VFR)**: VFR videos (often from screen recordings or mobile phones) are **automatically converted** to a constant frame rate to prevent audio sync issues. It is recommended to check the final output carefully.
- **Interlaced Video**: Interlaced footage is **automatically deinterlaced** to ensure smooth playback.
- **Vertical Video**: Videos with rotation metadata will be **automatically rotated** to the correct orientation.
- **High Frame Rate**: If a source video's frame rate is higher than the project's output FPS, frames will be dropped, which may result in less smooth motion.

---

## Key Features Explained

### Picture-in-Picture (PinP) Settings

- **Position**: Place the video overlay in one of five fixed positions: Center, Upper Left, Upper Right, Bottom Left, or Bottom Right.
- **Scale**: Set the size of the overlay as a **percentage of the main video's height**.
- **Effects**: Apply various visual effects to the PinP video:
    - **Shape (select one)**: 
        - **Circle**:
            - This effect crops your rectangular PinP video into a perfect circle, which is great for a profile picture or "webcam" style of presentation.
            - How it works: The circle is always centered within your PinP video frame. Its diameter is equal to the shorter side of your video. For example, on a standard widescreen (1920x1080) video, the diameter of the circle will be 1080 pixels. This ensures the circle never looks stretched or distorted.
        - **Chroma key** (green screen)
            - This effect makes the background of your video transparent, allowing you to appear directly over your slide content without a rectangular box around you.
            - Limitations: You cannot change the target color (it is always green). The sensitivity and edge-blending settings are pre-configured to work in most common lighting conditions and cannot be adjusted through the user interface.
        - **Vignette**
            - This effect adds a subtle, artistic darkening to the corners and edges of your PinP video.
            - Limitations: The intensity and size of the vignette effect are a standard preset and cannot be adjusted.
    - **Color (select one)**: Grayscale, Sepia, or Negative.
        - The Color effects are mutually exclusive with the Chroma key effect. You cannot select a Color effect and the Chroma key effect at the same time.
    - **Processing (select any)**: Horizontal Flip, Vertical Flip, Blur, or Pixelate.

### Intervals & Transitions

The interval is created by holding a static image of the **last frame** of the current slide for the first half of the duration, and then showing a static image of the **first frame** of the next slide for the second half.

- **Interval to Next**: The duration (in seconds) between slides.
- **Transition to Next**: An animated effect (e.g., Fade, Wipe) that plays during the "Interval to Next" period.
- **Transition Gallery**: You can preview all available animation effects by opening the **Transition Gallery** from the "Tools" menu.
- **Requirement**: To use a transition, the **"Interval to Next" must be greater than 0 seconds**.
- The **final slide** does not have interval or transition settings.

### Loudness Normalization

- This feature ensures consistent audio levels throughout your video by adjusting the volume to the **EBU R128 standard**.
- **Modes**:
    - **1-Pass (Faster)**: A quick method suitable for most cases.
    - **2-Pass (Recommended)**: A more accurate method that takes longer but provides better results.
- **Note**: This option requires re-encoding the final audio track, adding to the total processing time.

### Watermarks

- Overlay a text watermark on your video for branding or review purposes.
- **Customization Options**: Text content, opacity, color, font, size (as a % of video height), rotation (None, 45°, -45°), and tiling across the screen.

### YouTube Chapters

- When enabled, the app generates a `.txt` file with timestamps and titles. You can paste this directly into your YouTube video description to create chapters.
- **YouTube Requirements**:
    - The first chapter **must start at 00:00** (i.e., Slide 1 must have a chapter title).
    - A **minimum of 3 chapters** is required.
    - Each chapter must be at least **10 seconds long**.

### Output & Temporary Files

- **Temporary Files**: During processing, the app creates intermediate files in a `movie-temp-...` folder. By default, this folder is **deleted automatically** on completion. You can uncheck "Delete Temporary Files" to keep it for debugging.
- **Output Location**: For best performance, select an output folder on a **fast, local drive (SSD)**. Avoid using network drives or slow external storage.

---

## How to Avoid Validation Errors (The "Don'ts")

### Project Files & Folders

- **Don't** leave the project folder without a PDF file.
- **Don't** place more than one PDF file in the root of the project folder.
- **Don't** use a PDF that is password-protected or encrypted.

### Slide Settings

- **Don't** leave any slides unassigned. Every slide must be set to an audio/video file or **"SILENT"**.
- **Don't** set a transition effect if the "Interval to Next" is 0 seconds.
- **Don't** enable YouTube chapter export without meeting YouTube's requirements (first chapter at 00:00, 3+ chapters, 10+ seconds per chapter).

### Output Settings

- **Don't** use illegal characters (`<>:"/\|?*`) in your output filename.
- **Don't** use filenames that are excessively long or are reserved system names (e.g., `CON`, `PRN`).
- **Don't** leave the output filename blank.

### Environment & Encoder Settings

- **Don't** run the application without a valid FFmpeg and ffprobe installation.
- **Don't** select a hardware encoder if it is not functioning correctly (e.g., due to outdated drivers). Switch to software encoding ("None") if errors occur.
- **Don't** use incompatible settings, such as the Apple VideoToolbox encoder with "Quality (CQP/CRF)" mode.

---

## About the Project File (`settings.toml`)

The `settings.toml` file saves your entire project configuration.

- **Do Not Edit This File Manually**
    This file is auto-generated. Manually changing its contents is not recommended and may lead to data loss or cause the application to crash. **Always use the application's user interface to modify your settings.**

- **You Must Validate Before Saving**
    You can only save your project ("File > Save Project Settings...") **after** running a successful validation (`Check Files`).

- **Save Location**
    It is highly recommended to save the `settings.toml` file directly inside your project folder. This makes your project self-contained and easy to manage.

- **How to Load a Project**
    1.  **Launch Argument (Recommended):** Launch the application with the path to your `settings.toml` file as a command-line argument (e.g., `python main.py /path/to/your/settings.toml`).
    2.  **"Load Project" Menu:** Use **"File > Load Project Settings..."** to select your `.toml` file. If a `settings.toml` exists in the current project folder, the app will ask to load it first.
    3.  **Note on Folder Selection:** The **"1️⃣ Select Project Folder"** button will **not** automatically load a `.toml` file. This action always starts a *new* project from the PDF in the selected folder.