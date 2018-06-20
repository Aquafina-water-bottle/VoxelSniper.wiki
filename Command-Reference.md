#### `/brush [brush-args]` (alias `/b`)
* Without args: shows the current brush that you have
* With args: pass

```
>/sponge:help b
VoxelSniper brush settings
[<brush>] [<brush_args…>]

>/b
Current tool: Default Tool
Brush Type: Snipe
Performer: type
Voxel: minecraft:air
```

#### `/v [material]`
* Sets your primary material (as opposed to your secondary material with `/vr`)
* Otherwise, uses the block you're looking at

```
>/sponge:help v
VoxelSniper material selection
[<sniper>] [<material>]

>/v (while looking at spruce leaves)
Voxel: minecraft:leaves[check_decay=false,decayable=false,variant=spruce]

>/v TODO block
```

#### `/vc <sniper> <center>`
* pass

```
>/sponge:help vc
VoxelSniper Center point selection
[<sniper>] <center>

>/vc
[Not enough arguments!]
[Usage: /%s %s] vc [<sniper>] <center>
```

#### `/vh <sniper> <height>`
* pass

```
>/sponge:help vh
VoxelSniper Height selection
[<sniper>] <height>

>/vh
[Not enough arguments!]
[Usage: /%s %s] vh [<sniper>] <height>
```

#### `/vl [sniper] [args]`
```
>/sponge:help vl
VoxelSniper material list selection
[<sniper>] [<args…>]
>/vl
Block Types Selected: minecraft:grass[snowy=false]
```

#### `/vi [sniper] <key> = <value>`
```
>/sponge:help vi
VoxelSniper Ink selection
[<sniper>] <key> = <value>

>/vi
[Not enough arguments!]
[Usage: /%s %s] vi [<sniper>] <key> = <value>
```

#### `/vir [sniper] <key> = <value>`
```
>/sponge:help vir
VoxelSniper Replace Ink selection
[<sniper>] <key> = <value>
>/vir
[Not enough arguments!]
[Usage: /%s %s] vir [<sniper>] <key> = <value>
```

#### `/vs [sniper] [args]
* pass

```
>/sponge:help vs
VoxelSniper material list selection
[<sniper>] [<args…>]

>/vs
VoxelSniper - Current Brush Settings:
Current tool: Default Tool
Brush Type: Snipe
Performer: type
Voxel: minecraft:grass[snowy=false]
```

#### `/u <sniper> [<count>]`

```
>/sponge:help u
VoxelSniper undo
[<sniper>] [<count>]

>/u
There's nothing to undo.
```

#### `/uu [sniper] <target>`
* pass

```
>/sponge:help uu
VoxelSniper undo other user
[<sniper>] <target>

>/uu
[Not enough arguments]
[Usage: /%s %s] uu [<sniper>] <target>
```

#### `/d [sniper]`
```
>/sponge:help d
Resets your VoxelSniper brush settings
[<sniper>]

>/d
Brush settings reset to their default values.
```


#### `/p [sniper]`
```
>/sponge:help p
VoxelSniper performer selection
[<sniper>] <performer>

>/p
[Not enough arguments!]
[Usage: /%s %s] p [<sniper>] <performer>
```


#### `/btool`
* pass

```
>/sponge:help btool
VoxelSniper brush tool settings
[<sniper>] <args…>

>/btool
[Not enough arguments!]
[Usage: /%s %s] btool [<sniper>] <args…>
```