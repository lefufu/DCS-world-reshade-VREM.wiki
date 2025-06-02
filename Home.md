Welcome to the DCS-world-reshade-VREM wiki!

# Introduction
DCS-world-reshade-VREM (VR Enhancer Mod) is a reshade addon for the game DCS world. 
It is very tied with DX11 and DCS World, but it can demonstrate how to  
* replace shaders, either once (static) when loading or at every call (dynamic)
* skip drawing of shaders
* inject mod parameters into shader using a dedicated constant buffer
* update a variable into a constant buffer (read value and then replace it)
* copy a texture from one shader and use it in another one 
* apply reshade technique to a render target

# Main principle: serialization
Even if DCS World is multi threaded, there is still an order in which things are done in DX11. Each eye render target are computed one after the other and globally all shaders are called in same order. Eg:  Cockpit is drawn before PS doing effect for current view, illumination is also computed far before this PS. Of course, all 3D rendering is done for each eye view, that is 2 or 4 time (if Quad view).
So most of the mod principle will not work if for example all eyes are computed in parallel by different streams.

global view of flow: [flow page](https://github.com/lefufu/DCS-world-reshade-VREM/wiki/flow)