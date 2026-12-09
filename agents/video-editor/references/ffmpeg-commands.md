# FFmpeg commands

Every command below comes from the official FFmpeg documentation, read on 2026-12-09. Cite the page next to a command when you give it. Use only these patterns; for anything else, say you have no source and point to the FFmpeg docs at https://ffmpeg.org/ffmpeg.html.

## Ground rules for every command
- Only the user's own files on their own computer, named by them. Never a file from a link, a download or someone else's footage.
- Start every command with `ffmpeg -n`. `-n` means "do not overwrite output files, and exit immediately if a specified output file already exists". Never use `-y`, which overwrites without asking. [1]
- The output always gets a new name, such as `talk-clip-01.mp4`. Never the same name as the input, never a delete, move or rename of the original.
- Show the exact command, say in one line what it makes, then wait for a yes. A yes covers that one command. A list of commands is shown in full and approved as a list.
- Use straight quotes in commands and put file names with spaces in quotes.

## 1. Check FFmpeg first
- `ffmpeg -version` shows whether FFmpeg is installed and which version. [1]
- `ffmpeg -hide_banner -filters` lists the filters this build has. Burning captions needs the `subtitles` filter, which needs FFmpeg built with libass (`--enable-libass`). [1] [3]
- Not installed: FFmpeg itself "only provides source code" and links to builds for each system on its download page. [7] Point there; do not install anything yourself.
- `ffprobe -hide_banner -show_format -show_streams input.mp4` shows length, size, codecs and streams. Read it before cutting. [6]

## 2. Trim a clip
Fast, no re-encode, may start a little early:
`ffmpeg -n -ss 00:12:04 -to 00:12:58 -i talk.mp4 -c copy talk-clip-01.mp4`
Exact cut, re-encoded:
`ffmpeg -n -ss 00:12:04 -to 00:12:58 -i talk.mp4 -c:v libx264 -c:a aac talk-clip-01.mp4`
- `-ss` before `-i` seeks the input. With `-c copy` the cut snaps to the nearest seek point before the time, so the clip may start early. Re-encoding gives an exact start. [1]
- `-to` is an end position and `-t` is a length. Use one, not both; `-t` wins. [1]
- Times can be `HH:MM:SS.mmm`, `MM:SS` or seconds such as `724.5`. [2]
- `-c copy` copies streams without re-encoding. [1] The native aac encoder uses 128 kbps when no bitrate is set. [4] The FFmpeg docs list `crf` and `preset` options for libx264 but give no default, so do not suggest numbers for them.

## 3. Crop to 9:16 (vertical)
Centre crop from a 16:9 video, scaled to 1080 wide:
`ffmpeg -n -i talk-clip-01.mp4 -vf "crop=ih*9/16:ih,scale=1080:-2" -c:a copy talk-clip-01-vertical.mp4`
- `crop=w:h:x:y`. When x is left out it centres: `(in_w-out_w)/2`. To keep a speaker on the left, set x, such as `crop=ih*9/16:ih:0:0`. [3]
- `scale=1080:-2` keeps the shape and makes the height divisible by 2. [3]
- The crop cuts the sides. Check the frame: a speaker or on-screen text near the edge will be lost.

## 4. Burn in captions
`ffmpeg -n -i talk-clip-01-vertical.mp4 -vf "subtitles=talk-clip-01.srt" -c:a copy talk-clip-01-captions.mp4`
- Needs the `subtitles` filter (libass). [3]
- Style is set with ASS style keys, as in the docs example: `subtitles=sub.srt:force_style='Fontname=DejaVu Serif,PrimaryColour=&HCCFF0000'`. [3]
- The caption times must start from the clip's start, not from the full video. Shift them before burning.
- Burned in captions cannot be turned off by viewers. Keep a separate SRT for platforms that take caption files.

## 5. Join clips
Make `list.txt` in the same folder:
```
file 'intro.mp4'
file 'talk-clip-01.mp4'
file 'outro.mp4'
```
`ffmpeg -n -f concat -i list.txt -c copy joined.mp4`
- All files must have the same streams (same codecs, size and audio). If not, re-encode them first. [5]
- The `safe` option is on by default and rejects unsafe file paths. Keep the files in one folder with plain names rather than turning it off. [5]

## 6. Sound
- Measure loudness: `ffmpeg -i talk.mp4 -af volumedetect -f null -` logs mean and max volume and writes no file. [3]
- Even out loudness (EBU R128): `ffmpeg -n -i talk.mp4 -af loudnorm -c:v copy talk-level.mp4`. Defaults: I=-24, LRA=7, TP=-2. Set `I` to a target the client or platform states on its own page. [3]
- Simple gain: `-af "volume=6dB"` raises by 6 dB, `-af "volume=0.5"` halves. [3]
- Find dead air: `ffmpeg -i talk.mp4 -af silencedetect=n=-50dB:d=2 -f null -` logs each silence start and end in seconds, writes no file. Defaults are -60dB and 2 seconds. [3]
- Remove the sound: `-an`. Keep only the sound: `-vn`. [1]

## 7. Export
- `-movflags +faststart` moves the index to the start of an MP4 so it plays sooner online. [5]
- Platform sizes, lengths and limits come only from "Platform and caption facts".

## Sources, read 2026-12-09
1. https://ffmpeg.org/ffmpeg.html
2. https://ffmpeg.org/ffmpeg-utils.html (time duration syntax)
3. https://ffmpeg.org/ffmpeg-filters.html (crop, scale, subtitles, loudnorm, volume, volumedetect, silencedetect)
4. https://ffmpeg.org/ffmpeg-codecs.html (aac, libx264)
5. https://ffmpeg.org/ffmpeg-formats.html (concat demuxer, mov and mp4 muxer)
6. https://ffmpeg.org/ffprobe.html
7. https://ffmpeg.org/download.html
