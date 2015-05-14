JSIPartComponentToggle is a PartModule that can enable and disable parts of your model, together with colliders, on command from the user, or being triggered by another module *(hence, 'friends').* Those other modules can also modify certain part parameters and enable/disable other modules (sometimes). This is useful when making complex animated objects, as well as for parts which have optional elements the user is meant to be able to toggle, parts for which multiple different configurations are desired, or hollow parts which need to have their insides accessible in the editor.

### JSIPartComponentToggle

* **componentName** -- Name of the gameObject that this module will affect in the part. Defaults to empty. Both this and all of it's child gameObjects will be affected. This is actually not a string but a *list* of component names to affect -- i.e. `componentName = transform1, transform2, transform3` will also work just fine and the children of all three gameObjects will be affected at once.
* **componentIsEnabled** -- Boolean, defaults to true. If false, the component will start in disabled state.
* **persistAfterEditor** -- Boolean, defaults to true. If true, the state of the component changed while in editor will persist after launch.
* **costOfBeingEnabled** -- Float, defaults to zero. If non-zero, being enabled will increase part cost for the purposes of carer mode by that amount of funds. 
* **massOfBeingEnabled** -- Float, defaults to zero. If non-zero, being enabled will change the mass of the part by that amount. The basic unit of mass in KSP is the metric ton.
* **moduleID** -- The ID name of the JSIPartComponentToggle that other modules that trigger it will refer to it by. Defaults to empty, optional, may not contain spaces.
* **controlRendering** -- Boolean, defaults to true. If false, visibility of the model component will not change.
* **controlColliders** -- Boolean, defaults to true. If false, the status of model colliders will not change.
* **activeInEditor, activeInFlight, activeWhenUnfocused** -- Booleans that default to true and control whether the menu options will show in the part menu -- activeWhenUnfocused determines if it shows on vessels other than current while in the flight scene. If the module is meant to be triggered by another module, it is recommended to set them to false.
* **showToggleOption, showEnableDisableOption** -- Boolean, controls which of the two options will be shown in the menu. By default, both are true.
* **externalToEVAOnly** -- Boolean, defaults to false. If true, only a kerbal will be able to trigger it on vessels other than current.
* **unfocusedActivationRange** -- Float, defaults to 10, and is measured in meters from part zero.
* **enableMenuString, disableMenuString, toggleMenuString** -- Configurable strings for the activation menu. Default to "Enable component", "Disable component" and "Toggle component" respectively.

By itself, this is cool, but not all that interesting, but this module has friends detailed below, which blossom into their own messy infrastructure.

### Actuators

This package provides multiple modules that use the same basic mechanic to turn things on/off and change values, which mechanic I decided to call 'actuators'. I really wanted to use nice looking config blocks like ACTUATOR {} but Squad's buggy part config loader prevents me from doing so. I was hoping for a change in 0.24, which was rumored, but nothing of the sort materialized. Blame Squad. Anyway...

All of these are string parameters to modules that can control something, which, right now, are JSIAnimationTracker, JSIFlightStateTracker, and JSIPartComponentGroup. Not all are available for every module. If none are given, you will end up with a useless module sitting on a part doing nothing interesting. You can use them in any combination and all will work at once. You can toggle any number of things of the same type at once, if config loader doesn't cut off strings at some length. You really should be careful of various modules fighting over values.

