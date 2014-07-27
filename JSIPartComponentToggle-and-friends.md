JSIPartComponentToggle is a PartModule that can enable and disable parts of your model, together with colliders, on command from the user, or being triggered by another module *(hence, 'friends').* Those other modules can also modify certain part parameters and enable/disable other modules (sometimes). This is useful when making complex animated objects, as well as for parts which have optional elements the user is meant to be able to toggle, parts for which multiple different configurations are desired, or hollow parts which need to have their insides accessible in the editor.

### JSIPartComponentToggle

* **componentName** -- Name of the gameObject that this module will affect in the part. Defaults to empty. Both this and all of it's child gameObjects will be affected. This is actually not a string but a *list* of component names to affect -- i.e. `componentName = transform1, transform2, transform3` will also work just fine and the children of all three gameObjects will be affected at once.
* **componentIsEnabled** -- Boolean, defaults to true. If false, the component will start in disabled state.
* **persistAfterEditor** -- Boolean, defaults to true. If true, the state of the component changed while in editor will persist after launch.
* **costOfBeingEnabled** -- Float, defaults to zero. If non-zero, being enabled will increase part cost for the purposes of carer mode by that amount of funds. 
* **moduleID** -- The ID name of the JSIPartComponentToggle that other modules that trigger it will refer to it by. Defaults to empty, optional.
* **controlRendering** -- Boolean, defaults to true. If false, visibility of the model component will not change.
* **controlColliders** -- Boolean, defaults to true. If false, the status of model colliders will not change.
* **activeInEditor, activeInFlight, activeWhenUnfocused** -- Booleans that default to true and control whether the menu options will show in the part menu -- activeWhenUnfocused determines if it shows on vessels other than current while in the flight scene. If the module is meant to be triggered by another module, it is recommended to set them to false.
* **showToggleOption, showEnableDisableOption** -- Boolean, controls which of the two options will be shown in the menu. By default, both are true.
* **externalToEVAOnly** -- Boolean, defaults to false. If true, only a kerbal will be able to trigger it on vessels other than current.
* **unfocusedActivationRange** -- Float, defaults to 10, and is measured in meters from part zero.
* **enableMenuString, disableMenuString, toggleMenuString** -- Configurable strings for the activation menu. Default to "Enable component", "Disable component" and "Toggle component" respectively.

By itself, this is cool, but not all that interesting, but this module has friends detailed below.

There is one caveat: Any module that triggers a JSIPartComponentToggle module *MUST* be positioned after the modules it controls in the part.cfg -- otherwise, their state might not be correct when the part finishes loading.

### JSIAnimationTracker

This module will track the state of a specific animation and toggle an unlimited number of JSIPartComponentToggle modules between states simultaneously. It can also (attempt to) enable and disable other PartModules in the part, as well as manipulate textures and shaders.

* **animationName** -- The name of the animation on the part that will be tracked. What kind of animation module animates it is of no consequence, it should work with all of them, provided they don't spin the animation around while you're not looking.
* **partLocal** -- Boolean, defaults to true. JSIPartComponentToggles are communicated to by means of KSPEvent, which are global for the entire ship. If this flag is set to true, commands to switch will be communicated only to modules in the same part, but otherwise the entire ship will be affected.
* **minTrigger, maxTrigger** -- The animation is tracked by sampling it's normalizedTime. If it falls between those two values, the animation tracker is in the 'on' state and part component togglers will go into the 'on' state as well, but otherwise, they will be forced to their 'off' state.

Feeding it a list of components to toggle is a bit cumbersome. I really wanted to use nice looking config blocks like ACTUATOR {} but Squad's buggy part config loader prevents me from doing so. I was hoping for a change in 0.24, which was rumored, but nothing of the sort materialized. Blame Squad. Anyway...

Every one of these *Toggles parameters is optional. If none are present, you will end up with a useless module sitting on a part doing nothing interesting. You can use them in any combination and all will work at once. You can toggle any number of things of the same type at once, if config loader doesn't cut off strings at some length.

* **componentToggles** is a '|'-separated list of component module ID's to toggle. In that list, prefixing the module ID with '!' means that the state of this component is to be inverted with respect to the state of the animation tracker. For example `wheels|!skids` means that part component toggler with moduleID 'wheels' will be flipped to enabled state, while the one with moduleID 'skids' will be flipped to disabled state when animation tracker detects that the animation time is between minTrigger and maxTrigger.
* **groupToggles** is exactly like component toggles, but will instead control the state of JSIPartComponentGroup modules -- more on these below.
* **moduleToggles** is a '|'-separated list of PartModule names that animation tracker will attempt to enable and disable. The format is similar: `[!]<Module name>,<ModuleIndex>|[!]<Module name>,<ModuleIndex>...`, i.e. module names prefixed with a '!' are inverted. Module index is the number of the module to control in the part file -- i.e. if you want to control ModuleEngines, and the part has two of them, and you want to particularly enable and disable the second one you write `ModuleEngines,1` -- because module numbering starts with zero.
* **textureToggles** is a '|'-separated list of texture control blocks: `[!]<model transform>,<texture URL>,<texture URL>[,<textureLayer]`. The model transform is the transform the texture on which will be altered. The first texture URL is the texture that will be applied in the 'false' state, the second texture URL will be applied in the 'true' state. '!' will, as expected, invert states. The texture layer defaults to "_MainTex" and is optional.
* **shaderToggles** is a '|'-separated list of shader control blocks: `[!]<model transform>,<shader name>,<shader name>`. The model transform is the transform the shader on which will be altered. The first shader will be applied in the 'false' state, the second shader will be applied in the 'true' state. '!' will, as expected, invert states.
* **numericToggles** is a '|'-separated list of numeric parameter control blocks: `[!]<parameter name>,<value modifier>`. Valid parameters it can modify are: "mass", "maxTemp", "crashTolerance", "maximum_drag", "minimum_drag", "breakingForce", "breakingTorque". The value modifier will be added to the value of the parameter the part is born with when the state is 'enabled', and it can be negative. Beware, there is only one value of such a parameter per part, and attempting to modify them in in more than one place will have unpredictable results -- but usually not the ones you want. No guarantees are made regarding the lives of kerbals who are in a pod when it's crew capacity abruptly changes.

