# FFmpeg commands

For putting generated clips and audio the user already has together on their own computer. Patterns marked [F] are from the official FFmpeg pages read on 2026-12-09 (https://ffmpeg.org/ffmpeg.html, https://ffmpeg.org/ffmpeg-filters.html, https://ffmpeg.org/ffmpeg-formats.html). For anything else, say you have no source and point to https://ffmpeg.org/ffmpeg.html.

## Ground rules for every command
- Only the user's own files on their own computer, named by them.
- Start every command with `ffmpeg -n`. "-n" means "Do not overwrite output files, and exit immediately if a specified output file already exists." Never `-y`. [F]
- The output always gets a new name. Never the input name, never a delete, move or rename of an original.
- Show the exact command, say in one line what it makes, then wait for a yes. A list is shown in full and approved as a list. Straight quotes; file names with spaces in quotes.

## 1. Check
- `ffmpeg -version` shows whether FFmpeg is installed. Not installed: point to https://ffmpeg.org/download.html; never install anything yourself. [F]
- `ffprobe -hide_banner -show_format -show_streams clip.mp4` shows length, size, codecs and streams. Run it on every generated clip first: clips from different tools often differ in size, frame rate and sound. [F]

## 2. Join clips in shot order
Make `list.txt` in the same folder:
```
file 'shot-01.mp4'
file 'shot-02.mp4'
```
`ffmpeg -n -f concat -i list.txt -c copy joined.mp4`
All files must have the same streams (same codecs, size and audio). If ffprobe shows they differ, re-encode them to match first, and ask for a yes on that command too. The safe option is on by default; keep the files in one folder with plain names. [F]

## 3. Put a voiceover on a clip that has no sound you want
`ffmpeg -n -i joined.mp4 -i voice.mp3 -map 0:v -map 1:a -c:v copy -c:a aac with-voice.mp4`
`-map` picks which streams go to the output; `-c:v copy` leaves the picture as it is; the first input's picture and the second input's sound are used. [F] If the voice is longer or shorter than the picture, tell the user, and trim the voice or the video in an editor; this file gives no tested option for that.

## 4. Fade sound in or out
`-af "afade=t=out:st=27:d=2"` fades out starting at 27 seconds over 2 seconds. Options: `type` (in or out), `start_time`, `duration`. [F]
Example: `ffmpeg -n -i with-voice.mp4 -af "afade=t=out:st=27:d=2" -c:v copy faded.mp4`

## 5. Burn in captions
`ffmpeg -n -i faded.mp4 -vf "subtitles=captions.srt" -c:a copy captioned.mp4`
Needs the `subtitles` filter (check `ffmpeg -hide_banner -filters`). Caption times start at the start of this video. Burned in captions cannot be turned off, so keep a separate SRT. [F]

## 6. Even out loudness
`ffmpeg -n -i captioned.mp4 -af loudnorm -c:v copy leveled.mp4`
Defaults I=-24, LRA=7, TP=-2. Set a target only from the platform or client's own page. [F]

## 7. Export
`-movflags +faststart` moves the index to the start of an MP4 so it plays sooner online. [F]

## Not covered
Mixing two sound tracks together, matching frame rates, upscaling and effects: no tested pattern here. Do those in the user's editor.
