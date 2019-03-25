## Troubleshoot - How do I fix a missing _D3DRM.DLL_?

#### Symptom: A legacy Windows program crashed while leaving the cryptic error message.

_D3DRM.DLL not loaded_

![D3DRM.DLL not loaded error in Windows](https://defacto2.net/images/help/d3drm.dll.png)

#### Solution

_D3DRM.DLL_ is a [Windows Direct-X library file](http://en.wikipedia.org/wiki/DirectX) that was included in older versions of the API. Modern editions of Direct-X used in Windows XP, Vista and 7 removed these legacy Direct-X libraries. Fortunately we have a copy of the [D3DRM.DLL for download](https://defacto2.net/f/a643bb). To use simply copy the DLL file into the same directory as the application requesting it.

- [D3DRM.DLL](https://defacto2.net/d/a643bb)