Enabling and disabling PartModules is a chancy business, it works for some modules and does not work for others, so I make no guarantees.

### JSIPartComponentGroup

This module works like a hybrid between JSIAnimationTracker and JSIPartComponentToggle in that it can toggle multiple JSIPartComponentToggle modules and try to enable-disable PartModules, but on a single user input rather than by watching an animation state.

* **groupID** -- A string, optional. This is used when interfacing with JSIGroupSelector or being controlled by a groupToggle.
* **areComponentsEnabled** -- Boolean, defaults to false, and describes the initial state of the component group.
* **persistAfterEditor** -- Just like with JSIPartComponentToggle, if true, the state of the components changed in editor will persist after launch, and defaults to true.
* **costOfBeingEnabled** -- Float, defaults to zero. If non-zero, being enabled will increase part cost for the purposes of carer mode by that amount of funds. Notice that this exists independently of any PartComponentToggles the module drives -- it's better to have the driven modules keep this parameter at zero and only change it in one place.
* **componentToggles, groupToggles, moduleToggles, textureToggles, shaderToggles, numericToggles, partLocal** -- Actuators that are part of the group, and the flag of part-local activation. Same syntax as in JSIAnimationTracker. Notice that a group can toggle groups -- beware the infinite loops!
* **activeInEditor, activeInFlight, activeWhenUnfocused, unfocusedActivationRange, externalToEVAOnly, enableMenuString, disableMenuString, toggleMenuString, showToggleOption, showEnableDisableOption** -- Parameters controlling the user menu, same syntax as in JSIPartComponentToggle.
* **managedResources** -- This is an extra actuator only available to this module. It is a list of blocks like other actuators - `[!]<resource name>,<resource amount>`. When the group is in the true state, a full resource tank with this resource will be added to the part. It will be destroyed if the group transitions into the false state. Inverting the block should also work. This only works while in the editor, and attempts to alter resource state outside the editor will be ignored. Attempting to manipulate tanks already declared with RESOURCE {} will not work and alas, I can't make it work consistently in all cases.

Keep in mind that resources actually "don't cost anything". The cost of the part listed in part configuration _(as well, as added to by costOfBeingEnabled parameter)_ includes the cost of all resources it contains and decreases as you drain resources out of it. Adding resources to a part with managedResources will not increase the cost of the part by itself, you need to account for their costs manually in costOfBeingEnabled.

### JSIGroupSelector

So you want to do something complicated, like a part switching between multiple incompatible configurations. Each is expressible as a JSIPartComponentGroup, but they can't be expressed as on/off states of a single group. That module helps with that: It will send messages to JSIPartComponentGroup modules, telling them all to switch off and then switching on only one. Just like JSIPartComponentGroup, it needs to be positioned AFTER the groups it controls in part.cfg, otherwise their state on part spawn may not be correct.

* **activeInEditor, activeInFlight, activeWhenUnfocused, unfocusedActivationRange, externalToEVAOnly** -- Parameters controlling the user menu, same syntax as in JSIPartComponentToggle.
* **persistAfterEditor, partLocal** -- Same function as previously described.
* **nextMenuButton,previousMenuButton,stateGuiName** -- Strings, default to "Next","Previous" and "State" respectively. Next and previous is what will be written on the respective buttons the user will use to switch part between states. State is what's written before the name of the currently selected state. You can hide either the Next or the Previous button by giving them empty names.
* **groupStateList** -- A comma-separated list of groupIDs. Notice that if a group with such a group ID doesn't exist, this module doesn't know -- this lets you have a state named "None" that no group corresponds to. Also notice that multiple groups can listen to the same groupID, though I don't know why would you need that.
* **initialState** -- A string, the name of the state the part will be spawned with initially. If missing, the part can and will spawn with no state string at all.

### JSIPartUtilitiesRPMButtons

This is an InternalModule, to be more precise, an Action Handler for RPM. It allows you to toggle a PartComponentToggle module on the same part as the pod with the press of an RPM button. Example usage:

    MODULE
    {
        name = JSIActionGroupSwitch
        actionName = plugin
        ...other parameters for the button.
        PLUGINACTION
        {
            name = JSIPartUtilitiesRPMButtons
            actionMethod = ButtonTogglePartComponent
            partComponentID = thatComponentModuleID
        }
    }

There's only one required extra parameter to configure -- the module ID of the JSIPartComponentToggle that will be controlled. This module must be on the exterior of the pod itself.