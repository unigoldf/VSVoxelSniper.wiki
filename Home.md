## Tool Items

The tools you need are the Ornate Gold Arrow, and Blasting Powder.

<img width="157" height="87" alt="image" src="https://github.com/user-attachments/assets/484d6bcd-294d-4d8c-9945-7469ea54eaed" />

---

## Undo

You're currently able to undo your last 30 brush strokes.

| Usage | Description |
|---------|-------------|
| `/u` | To undo once |
| `/u 5` | To undo 5 times |

---

## Brush Size

| Usage | Structure | Description | Example |
|:------|:----------|:------------|:--------|
| Fixed Size | `/b #` | Each stroke will have the same radius. | `/b 7` | 
| Modifiable Size | `/b #,#` | The second number will be used as the brush radius while left shift is held | `/b 10,5` |
| Ranged Size | `/b #-#` | Each stroke radius will be randomly selected between the supplied numbers | `/b 5-20` |
| Ranged and Modified | `/b #-#,#-#` | Uses two ranges, the second being activated while left shift is held | `/b 10-20,3-10` |

---

## Voxel Height

Certain brushes such as the Spike Brush and Cylinder brush have a vertical component.
| Usage | Structure | Description | Example |
|:------|:----------|:------------|:--------|
| Fixed Size | `/vh #` | Each stroke will have the same height | `/vh 12` | 
| Ranged Height | `/vh #-#` | Each stroke will be randomly selected between the supplied numbers | `/v 6-12` |


---

## Voxel Centroid

The only current use case for this is a vertical offset when performing a copy operation in the clone stamp brush. I've never found this method of implementation useful, so it may be subject to change. For now however, it works the same way as the original plugin.
| Usage | Structure | Description | Example |
|:------|:----------|:------------|:--------|
| Fixed Size | `/vc #` | Each stroke will have the same vertical | `/vh 12` | 

---

## Brush Material Performers

Performers define how materials interact with existing blocks when brushing.

| Performer | Name | Description |
|------|------|-------------|
| `m` | **Material** | Places material(s) in the shape specified |
| `mm` | **Material Replace** | Replaces specified material(s) with another specified material(s) |
| `o` | **Override** | Replaces all non-air blocks with specified material(s) |
| `os` | **Override Solid** | Replaces all non-air blocks on the solid layer with specified material(s) |
| `ol` | **Override Liquid** | Replaces all non-air blocks on the fluid layer with specified material(s) |

**Examples:**
- `/b b mm` — Ball brush that only replaces specified material types
- `/b v m` — Voxel brush that replaces everything

---

## Material Selection

| Command | Description |
|---------|-------------|
| `/v` | Sets your material list to whichever block you're looking at |
| `/v BlockID` | Sets your material list to the specified block ID |
| `/v add BlockID` | Adds the specified material to your material list *(can also just look at the desired block)* |
| `/v remove BlockID` | Removes the specified material from your material list *(can also just look at the desired block)* |
| `/vr ...` | Handles the material replace list. Same handling functions as `/v` |

