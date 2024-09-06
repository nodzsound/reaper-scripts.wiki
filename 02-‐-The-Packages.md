# a) Copy Item Properties
This script collection was suggested by a member of [Airwiggles](https://airwiggles.com). You can use these scripts to copy item properties from one item to another. The following properties are supported: 
* Item Length
* Item Fade-In
* Item Fade-Out 
* Take Pitch
* Take Playrate
### Copy and paste item properties
* **Copy:** Select an item (source item) and use the action 'nodzsound-Copy_Item_Properties' to copy the item properties.
* **Paste:** Select the target item and use any of the provided paste actions to paste the properties that you need.

The following paste options are available: 
* **nodzsound-Paste_Item_Properties_LENGTH:** Pastes the length of the source item to the target item.
* **nodzsound-Paste_Item_Properties_PITCH:** Pastes the pitchshift of the source item to the target item.
* **nodzsound-Paste_Item_Properties_PLAYRATE:** Pastes the playrate of the source item to the target item.
* **nodzsound-Paste_Item_Properties_FADES:** Pastes the fade-in and fade-out of the source item to the target item.
* **nodzsound-Paste_Item_Properties_FADE-IN:** Pastes the fade-in of the source item to the target item.
* **nodzsound-Paste_Item_Properties_FADE-OUT:** Pastes the fade-out of the source item to the target item.
* **nodzsound-Paste_Item_Properties_ALL:** Pastes all mentioned properties of the source item to the target item.

> **IMPORTANT:** Pitch and Playrate are take properties. They are copied from the currently active take within the source item and pasted to the currently active take within the target item.
