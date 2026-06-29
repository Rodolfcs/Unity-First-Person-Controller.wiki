# What you will need

To be able to use the character controller you will need:

1. A Unity capsule as player with a Character Controller component attached to it.
2. A Camera attached to the Player as a child.
3. Set the Player (and it's children) to its own layer and have the Camera ignore that layer.
4. Enable Unity's old input method.

***
***
# Setting everything up

1. Attach the 'PlayerMovement' C# file to the Player.
2. Attach the 'CameraMovement' and 'Bobbing' C# files to the Camera.
3. Click "Play" and test everything out, then adjust the values according to your wishes (see how below).

## Adjusting the movement
<img width="427" height="78" alt="image" src="https://github.com/user-attachments/assets/3fb21f71-bf12-4f97-aa5a-6228744fec08" />

Assign the values of walking/running speed according to desire and relative to the size of your map. Use "Enable Running" to enable/disable the ability to run.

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
hello.

## Adjusting the sound effects.
hello.

***
***