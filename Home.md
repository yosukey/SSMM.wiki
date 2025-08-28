# Quick Usage & Requirements (for users)

## Project Folder

 - Create one project folder that contains the slide-deck PDF and any audio/video files used with it.
 - Exactly one PDF must exist at the top level of the project folder. If multiple PDFs are found there, the app will raise an error.
 - Subfolders are ignored when searching for the slide-deck PDF, so you may place other assets (including extra PDFs) inside subfolders without affecting detection.

### PDF Requirements

 - All pages must be the same size/aspect ratio.
 - For best results, the PDF’s aspect ratio should match the target video (16:9 or 4:3). Otherwise, black bars (letterboxing) may appear.
 - Do not password-protect the PDF (encrypted/passworded PDFs are not supported).

### Audio Requirements

 - Supported formats: WAV, AAC, MP3, FLAC.
 - Files using uncommon or proprietary encodings may not be supported.
 - Multichannel audio is accepted; it will be conformed to the output video’s channel count (e.g., downmixed to stereo).