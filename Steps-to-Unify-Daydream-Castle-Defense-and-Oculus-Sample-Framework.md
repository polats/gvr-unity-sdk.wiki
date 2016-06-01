Create New "Castle Defense" Unity Project:

* Import castledefense.unitypackage
* Follow steps mentioned in Readme.md

Create New "Unified VR" Unity Project:

* Use Oculus Sample Framework Unity Project as base
* Copy all files in Castle Defense assets directory to "Unified VR" Unity project
* Copy "Crosshair" scene as "UnifiedScene"
* Open Castle Defense "Scene" scene
* Copy all scene gameobjects in hierarchy onto a "Daydream" parent
* Copy Daydream object to "UnifiedScene"
* Move all oculus gameobjects in hierarchy onto an "Oculus" parent

Ongoing:
* Merge gameobjects and script code from both Daydream and Oculus parent objects to allow player to use a unified camera and input object