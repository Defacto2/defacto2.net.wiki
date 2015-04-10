## Troubleshoot - How do I fix a missing *D3DRM.DLL*?
###### Symptom: A legacy Windows program crashed while leaving the cryptic error message.
*D3DRM.DLL not loaded*
![D3DRM.DLL not loaded error in Windows](https://www.defacto2.net/images/help/d3drm.dll.png)

###### Solution
*D3DRM.DLL* is a [Windows Direct-X library file](http://en.wikipedia.org/wiki/DirectX) that was included in older versions of the API. Modern editions of Direct-X used in Windows XP, Vista and 7 removed these legacy Direct-X libraries. Fortunately we have a copy of the [D3DRM.DLL for download](https://www.defacto2.net/file/detail/a643bb). To use simply copy the DLL file into the same directory as the application requesting it.

* [D3DRM.DLL](https://www.defacto2.net/file/download/a643bb)