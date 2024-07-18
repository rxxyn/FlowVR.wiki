# Player Customization
### To customize your player, over the network, access the **FlowVRPlayer** class.

Access the FlowVR namespace.
```cs
using FlowVR;
```

### Usernames
Sets a username and displays it over the network. <br />
```cs
FlowVRPlayer.SetUsername(string username);
```
<br />

### Colors
Sets a color and displays it over the network. <br />
```cs
FlowVRPlayer.SetColor(Color color);
```

<br />

### Cosmetics <br />
Enables or disables a cosmetic, depending on the parameters provided, and displays it over the network. <br />
The cosmetic must be set up first in the Cosmetics struct located in the FlowVRPlayer prefab, or you will experience errors, and it will not work. <br />
```cs
FlowVRPlayer.SetCosmetic(string cosmetic, bool choice);
```
![image](https://github.com/user-attachments/assets/191cc4fe-3011-4014-a1c1-f127426fe5e5)<br />
Cosmetics will automatically sync for late joiners.

