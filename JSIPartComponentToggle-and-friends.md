
JSIPartComponentToggle is a PartModule that can enable and disable parts of your model, together with colliders, on command from the user, or being triggered by another module *(hence, 'friends').* This is useful when making complex animated objects.

### JSIPartComponentToggle

* **componentName** -- Name of the gameObject that this module will affect in the part. Defaults to empty. Both this and all of it's child gameObjects will be affected. This is actually not a string but a *list* of component names to affect -- i.e. `componentName = transform1, transform2, transform3` will also work just fine and the children of all three gameObjects will be affected at once.
* **componentIsEnabled** -- Boolean, defaults to true. If false, the component will start in disabled state.
* **moduleID** -- The ID name of the JSIPartComponentToggle that other modules that trigger it will refer to it by. Defaults to empty, optional.
* **controlRendering** -- Boolean, defaults to true. If false, visibility of the model component will not change.
* **controlColliders** -- Boolean, defaults to true. If false, the status of model colliders will not change.
* **activeInEditor, activeInFlight** -- Booleans that default to true and control whether the menu options will show in the part menu. 