* **componentToggles** is a '|'-separated list of JSIPartComponentToggle module ID's to toggle. In that list, prefixing the module ID with '!' means that the state of this component is to be inverted with respect to the state of the controlling module. For example, `wheels|!skids` means that when the triggering module goes into the 'true' state, JSIPartComponentToggle with moduleID 'wheels' will become 'true' while the one with moduleID 'skids' will become 'false'. Any module that triggers a JSIPartComponentToggle module *MUST* be positioned after the modules it controls in the part.cfg -- otherwise, their state might not be correct when the part finishes loading.
* **groupToggles** is exactly like the above, but will instead control the state of JSIPartComponentGroup modules. Notice that a group can toggle other groups as well as itself and beware accidentally defining infinite loops -- they will cause KSP to freeze. Just like with componentToggles, any module that triggers a JSIPartComponentToggle module *MUST* be positioned after the modules it controls in the part.cfg.
* **moduleToggles** is a '|'-separated list of PartModule names that actuators will attempt to enable and disable. The format is similar: `[!]<Module name>,<ModuleIndex>|[!]<Module name>,<ModuleIndex>...`, i.e. module names prefixed with a '!' are inverted. Module index is the number of the module to control in the part file -- i.e. if you want to control ModuleEngines, and the part has two of them, and you want to particularly enable and disable the second one you write `ModuleEngines,1` -- because module numbering starts with zero.
* **textureToggles** is a '|'-separated list of texture control blocks: `[!]<model transform>,<texture URL>,<texture URL>[,<textureLayer]`. The model transform is the transform the texture on which will be altered. The first texture URL is the texture that will be applied in the 'false' state, the second texture URL will be applied in the 'true' state. '!' will, as expected, invert states. The texture layer defaults to "_MainTex" and is optional.
* **shaderToggles** is a '|'-separated list of shader control blocks: `[!]<model transform>,<shader name>,<shader name>`. The model transform is the transform the shader on which will be altered. The first shader will be applied in the 'false' state, the second shader will be applied in the 'true' state. '!' will, as expected, invert states.
* **numericToggles** is a '|'-separated list of numeric parameter control blocks: `[!]<parameter name>,<value modifier>`. Valid parameters it can modify are: "maxTemp", "crashTolerance", "breakingForce", "breakingTorque". The value modifier will be added to the value of the parameter the part is born with when the state is 'enabled', and it can be negative. Beware, there is only one value of such a parameter per part, and attempting to modify them in in more than one place will have unpredictable results -- but usually not the ones you want.
* **managedResources** -- This is a list of resource control blocks. `[!]<resource name>,<resource amount>`. When the controlling module is in the true state, a full resource tank with this resource will be added to the part. It will be destroyed if the controller transitions into the false state. Inverting the block should also work. This only works while in the editor, and attempts to alter resource state outside the editor will be ignored. Attempting to manipulate tanks already declared with RESOURCE {} will not work and alas, I can't make it work consistently in all cases.
* **controlCrewCapacity** is either 'regular' or 'inverted'. If 'regular' the activating module being in a true state will switch JSICrewCapacityManager -- which is what actually alters the part's crew capacity, see below -- into a 'true' state. If it's 'inverted', it will be the other way round, obviously.
* **managedNodes** is a '|'-separated list of names of attachment nodes. ("top", "bottom", etc, as given in the part config file). When the actuator is in 'true' state, those attachment nodes will be hidden by moving them 10km away from the part, which handily makes them inaccessible with no apparent ill effects. When the state is back to false, their positions will be restored. '!' inversion marker works for this list as well.  This only works while in editor. Nodes to which something is attached already will not be hidden. 

Certain caveats:

* Enabling and disabling PartModules is a chancy business, it works for some modules and does not work for others, so I make no guarantees.
* Keep in mind that resources actually "don't cost anything". The cost of the part listed in part configuration _(as well, as added to by costOfBeingEnabled parameter)_ includes the cost of all resources it contains and decreases as you drain resources out of it. Adding resources to a part with managedResources will not increase the cost of the part by itself, you need to account for their costs manually in costOfBeingEnabled.

### JSIAnimationTracker

This module will track the state of a specific animation and simultaneously control any number of actuators based on the state of this animation. Obvious uses are disabling modules when something is not deployed, swapping between model components to replace an animated illusionary part that animates as it opens up with a non-animated one which has actual colliders, etc.

* **animationName** -- The name of the animation on the part that will be tracked. What kind of animation module animates it is of no consequence, it should work with all of them, provided they don't spin the animation around while you're not looking.
* **massOfBeingEnabled** -- Works the same as the parameter for JSIPartComponentGroup. Unfortunately this means that the extra mass will be added to the part that is being animated, and cannot be added to some other part.
* **partLocal** -- Boolean, defaults to true. JSIPartComponentToggles and JSIPartComponentGroups are communicated to by means of KSPEvent, which are messages sent between modules that are global for the entire ship. If this flag is set to true, commands to switch will be communicated only to modules in the same part, but otherwise the entire ship will be affected.
* **minTrigger, maxTrigger** -- The animation is tracked by sampling it's normalizedTime, which goes between 0 (start) and 1 (end). Because floating point number comparison is not terribly deterministic, if you're tracking the animation to be at it's end, you might want to use a 0.95-1.01 range, or something similar. If the normalizedTime falls between those two values, the animation tracker is in the 'true' state and it's actuators will go into the 'true' state as well, but otherwise, they will be forced to their 'false' state.

Actuators available for this module are: All except **managedResources** and **managedNodes**

### JSIPartComponentGroup

This module works like JSIAnimationTracker, but instead of watching an animation state, it offers a right click menu to the user.

