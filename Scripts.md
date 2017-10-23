Stats: attached to the player prefab. It stores basic information about the prefab a player is controlling. Including MaxHp, CurrentHp and a function to show tutorial. 

Move: attached to the player prefab. It has the functions needed to move the character. Update the player's position to the server/host and Sync to other clients. It also has a variable public float Speed for the movement speed, which can be modified later.

UseElement: attached to the player prefab. It is the most compacted script. I made it messy looking for coding convenience. in void Update() function, the script licenses for user's input. When left mouse button is clicked, it checks the elements selected by iterating though the storage list and determine the right function to call to preform an action. These function are also in this script named by their required elements like"AAAD".

[command] functions will only be executed on server.

Hit: is attached to the bullet that is spawned by left clicking without using any elements. Modifiable damage.

EleSpawn: is attached to the Spawning object. It only works on the server/host. The spawn information will be Synced to clients.

background: is attached to the Spawning object. It takes care of the map spawning, which is designed to be random in later development stages.