# What you will need

To be able to use the character controller you will need:

1. A Unity capsule as player with a Character Controller component attached to it.
2. A Camera attached to the Player as a child.
3. Set the Player (and it's children) to its own layer and have the Camera ignore that layer.
4. Enable Unity's old input method.

***

# Setting everything up

1. Attach the 'PlayerMovement' C# file to the Player.
2. Attach the 'CameraMovement' and 'Bobbing' C# files to the Camera.
3. Click "Play" and test everything out, then adjust the values according to your wishes (see how below).

## Adjusting the movement
<img width="427" height="78" alt="image" src="https://github.com/user-attachments/assets/3fb21f71-bf12-4f97-aa5a-6228744fec08" />

Assign the values of walking/running speed according to desire and relative to the size of your map.

Use "Enable Running" to enable/disable the ability to run.

## Adjusting the jumping and double-jumping
<img width="429" height="121" alt="image" src="https://github.com/user-attachments/assets/79fc58d4-e064-403d-823c-ffb2000f0453" />

Use "Enable Jump" and "Enable Double Jump" to enable/disable the ability to jump and double jump, respectively.

Adjust the values for the "Jump force" and "Double Jump Force" to change the height of jumps and double jumps, respectively.

Adjust the value for "Gravity Force" to change the gravity force affecting the player after jumping or double jumping.

## Adjusting the dashing
<img width="428" height="83" alt="image" src="https://github.com/user-attachments/assets/ca9b1265-03d5-4d6f-932b-5ed641f8b719" />

Use "Enable Dashing" to enable/disable the ability to dash.

Adjust the values of "Dash Speed" and "Dashing Distance" based on desire for how the dashing should feel. If you play around with these values you will get your desired effect of dash.

### NOTE
Dashing currently can only be done once. It is designed for you to be able to reset the ability either via time or pick-ups. The dashing ability is activated by "Q".

## Adjusting the bobbing
<img width="482" height="150" alt="image" src="https://github.com/user-attachments/assets/a389be4a-6778-4038-87f9-f01f69b08785" />

### Adjusting the camera side tilt effect
"Max Camera Tilt Angle" is the maximum angle at which the camera will turn (sway) when the player moves sideways.

"Camera Tilt Speed" is the speed at which the camera reaches that max tilt angle and also recovers from it after the player stops moving sideways.

### Adjusting the bobbing effect
<img width="255" height="412" alt="image" src="https://github.com/user-attachments/assets/8206ebfa-b41a-48df-964c-880c10d36d96" />
<br>
<img width="478" height="23" alt="image" src="https://github.com/user-attachments/assets/16877e57-00b9-4c54-9e0b-cdd80cc869fa" />

"Camera Body Offset" is the cameras y-position as a child of the player. First manually adjust the camera on the player to an elevation you desire, then set "Camera Body Offset" as the cameras y-position.

"X/Y Bobbing Distance Multiplier" assign the size of the infinity-sign-path that the camera will move in (that generates the bobbing effect). See image below.

<img width="384" height="256" alt="infinigty" src="https://github.com/user-attachments/assets/673e2c33-140d-45fd-bcce-9aa9fdea021f" />



## Adjusting the sound effects
_If you choose to have audio, you must assign audio for footsteps, jumping and dashing._

<img width="483" height="271" alt="image" src="https://github.com/user-attachments/assets/d578e1a3-63bd-40a1-aff7-b3d881a28842" />

Use "Enable Sounds" to enable/disable sound effects (using different gameObjects with audioSources).

Variables "Footstep Volume Min/Max" and "Footstep Speed Min/Max" directly affect the footsteps' sound effects. You can add one footstep sound effect or many more (to make it sound more natural).

The variable "Footstep Delay" decides the time between each time a footstep sound effect is triggered. It is very frame-rate dependent and also depends on how long your footsteps' sound effects are (just mess around with the values and see what sounds best).

***