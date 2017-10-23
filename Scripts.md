Stats: attached to the player prefab. It stores basic information about the prefab a player is controlling. Including MaxHp, CurrentHp and a function to show tutorial. 

Move: attached to the player prefab. It has the functions needed to move the character. Update the player's position to the server/host and Sync to other clients. It also has a variable public float Speed for the movement speed, which can be modified later.

UseElement: attached to the player prefab. It is the most compacted script. I made it messy looking for coding convenience. in void Update() function, the script 