Genes are the high level attributes that will control the look of the character.

##Name
This is the name that will be used to modify the Gene. This should be a simple descriptor for what the Gene controls such as "Height", "Arm Length", or "Nose Size". The Gene's name can be used to edit the Gene at runtime.

##Value
This is the factor by which the Gene will change the Base Character. A value of 1 corresponds to the size of the Base Character.

##Bones
The Bones list is a list of the bones that the Gene is to modify.
###Name
This is the name of the bone in the Base Character's Armature.
###Mask
The mask dictates how the Gene will change the bone. A 1 in a component of the mask will result in the bone scaling in the local direction corresponding to that component by the Gene's value. A 0.5 in a component will result in the Gene being half effective in that direction. And a zero will result in the Gene not effecting that direction at all.

i.e. A "Height" Gene may include the leg, arm, spine bones with masks of (1, 0, 0) if the local X is along the length. On that same character a "Girth" Gene may include the spine bones with masks of (0,1,0.75) so that the torso will scale forward the full amount, the width will increase but not as much, and the character won't get taller.