* **groupID** -- A string, optional. May contain spaces. This is used when interfacing with JSIGroupSelector or being controlled by a groupToggle.
* **areComponentsEnabled** -- Boolean, defaults to false, and describes the initial state of the component group.
* **persistAfterEditor** -- Just like with JSIPartComponentToggle, if true, the state of the components changed in editor will persist after launch, and defaults to true.
* **costOfBeingEnabled** -- Float, defaults to zero. If non-zero, being enabled will increase part cost for the purposes of carer mode by that amount of funds. Notice that this exists independently of any PartComponentToggles the module drives -- it's better to have the driven modules keep this parameter at zero, and only change it in one place, but it makes no particular difference.
* **partLocal** -- The flag of part-local activation.
* **activeInEditor, activeInFlight, activeWhenUnfocused, unfocusedActivationRange, externalToEVAOnly, enableMenuString, disableMenuString, toggleMenuString, showToggleOption, showEnableDisableOption** -- Parameters controlling the user menu, same syntax as in JSIPartComponentToggle.

All actuators are available for this module.

### JSICrewCapacityManager

Changing crew capacity of a part in KSP after version 0.24 is very, very much a hack. Thanks to timely advice from ozraven, I have something that sort of works. This is a separate module that needs to be triggered by a module which has access to **controlCrewCapacity** actuator, it does nothing interesting by itself. It needs to be positioned before the module that will trigger it in the part.cfg to work properly.

* **capacityWhenFalse** -- The crew capacity of the part when this module is in the false state. Required parameter.
* **capacityWhenTrue** --  The crew capacity of the part when this module is in the true state. Required parameter.
* **initialState** -- Boolean, defaults to false.

This module alters actual crew capacity by way of changing the state of internal seats, making them think they're taken when in fact there aren't any kerbals in them. This prevents all attempts to board the module normally, but notice that you cannot create extra capacity without actually introducing seats -- i.e. both capacityWhenFalse and capacityWhenTrue need to be lower or equal to the number of actual seats. Seats are always filled by counting backwards from the end of the list of the seats, and emptied by counting forwards from the front of the list, in assumption that the more 'important' seats are listed first in internal.cfg. If a kerbal is sitting in the seat, the seat will remain untouched.

I currently have no idea what to do about filling those seats while in the editor, because the routines doing that only consult the initial part config before deciding whether they will attempt to prefill a seat or not, and that's not something that can be individually changed per part. The best workaround so far is removing kerbals from the part at the time it gets onto the launchpad, which seems to work. Interaction with various crew control mods is still untested. If they check if the seat is taken before plopping a kerbal in it, it should work perfectly fine.

Example usage to control an inflatable crew unit looks like this:

    MODULE
    {
        name = JSICrewCapacityManager
        capacityWhenFalse = 0
        capacityWhenTrue = 4
        initialState = false
    }
    MODULE
    {
        name = JSIAnimationTracker
        animationName = Inflate
        minTrigger = 0.95
        maxTrigger = 1.01
        controlCrewCapacity = regular
    }

You can also throw in a JSIPartComponentToggle to enable and disable the hatch collider on the model.

### JSIGroupSelector

So you want to do something complicated, like a part switching between multiple incompatible configurations. Each is expressible as a JSIPartComponentGroup, but they can't be expressed as on/off states of a single group. That module helps with that: It will send messages to JSIPartComponentGroup modules, telling them to switch on and off so that at any time, only one is in the 'true' state. Just like JSIPartComponentGroup, it needs to be positioned AFTER the groups it controls in part.cfg, otherwise their state on part spawn may not be correct. For best results, ensure all groups start with `areComponentsEnabled = false`.

* **activeInEditor, activeInFlight, activeWhenUnfocused, unfocusedActivationRange, externalToEVAOnly** -- Parameters controlling the user menu, same syntax as in JSIPartComponentToggle.
* **persistAfterEditor, partLocal** -- Same function as previously described.
* **nextMenuButton, previousMenuButton, stateGuiName** -- Strings, default to "Next","Previous" and "State" respectively. Next and previous is what will be written on the respective buttons the user will use to switch part between states. State is what's written before the name of the currently selected state. You can hide either the Next or the Previous button *(or both, but why?)* by giving them empty names.
* **groupStateList** -- A comma-separated list of groupIDs. Notice that if a group with such a group ID doesn't exist, this module doesn't know -- this lets you have a state named "None" that no group corresponds to. Also notice that multiple groups can listen to the same groupID, though I don't know why would you need that.
* **initialState** -- A string, the name of the state the part will be spawned with initially. If missing, the part can and will spawn with no state string at all.

### JSIFlightStateTracker

This is an actuator-controlling module that will track the vessels flight state (situation) and be 'true' in some situations while 'false' in all others, allowing you to make, for example, a crew container which cannot contain crew unless it's landed.

* **partLocal** -- Same as above, controls the propagation of controlling messages.
* **trueFlightStates** -- A comma-separated list of flight states in which the state tracker's state is 'true'. Valid flight states are: LANDED, SPLASHED, PRELAUNCH, FLYING, SUB_ORBITAL, ORBITING, ESCAPING, DOCKED.

Actuators available for this module are: All except **managedResources** and **managedNodes**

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