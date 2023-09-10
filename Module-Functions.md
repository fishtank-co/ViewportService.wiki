# Functions

Functions are split into 3 sub-categories:

## Indexing and Editing

### Module:Index(FrameName (string), Parent (guiobject), Properties (table, optional))
_Creates a new ViewportFrame. Requirements are a FrameName and a Parent._

**Example**

```lua
Module:Index("MyFrame", script.Parent, {
    Size = UDim2.fromOffset(400, 200),
    AnchorPoint = Vector2.new(0.5, 0.5)
    Position = UDim2.fromScale(0.5, 0.5)
})
```

### Module:Set(FrameName (string), Properties (table))
_Updates the properties for an already existing frame._

**Example**

```lua
Module:Set("MyFrame", {
    Position = UDim2.fromScale(0, 0)
})
```

### Module:Destroy(FrameName (string))
_Removes an existing frame. **Similar to Module:Remove**, yet has a different purpose._

**Example**

```lua
Module:Destroy("MyFrame")
```

## Viewport Properties

### Module:SetView(CFrame)
_Sets the camera's CFrame. Models are always at 0, 0, 0, so point towards the center of the world._

**Example**

```lua
Module:SetView(CFrame.new(Vector3.new(0, 5, 5), Vector3.new(0, 0, 0)))
```

### Module:Lighting(FrameName (string), Vector3)
_Sets the LightingDirection value of a ViewportFrame._

**Example**

```lua
Module:Lighting("MyFrame", Vector3.new(-1, -1, -1))
```

### Module:Tween(FrameName (string), Time (number), Properties (table), EasingDirection (enum, optional), EasingStyle (enum, optional))
_Tweens the properties of a frame. Requires a FrameName, a number representing Time and properties._

_**This function yields!**_

**Example**

```lua
Module:Tween("MyFrame", 5, {ImageTransparency = 1})
```

## Model Editing

### Module:Insert(FrameName (string), ModelName (string), Model (worldmodel), Angle (CFrame, optional))
_Inserts a model into a frame. Requires a FrameName, ModelName and Model. **Models do not need to be a WorldModel, that's just the recommended type.**_

**Example**

```lua
Module:Insert("MyFrame", "MyModel", game.ReplicatedStorage.AModel)
```

### Module:Remove(FrameName (string), ModelName (string))
_Removes a model from a frame. **Similar to Module:Destroy**, yet has a different purpose._

**Example**

```lua
Module:Remove("MyFrame", "MyModel")
```

### Module:Angle(FrameName (string), ModelName (string), Angle (CFrame))
_Sets the angle of a model. **Similar to Module:Orientate, yet has a different purpose.**_

**Example**

```lua
Module:Angle("MyFrame", "MyModel", CFrame.Angles(0, math.rad(90), 0))
```

### Module:Orientate(FrameName (string), ModelName (string), Angle (CFrame))
_Changes the angle of a model. **Similar to Module:Angle, yet has a different purpose.**_

**Example**

```lua
Module:Orientate("MyFrame", "MyModel", CFrame.Angles(0, math.rad(45), 0))
-- The model would go from an orientation of 0, 0,0, to 0, 45, 0
```

## Full Example
```
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Grab the module
local Module = require(ReplicatedStorage.ViewportService.Module)

-- Set the distance from the center
Module:SetView(CFrame.new(0, 0, 3.5))

-- Index the viewportframe
Module:Index("MyFrame", script.Parent, {
    Size = UDim2.fromOffset(200, 200),
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundColor3 = Color3.new(0.5, 0.5, 0.5),
    LightColor = Color3.new(1, 1, 1)
})

-- Set the viewportframe's lighting
Module:Lighting("MyFrame", Vector3.new(-1, 0, -1))

-- Insert a sword model, no cloning required!
Module:Insert("MyFrame", "Sword", ReplicatedStorage.Sword)

-- Set the angle of the sword
Module:Angle("MyFrame", "Sword", CFrame.Angles(math.rad(270), math.rad(45), math.rad(180)))

-- Spin the sword for a second
for i = 1, 360 do
    Module:Orientate("MyFrame", "Sword", CFrame.Angles(0, math.rad(1), 0))

    task.wait(1 / 360)
end

-- Fade using Tweening
Module:Tween("MyFrame", 5, {ImageTransparency = 1})

-- The thread will wait for the tween to complete

-- Destroy sword
Module:Destroy("MyFrame")
```