# Player Customization
### To customize your player, over the network, access the **FlowVRPlayer** class.

### Usernames
Sets a username and displays it over the network. <br />
```cs
FlowVRPlayer.Instance.SetUsername(string username);
```
The Player's username is stored in `PlayerPrefs.GetString("Username")` unless configured otherwise.

<br />

### Colors
Sets a color and displays it over the network. <br />
```cs
FlowVRPlayer.Instance.SetColor(Color color);
```
The Player's color is stored in `PlayerPrefs.GetString("Color")` unless configured otherwise.

<br />

### Cosmetics <br />
Enables or disables a cosmetic, depending on the parameters provided, and displays it over the network. <br />
The cosmetic must be set up first in the Cosmetics struct located in the FlowVRPlayer prefab, or you will experience errors, and it will not work. <br />
`cosmetic` must be the same name as the GameObject set on the Cosmetic item struct.
```cs
FlowVRPlayer.Instance.SetCosmetic(string cosmetic, bool choice);
```
Each cosmetic that is set will create a entry in PlayerPrefs. <br />
![image](https://github.com/user-attachments/assets/191cc4fe-3011-4014-a1c1-f127426fe5e5)<br />
`cosmeticobj` should be set to a GameObject inside of the FlowVR Player prefab.<br/>
Cosmetics will automatically sync for late joiners.<br/>
FlowVR stops syncing cosmetics over the network after 10 are enabled on a player.

