# a) Copy Item Properties
This script collection was suggested by a member of [Airwiggles](https://www.airwiggles.com). You can use these scripts to copy item properties from one item to another. The following properties are supported: 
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

### Multiple sources and targets
You can copy properties from multiple items to multiple items. Here is how it works: 
1. If the amount of source items(s) and target items(t) are equal, the properties will be pasted 1:1. Example: 
 `s1 -> t1 / s2 -> t2 / s3 -> t3`
2. If the amount of source items (s) is smaller than the amount of target items, the script will cycle through the source items until all target items have received new properties. Example: `s1 -> t1 / s1 -> t2 / s1 -> t3`
3. If the amount of source items (s) is higher than the amount of target items (t), the script will only use the properties of as many source items as there are target items. Example: `s1 -> t1 / s2 -> t2 / s3 -> XX`

# b) Lock Tracks
This script collection contains scripts that lock track controls, items, and the take selection of all selected tracks. This is more convenient than switch the lock state of each track, item, and take manually and brings reapers lock features closer to other DAWs. The collection contains the following scripts: 
* nodzsound-Toggle_Track_Lock: Toggles tracks between the locked and unlocked state. 
* nodzsound-Track_Lock_On: Locks all selected tracks. 
* nodzsound-Track_Lock_Off: Unlocks all selected tracks.