# Player Movement and Synchronization
FlowVR automatically turns off interpolation for your network player. This is due to FlowVR assuming that you will check the `Disable Local Player` boolean on the network player. <br/><br/>
![image](https://github.com/user-attachments/assets/9e717890-d3f4-4303-b142-907b08665b9a)

It is standard practice in multiplayer games to not allow the local player to see their network player. This is due to input delay, lag, etc.

## How to fix snappy or incorrect movements (Turning on interpolation)
If you have a rig on your networked player prefab, make sure all rotation and position fields on it are set to `0, 0, 0` for it to follow the correct space. <br/>
If you are having snappy movements, navigate to all `NetworkTransform`'s on the networked player prefab and disable the `Disable Shared Mode Interpolation` boolean, to turn on interpolation. <br/><br/>
![image](https://github.com/user-attachments/assets/aa001b66-9423-4855-a8f9-1b4e23506dea)
