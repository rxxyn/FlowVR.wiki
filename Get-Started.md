# Get Started
### Welcome to FlowVR. <br/>
The recommended Unity version is [2021.3.28](https://unity.com/releases/editor/whats-new/2021.3.28#notes). <br />
No other version is ensured to work, and using other versions could cause error.<br />

All fields have Tooltips. This means you can hover over any of the fields if you are feeling confused or helpless.
![image](https://github.com/user-attachments/assets/ef18f1e1-228e-4564-a380-9da0b80e32d3)
 <br/> 
All scripts also have HelpUrls assigned. Click the question mark on the top of the script to navigate to the section for it. 
![image](https://github.com/user-attachments/assets/04bf913b-59bd-4579-af90-70c9ec187d12)

Start by importing the latest .zip in [Releases](https://github.com/rxxyn/FlowVR/releases) and import it into your project.

Make sure your project contains **NO** Photon SDKs. The .zip you will import contains Photon Fusion and Photon Voice already for easy use.<br/>

Navigate to Assets > Resources > FlowVR <br/>
Drop the `FlowVRManager.prefab` into your scene <br/>
![image](https://github.com/user-attachments/assets/31eeb8d4-b9ff-4b9d-b4c4-60cc4adfd702)
<br/>
<br/>
This is the FlowVRManager. <br/>
![image](https://github.com/user-attachments/assets/956b58e0-08a7-446d-9a1a-dbb87ef432eb) <br/>
Here you can modify the settings of the Player, Rooms, and Connecting. <br/> <br/>
Assign the Head, Left Hand, and Right Hand fields to GameObjects in your scene. This can be objects on a rig, static objects, or anything you want. <br/>
![image](https://github.com/user-attachments/assets/8988cc4a-6494-474e-a327-25f7df81919e) <br/>
<br/>

You can change these values, but it's probably better to keep them as they are. <br/>
![image](https://github.com/user-attachments/assets/fbf81af3-1cb5-41ff-8225-9c0f47c33157) <br/>
`Default Color` is the color the Player will default to if they don't have one saved, or ran into a error configuring theirs.<br/>
`Default Name` is the string that will be built off to construct a username with if the Player doesn't have one saved, or ran into a error configuring theirs.<br/>
`Max Player Count` is the amount of people that can connect to a single room. <br/>
`Default Queue` is the queue the Player will join if there was a error when passing a custom queue to `JoinRandomRoom()` or `JoinPrivateRoom()` <br/><br/>

You should not switch the values of `Runner and Voice` and `Player Prefab`, unless you know what your doing. <br/>
![image](https://github.com/user-attachments/assets/575c8219-d71b-4ed4-9b4f-dd892bdcb2e0)<br/>
`Connect On Awake` decides if the game will automatically put the player into a lobby or not when the game starts.