## Tool Items

The tools you need are the Ornate Gold Arrow, and Blasting Powder.

<img width="157" height="87" alt="image" src="https://github.com/user-attachments/assets/484d6bcd-294d-4d8c-9945-7469ea54eaed" />


## **Undo:**
/u to undo one

/u 5 to undo 5 times


## **Set your brush size:**


set brush size

/b #   

example: /b 6



Set an alternate (modified) brush size which is activated by holding the left shift key.

/b #,#   

example: /b 15,5   (in this example your normal brush size will be 15, if you hold left shift it will be modified to 5)



Specify a range. Your brush size will be a random number between the two specified.

/b #-#   

example: /b 1-10   (in this example every time your click the brush size will be a random size between 1 and 10)



Use a range and modified size.

/b #-#,#-#   
example: /b 10-20,3-7   (Normal range is 10 to 20, and the modified range is 3 to 7)



## **Brush Material Performers**

m - Material, places material(s) in the shape specified.

mm - Material Replace, replaces a specified material(s) with another specified material(s).

ex: /b b mm   (ball brush that will only replace specified material types)

ex:/b v m   (voxel brush that will replace everything)



## **Material Selection**

Place Material:

/v - sets your material list to whichever block you're looking at.

/v BlockID - sets your material list to the specified block id.

https://wiki.vintagestory.at/Block_codes

/v add BlockID - adds the specified material to your material list. (you can also just look at the desired block)

/v remove BlockID - removes the specified material from your material list. (you can also just look at the desired block)

/vr handles the material replace list, and has the same handling features.



## **Implemented Brushes:**

### # Material Placement Shapes:


Snipe(Single Block) - b s

Ball - /b b

Disk - /b d

Voxel - /b v

VoxelDisk - /b vd

DiskFace - /b df

VoxelDiskFace - /b vdf

<img width="1059" height="732" alt="image" src="https://github.com/user-attachments/assets/6d64a6d6-1054-4121-9d4c-ac1391163ecc" />


Line - /b line (set starting point with gunpowerder, set target point with the arrow) (hold left shift to use your players position)

Ray - /b ray (creates a line from your head position to the target block)

Set - /b set (sets a defined volume to the specified material) you can use the shift key to use for feet position

Dill Down - /b fd (replaces air with your selected material downwards until blocks are encountered)

Fill Fluid - /b ff (works similarly to fill down, but only effects the fluid layer)



### Overlay - /b over d# OverlayPerformer

d is for debth (/b over d3) will replace 3 blocks deep

Overlay Performers: 

All (replaces all blocks), 

Some (uses filters to avoid replacing blocks you probably don't want changed), 

Replace (manually specify the blocks to replace with the "/vr" list)

<img width="1539" height="807" alt="image" src="https://github.com/user-attachments/assets/2d796744-cb8c-4317-a1b3-4a6204d30148" />




### Erode Brushes:
/b e melt - to melt the terrain

/b e lift - to lift the terrain

/b e fill - to fill the terrain

/b e smooth - to smooth the terrain


### utility brushes:
/b drain (removes liquids on the liquid layer)


/b tp (teleports you to the target block)



### just for fun:


/b lightning (shoots a bolt of lightning at your target block)


## Permissions


vsvoxelsniperuser Grants user ability to use voxelsniper


/player PLAYERNAME privilege grant vsvoxelsniperuser
