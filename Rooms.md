# Rooms
### To access rooms, use the **FlowVRManager** class.<br/>
You are not able to join rooms with player's on previous versions.

<br />

### Joining a random room
Joins a random room with the queue provided. <br />
If `queue` is left null, it will default to `FlowVRManager.Manager.DefaultQueue`
```cs
FlowVRManager.JoinRandomRoom(string queue)
```
<br />

### Joining a private room
Joins a private room with the room name and queue provided. <br />
If `room` is left null, it will default to a randomized numerical code. <br />
If `queue` is left null, it will default to `FlowVRManager.Manager.DefaultQueue`
```cs
FlowVRManager.JoinPrivateRoom(string room, string queue)
```

<br />

### Leaving Rooms
Leaves the current room the player is in
```cs
FlowVRManager.LeaveRoom()
```
<br />