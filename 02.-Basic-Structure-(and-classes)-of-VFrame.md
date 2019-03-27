![VFrame's class diagram with VBase at the root.](Structure/ClassDiagram.PNG)

# VGroup

`stateText = new VGroup(3);`
`stateText->Add(header);`
`stateText->Add(title);`
`stateText->Add(version);`
`Add(stateText);`

All game objects are processed and rendered in the scene by being added to the VState, this is possible with VGroup which VState inherits from. VGroup is a special kind of array that will add objects to the scene, as well as other VGroup objects, making the process of handling game objects recursively. Once a state (or the game itself) is ready to be cleaned up and destroyed, all objects within the scene is cleaned up and destroyed as well, therefore any objects added to the VState (or added to a VGroup that's added to a VState) does not need to be destroyed, although the Destroy function (and the state's Cleanup function) can be overridden in case any game or other objects need to be destroyed in a specific way.

# VBase

`class VGroup : public VBase`

Every game object inherits from VBase, including VGroup, the class that defines whether the object will update, render and/or processed by Vigilante Game Framework's collision system. VGroup will not add any objects that does not inherit from VBase within the object's hierarchy.

# VObject

`void WallJump(VObject* tile, VObject* object)`
`{`
	`object->Velocity *= 0.9f;`
	`object->Touching |= SidesTouching::TOUCHBOTTOM;`
	`wallJump = true;`
`}`

While VBase holds the most basic required data for each object, VObject is used for any objects that require its own position and size for collision purposes. Any sort of basic physics behaviour (movement, rotation and collision) is handled by VObject. Note that game objects that inherit from VObject such as VSprite can be scaled, however their collision boundaries will not be affected unless the VObject Position and Size properties are modified.
