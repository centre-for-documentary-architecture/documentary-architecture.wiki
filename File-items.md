# General

Click on the "Add" Button to create a new file entity of this type. You should name it after the file that you want to upload. After creating the file entity, you can upload the actual file to it.

The name of the file entity and the name of its actual file are not technically connected, you can change one without changing the other. However, it is recommended to have them both carry the same name to keep consistency.
It is also possible to change the name after creating/uploading the file, but it’s best to (batch) rename files on your computer before uploading them.

**Naming convention:**
```
{YYYY}{-MM}{-DD}\-{title-or-name}\-{category-or-specification-or-number}.{ext}
```

Only the following characters are allowed within filenames: `0-9` `a-z` `-`.
Please avoid punctuation, spaces, umlauts, underscores and any other weird characters in filenames!

# Images

Images don’t need to be provided in a specific format or size, but a standard could be:

**Jpg** for photography and other motifs with a lot of color or noise.
- Around 3000 px on the short side
- Rgb, 72 dpi, can be compressed with 80%
- File size between 1MB and 6MB
Export from Photoshop via File → Export → Save for web 

**Png** for graphics and other motifs with a limited range of colors.
**Svg** just like PNGs, when originating from a vector drawing.
Export from Illustrator via File → Export for Screens

**Gif** for animated video sequences. If a Gif represents a video file, then it should be uploaded directly to the video entity.

**Panorama** images will be cropped to 4096 x 2048 pixels

# Videos

**File naming convention:**
`{filename}-{height-in-pixels}.mp4`
e.g.: `my-video-720.mp4`

Include the `.mp4` in the name of this archive entity.

To make a video accessible for many devices, it should be availible in 4 quality version:
- MP4 1080p: 1920 x 1080
- MP4 720p: 1280 x 720 (most important)
- MP4 480p: 854 x 480
- MP4 360p: 640 x 360

CDA owns a dedicated DigitalOcean Space for file hosting. Upload videos in the following pattern:
`cda/archive/videos/{filename}/{filename}-{size}.mp4`

**Thumbnails**
Thumbnails should have the same aspect ratio as the original video (e.g. 16:9), but can have best quality.
`{video-name}-thumb.jpg`

# 3D Objects

3D files should be uploaded as **Fbx**. Please also upload the texture image and a thumbnail of the object.

# Audio

Audio files should be provided as **Mp3** preferable with
• 44.1 sample rate
• 160 or 192 kbps bitrate with joint stereo