> 📖 Block IDs: [Vintage Story Wiki — Block Codes](https://wiki.vintagestory.at/Block_codes)

---



## **Implemented Brushes:**

### # Material Placement Shapes:


* **Snipe** (single block) - /b s

* **Ball** - /b b

![ball2](https://github.com/user-attachments/assets/e0d3a852-2c19-4a2d-8877-e7f94bf055ac)


* **Disk** - /b d

* **Voxel** - /b v

* **VoxelDisk** - /b vd

* **DiskFace** - /b df

* **VoxelDiskFace** - /b vdf

<img width="529" height="366" alt="image" src="https://github.com/user-attachments/assets/6d64a6d6-1054-4121-9d4c-ac1391163ecc" />


* **Line** - /b line - Created a line between two points. Set starting point with gunpowder, set end point with the arrow (hold left shift to use your players position.

* **Ray** - /b ray - Creates a line from your head position to the target block.

* **Set** - /b set - Sets a defined volume to the specified material. Set starting point with gunpowder, set end point with the arrow (hold left shift to use your players position

* **Spike** - /b spike - INTENSIVE! Creates a spike. Use /vh # or /vh #-# to specify the length or use a range of lengths. Your brush size will determine the base size. The brush size is hard limited to a maximum of 25 for this brush.

![spike2](https://github.com/user-attachments/assets/7a8f961d-a337-4df6-a2c1-c5d678a813c1)

* **Cylinder** - /b c - Creates a cylinder upward from the point clicked. Use /vh to specify the height.

* **Fill Down** - /b fd - replaces air with your selected material downwards until blocks are encountered

* **Fill Fluid** - /b ff - works similarly to fill down, but only effects the fluid layer

![ff2](https://github.com/user-attachments/assets/0193d65c-18d4-46c6-9896-e1c8f70e306a)



### Overlay Brush

/b over d# OverlayPerformer

- **`d#`** — Depth *(e.g., `/b over d3` replaces 3 blocks deep)*

| OverlayPerformer | Description |
|------------------|-------------|
| **All** | Replaces all blocks |
| **Some** | Uses filters to avoid replacing blocks you probably don't want changed |
| **Replace** | Manually specify the blocks to replace with the `/vr` list |



![overlay2](https://github.com/user-attachments/assets/976e389e-f61d-4bc4-bd9e-70bb82ca66c8)


---


### Erosion Brushes:

These brushes work by either adding or removing blocks around existing blocks based on the number of faces that are exposed on said existing blocks. Each variant of this brush simply uses different numerical thresholds when deciding to fill in or remove a block.

* /b e melt

![melt2](https://github.com/user-attachments/assets/aacfea14-42f7-4369-963f-ec927ad58594)

* /b e lift

![lift2](https://github.com/user-attachments/assets/ab235488-8bcf-4066-b1ad-cb848ffc2af9)

* /b e fill

![fill2](https://github.com/user-attachments/assets/3e7c5033-f920-4a3b-a72c-aed6e435c437)

* /b e smooth

![smooth2](https://github.com/user-attachments/assets/ee39c8f1-944c-48af-9be5-b78c3bef4806)

### Blend Brushes:
| Command | Brush |
|---------|-------|
| `/b bb` | Blend Ball |
| `/b bv` | Blend Voxel |
| `/b bd` | Blend Disk |
| `/b bvd` | Blend Voxel Disk |

---

### Splatter Brushes

Splatter brushes place blocks randomly within an area using three parameters:

| Parameter | Purpose |
|-----------|---------|
| `s%` | **Seed** — controls the percentage of seed blocks in the area |
| `g%` | **Growth** — controls the likelihood of a growth forming from a seed |
| `r#` | **Repeat** — controls the number of iterations |

**Percentage reference:**

| Value | Meaning |
|-------|---------|
| `1` | 0.01% |
| `50` | 0.5% |
| `2000` | 20% |
| `10000` | 100% |

**Available splatter brushes:**

| Command | Brush |
|---------|-------|
| `/b sb s% g% r#` | Splatter Ball |
| `/b sv s% g% r#` | Splatter Voxel |
| `/b sd s% g% r#` | Splatter Disk |
| `/b svd s% g% r#` | Splatter Voxel Disk |
| `/b sdf s% g% r#` | Splatter Disk Face |
| `/b svdf s% g% r#` | Splatter Voxel Disk Face |
| `/b sover d# OverlayPerformer s% g% r#` | Splatter Overlay |

**Examples:**
- `/b svd s2000 g0 r0`


<img width="658" height="448" alt="2025-09-18_20-30-30" src="https://github.com/user-attachments/assets/e3cb45e9-3d1a-4daf-a1bf-2b1c439e28c5" />


- `/b svd s100 g7000 r10`

<img width="658" height="448" alt="2025-09-18_20-31-11" src="https://github.com/user-attachments/assets/30dc9772-541b-485e-9df9-42bbaf166273" />


For a better explanation here is a video!
https://www.youtube.com/watch?v=bTlaWFfl3R0

---

### Clone Stamp

/b cs Mode r:RotationMode q:QueueMode f:(boolean)ForestMode d:ForestModeDensity

Clone Stamp is a tool to quickly copy and paste decorations around an environment — great for custom trees and boulders.

- **Copy radius** is determined by your brush size; **height** by `/vh #`.
- **Copy** an area by clicking the base with **Blasting Powder**.
  - 💡 *Tip: build your decoration on top of a dirt block, then copy from that block.*
- Adjust the vertical copy position with `/vc #`.

**Mode** — Example: `/b cs a`

| Tool Mode | Behavior |
|-----------|----------|
| `a` | Pastes without air |
| `f` | Pastes without altering any non-air blocks in the paste zone |
| `d` | Pastes including air from the copied region |

**Rotation** — Example: `/b cs r:c`

| Rotation Mode | Behavior |
|---------------|----------|
| `n` | No rotation |
| `r` | Random rotation |
| `c` | Cycled rotation (rotates 90° per placement) |

**Queue** — Example: `/b cs q:r`

You can create a queue of up to **10 selections** by right-clicking with Blasting Powder. Press **Left Shift + Right Click** to clear your queue.

| Queue Mode | Behavior |
|------------|----------|
| `s` | Single — no queue |
| `r` | Random — each placement is randomly selected from your queue |
| `c` | Cycle — each placement is selected sequentially from your queue |

**Forest Mode** — Example: `/b cs f:true`

Uses the same algorithm as the Forest brush to spread placement over an area rather than at a single block.

**Forest Density** — Example: `/b cs d:.8`

Specifies the density of placement when Forest Mode is enabled. Range: `.01` – `1`.

---

### Height Brush

/b hb MapName mode:mode rotation:rotationmode

- Use `/b hb list` to see available height maps.
- Add your own maps to:
  - **Single player:** `/VintagestoryData/ModConfig/VSVoxelSniperConfig/HeightMaps/`
  - **Server:** `data/ModConfig/VSVoxelSniperConfig/HeightMaps/`
  - If the directory doesn't exist, run the game/server with the mod installed once and it will be created.
- The **Arrow** performs height brush operations; the **Blasting Powder** performs a ball replace that replaces all non-air blocks with your selected material.

**Mode** — Example: `/b hb m:n`

| Mode | Behavior |
|------|----------|
| `n` | **Normal** — builds up from the ground |
| `i` | **Invert** — pushes into the ground *(try the `crateri` map)* |
| `f` | **Flatten** — builds up but does not exceed the height of the target block |

**Rotation** — Example: `/b hb r:n`

| Mode | Behavior |
|------|----------|
| `n` | None |
| `r` | Random rotation per stroke |
| `c` | Cycle — rotates 90° per stroke |
| `90` | Rotates 90° from starting rotation |
| `180` | Rotates 180° from starting rotation |
| `270` | Rotates 270° from starting rotation |

![hb2](https://github.com/user-attachments/assets/b04e70a1-bbfc-471a-88d9-a97af3f17099)

![hbf2](https://github.com/user-attachments/assets/bc9bc2bc-1d1b-4368-80f6-1d38c4044e5b)

---

### Trees

**Single Tree**

/b tree TreeType s:#-#

Creates a single tree on the clicked block.

- Specify multiple tree types by separating them with commas:
  > Example: `/b tree fir,redwoodpine,oldenglishoak`
- Specify a size or size range with the `s:` parameter:
  > Example: `/b tree acacia s:.6-1.3`

**Forest**

/b forest TreeType s:#-# d#

Creates a forest in a cylindrical shape from your clicked block.

- Same options as the tree brush, plus a **density** parameter (`.01`–`1`):
  > Example: `/b forest fir,larch s:.6-1.2 d:.8`


![forest2](https://github.com/user-attachments/assets/7403d9dc-cb75-45d2-8d04-f8d4f13e6649)

---

### Utility Brushes:
* /b drain - removes liquids on the liquid layer

![drain2](https://github.com/user-attachments/assets/a951a7da-5ad5-4356-a5c2-b82a7c7f0f98)


* /b tp - teleports you to the target block

* /b ruler - measures distance between 2 points. use blasting powder to set your first position, and the arrow to set your second. You can hold shift to use your players position.

* /b er - Entity Removal, a brush to remove entities such as drops, animals, mobs. Does not remove all entities. NOT UNDOABLE, so be careful.

---

### Just For Fun:


* /b lightning - shoots a bolt of lightning at your target block

---

### Client Settings:

* /vs range # - to set your sniping range

* /vs liquidselectable true|false - to set if your brush will return liquid block ("ls" for shorthand)

* /vs strokefrequency # - to set the cooldown in seconds between brush strokes (between .05 and 1. default is .1, "sf" for shorthand)

* /vs highlight true|false - to set if you want your target block highlighted ("hl" for shorthand)

---

## Permissions

vsvoxelsniperuser Grants user ability to use voxelsniper


* /player PLAYERNAME privilege grant vsvoxelsniperuser
