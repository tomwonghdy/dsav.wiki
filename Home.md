Welcome to the dsav wiki!

Dong's Audio and Video Framework (abbreviated as DSAV) is a simple media playback framework. Its structure is similar to DirectShow but less complex, eliminating many synchronization and media-type components, making it an extremely streamlined playback framework.

DSAV primarily uses the FFmpeg library interface for audio and video codecs (though it is not limited to FFmpeg), with programming languages being C++/C. It no longer relies on COM technology, making application development or feature extensions relatively easier and more conducive to cross-platform porting. In addition to using the FFmpeg audio and video codec library, DSAV calls APIs provided by the RVB machine vision and imaging library for image display.

The DSAV framework consists of four dynamic library projects: mox, ffmo, amo, and vmo. These projects provide various functional audio and video classes for building different streaming media playback applications or tools. These class objects are collectively referred to as media objects.

Mox: Basic data types, classes, and structure definitions.

Ffmo: Audio and video codec classes, implemented using APIs provided by the FFmpeg(www.ffmpeg.org) library.

Amo: Classes related to audio capture, playback, synthesis, and other functions.

Vmo: Classes related to image display, camera image capture, image resizing, pixel transformation, and other functions. The image display class CvideoRender utilizes APIs provided by the RVB(www.rvb.net.cn) library for rendering/display.

These library projects have certain dependencies, as follows:

<img width="127" height="92" alt="image" src="https://github.com/user-attachments/assets/2dbe08d7-7ff9-4a4b-9b75-c81c67a5fa80" />

The simplest DSAV media framework can be accomplished with just one media object. If multiple media objects are required to achieve a specific audio or video function, they first need to be linked together via a pair of pads. Then, the application can call the Play, Pause, or Stop interfaces of the media objects to start, pause, or stop playback accordingly.
