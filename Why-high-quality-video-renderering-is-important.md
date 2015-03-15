# High quality video renderer
Video renderer is one of the most important parts of the video player. Its job is getting raw frames from the video decoder, converting them into display format and displaying them at correct time. Making "good enough" video renderer is quite trivial, however it doesn't mean that it should be end goal.

## Processing chain
From decoder we get raw frames - they're in YCbCr format, usually with chroma subsampled (4:2:0). Each frame is represented as 3 planes (b/w images): luma (Y channel, at video resolution) and chroma (Cb and Cr channels, at half video resolution - 1 sample per 2x2 block). To display a frame we need to:

1. Upsample (upscale) chroma to match video resolution
2. Perform YCbCr -> RGB conversion
3. Scale image to display resolution
4. Dither result to display bit depth (8 bit)

All processing should be done using high precision, using low internal precision (8 bit) leads to banding.

Now I will explain each step and show why it's important to do it the right way. I will use following references:
- [madVR](http://forum.doom9.org/showthread.php?t=146228) (because it does everything right)
- [viaVR](https://github.com/vivan000/viaVR) (my implementation)
- [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
- [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
- [HD Video Player](https://play.google.com/store/apps/details?id=com.elift.hdplayer)
- [Video Player](https://play.google.com/store/apps/details?id=com.zgz.supervideo)
- [BSPlayer](https://play.google.com/store/apps/details?id=com.bsplayer.bspandroid.free)

I will include example videos, so you can check everything by yourself. Those examples are specifically made to make differences clear (high scaling factors/magnification), on real videos it might be much less noticeable. **Open images in separate tabs (with 100% scale factor) and switch between them.**

### Chroma upsampling
In modern video formats chroma located in the middle left position of the 2x2 luma block. Some implementations assume wrong chroma position, which leads to half-pixel shift. [Example] (https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/upsampling.mp4) (I'm using bilinear upsampling in this example, it's possible to use better scaling algorithm - see part about scaling below), 4x magnification:
- [madVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/madvr.png)
- [viaVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/viavr.png)
- [MX Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/mx.png) (notice vertical shift)
- [VLC](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/vlc.png) (same)
- [HD Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/HD%20Video%20Player.png) (same)
- [Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/Video%20Player.png) (nearest neighbor + forced BT.709)
- [BSPlayer](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling/bsplayer.png) (same as others)

### Color conversion
To perform YCbCr -> RGB conversion you need to use colormatrix. There're several standards that define different colormatrices, the most common are BT.601 and BT.709. BT.601 should be used on sources with Standard Definition (DVD), while BT.709 on sources with High Definition (BD). Some implementations assume that BT.601 should always be used, which leads to wrong colors. [Example](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/color.mp4) (720p, so BT.709 should be used):
- [madVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/madvr.png)
- [madVR with forced BT.601](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/madvr601.png)
- [viaVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/viavr.png)
- [MX Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/mx.png) (hardcoded BT.601)
- [VLC](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/vlc.png) (same)
- [HD Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/HD%20Video%20Player.png) (same, so much "HD")
- [Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/Video%20Player.png) (hardcoded BT.709. Now rename it to "HD" player and it'll pass)
- [BSPlayer](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/colormatrix/bsplayer.png) (same as others)

### Upscaling
There's a number of upscaling algorithms. They matter on large scaling factors, on small even bilinear could look fine. [Example](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/upscaling.png) (4x upscaling):
- [nearest neighbor](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/nearest.png) (should never be used)
- [bilinear](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/bilinear.png) (default scaling in most software, e.g. MX Player)
- [bicubic 75](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/bicubic75.png) (the best most video software could do)
- [lanczos 4](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/lanczos4.png) (the best most image software could do)
- [lanczos 4 AR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/lanczos4ar.png) (see [this thread](http://forum.doom9.org/showthread.php?t=145358))
- [jinc 4 AR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/jinc4ar.png)
- [nnedi 64](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upscaling/nnedi64.png) (god tier, so-called "professionals" never ever heard about it. Really slow, you need powerful PC GPU to run it in realtime).

When upsampling chroma difference is not that big, but still might be noticeable on some sources. [Example](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/upsampling2.y4m) (2x upscaled using jinc 4 AR):
- [nearest neighbor](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/nearest.png) (some software actually uses this, it's horrifying)
- [bilinear](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/bilinear.png) (default scaling in most software, e.g. MX Player)
- [catmull-rom](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/catmull_rom.png)
- [lanczos 4 AR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/lanczos4ar.png)
- [jinc 4 AR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/jinc4ar.png)
- [nnedi 64](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/upsampling2/nnedi64.png)

### Dithering
Dithering is needed for lowering bit depth to match display precision, since during all conversion is done using high precision. There're different ways to dither. [Example](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/dithering.png) (from 8 to 4 bits):
- [none](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/none.png)
- [random](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/random.png) (the best most software could do)
- [modified random](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/randomc.png) ("opposite color")
- [ordered](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/ordered.png)
- [modified ordered](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/orderedc.png) ("opposite color")
- [error diffusion 1](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/error_diffusion1c.png)
- [error diffusion 2](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/dithering/error_diffusion2c.png)

## Other important things
### Presentation
To display video (24~30 fps) on a display (60 hz) each frame have to be repeated number of times (e.g. 3:2 for 24 fps and 2:2 for 30 fps).

Stutter happens when frames are occasionally displayed for longer/shorter periods. On some devices presentation is really messed up, e.g. on my Sony Z3 Compact I have quite terrible stuttering. Example (screen capture of 30 fps video displayed on 60 hz screen, slowed down by 3x):

![](http://i.imgur.com/4aGgUR3.gif)
![](http://i.imgur.com/e7bK7pb.gif)

Jitter happens when display refresh rate is not a perfect multiple of video framerate. It's possible to reduce it by blending frames that cause it. However this introduces blurring.

![](http://i.imgur.com/haS92pq.png)

Files for testing (23.976, 24, 25, 29.97, 30, 59.94, 60 fps): [720p](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/presentation/720p.7z), [720p 10-bit](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/presentation/720p_10.7z), [1080p](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/presentation/1080p.7z), [1080p 10-bit](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/presentation/1080p_10.7z), [DIY](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/presentation/diy.7z) (.avs scripts I used to create those files + .bat for encoding using x264).

### Input bit depth
Truncating is wrong. [Example, 10-bit input](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/input.mp4):
- [madVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/madvr.png) (native support)
- [viaVR](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/viavr.png) (native support)
- [MX Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/mx.png) (input is truncated to 8 bit)
- [VLC](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/vlc.png) (same)
- [HD Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/HD%20Video%20Player.png) (same)
- [Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/Video%20Player.png) (same)
- [BSPlayer](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/bsplayer.png) (dithered to 5/6/5-bit RGB. Just why)

### Internal bit depth
It should be high, otherwise you'll get banding. [Example](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/precision.mp4) (8-bit 360p input, 720p output):
- [madVR] (https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/madvr.png) (16-bit)
- [viaVR] (https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/viavr.png) (10-bit, but up to 32-bit float)
- [MX Player] (https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/mx.png) (8-bit)
- [VLC](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/vlc.png) (same)
- [Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/Video%20Player.png) (same)
- [HD Video Player](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/precision/HD%20Video%20Player.png) (same)
- [BSPlayer](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/input/bsplayer.png) (same)

### Buffering
The most simple renderer works like this:

1. display frame (switch buffers)
2. render next frame to back buffer

It works well as long as you can supply next frame while previous frame is shown. But even on fastest systems it's not always true, let alone on mobile devices. Frames have different complexity, system sometimes need resources, wild garbage collector could appear, etc.

How to ensure that you always have frames to show? Buffer them, buffer a lot. Since it's a complex process, buffering frames at different stages is a good idea.

### Debanding
It's really hard to preserve gradients when encoding with 8-bit profiles. Debanding filter is designed to fix badly preserved gradients (banding). Examples (debanded using viaVR):
- sherlock:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock1.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock1.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock1_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock2.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock2.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock2_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock3.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock3.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock3_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock4.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock4.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/sherlock4_debanded.png)
- akame:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/akame.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/akame.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/akame_debanded.png)
- grisaia:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/grisaia.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/grisaia.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/grisaia_debanded.png)
- terraformars:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/terraformars.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/terraformars.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/terraformars_debanded.png)
- wixoss:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/wixoss.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/wixoss.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/wixoss_debanded.png)
- conan:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan1.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan1.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan1_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan2.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan2.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan2_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan3.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan3.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/conan3_debanded.png)
- madoka:
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka1.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka1.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka1_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka2.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka2.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka2_debanded.png)
    - [source](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka3.png) ([y4m](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka3.y4m)) - [debanded](https://dl.dropboxusercontent.com/u/16254258/android/viavr/rendering/debanding/madoka3_debanded.png)