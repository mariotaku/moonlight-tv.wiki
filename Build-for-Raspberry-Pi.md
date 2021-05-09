## Checkout Sources

## Build libsdl2

You may get following error while building libsdl2 from source:

```
.../libsdl2-2.0.14+dfsg2/src/video/kmsdrm/SDL_kmsdrmvideo.c: In function ‘KMSDRM_CreateWindow’:
.../libsdl2-2.0.14+dfsg2/src/video/kmsdrm/SDL_kmsdrmvideo.c:1765:71: error: ‘EGL_PLATFORM_GBM_MESA’ undeclared (first use in this function); did you mean ‘VK_PLATFORM_H_’?
              if ((ret = SDL_EGL_LoadLibrary(_this, NULL, egl_display, EGL_PLATFORM_GBM_MESA))) {
                                                                       ^~~~~~~~~~~~~~~~~~~~~
                                                                       VK_PLATFORM_H_
```

This is because `EGL_PLATFORM_GBM_MESA` is not defined. According to [this commit from SDL](https://github.com/libsdl-org/SDL/commit/5262b52ddd83b88544ebff747cf33e9a295cfc0a), you can add following lines to `src/video/kmsdrm/SDL_kmsdrmvideo.c`, after first batch of `#define`s.

```c
#ifndef EGL_PLATFORM_GBM_MESA
#define EGL_PLATFORM_GBM_MESA 0x31D7
#endif
```