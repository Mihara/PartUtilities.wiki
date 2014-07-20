When looking at photos of real spacecraft -- or at least, the publicity renderings -- you can notice that they are decorated with a lot of various logos. The agency logo, the mission patch, logos of various companies involved...

In KSP you have flags, which are supposed to fill this role, many of them are even company logos, and there are nice mission patch generators. But there is only one flag per mission, normally, and while theoretically there can be one flag per part, you can't even select those individually for parts.

This module gets rid of this problem, by allowing you to have as many spots on the part decorated with different flags as you like -- each individually selectable by the user when in the editor. The flags are completely separate from the mission flag and selecting a new mission flag does not affect those flags in any way, nor does changing them affect the mission flag. Otherwise, the use is identical to using the stock FlagDecal, i.e. you need a separate model transform, it needs to have an alpha shader, it needs to have a transparent placeholder texture, etc. Configuration parameters are like this:

* **flagTransform** -- The name of the transform the flag will be applied to. Empty by default, and if not filled, the module will complain and die.
* **defaultFlag** -- Defaults to empty. This is an URL of a texture *(not necessarily a flag, but it's expected you put a flag in there)* that will be loaded as an initial default flag until the user selects a different one. Cancelling the flag selector makes the model switch back to the texture it was compiled with in Unity, so if you want to have a flag by default, but also want the user to be able to remove it entirely, this is the option you want. If that texture is not found for whatever reason, no initial flag will be loaded.
* **menuString** -- The string it will show in the part rightclick menu to give the user an option to select a flag. Defaults to "Select flag". Configurable so that you could have different strings for different copies of the module on the same part.
* **textureLayer** -- Texture layer to apply the flag to. Defaults to "_MainTex".

