# R3X Library

A Lua UI library for Roblox with tabs, interactive controls, animated gradients, mobile scaling, notifications, and configuration support.

## Features

- Modern window interface.
- Draggable main window.
- Floating open/close button.
- Mobile viewport scaling.
- Animated gradient styling.
- Optional image backgrounds and rotation.
- Intro screen.
- Tabs and sections.
- Buttons, toggles, sliders, dropdowns.
- Keybinds with optional hold mode.
- Textboxes and color pickers.
- Notifications.
- Configuration loading and saving.
- Callback support.
- Flag system.
- Destroy and lifecycle methods.

## Installation

Source:
https://raw.githubusercontent.com/aliazayduazaydu-cpu/R3X-library/refs/heads/main/Library

```lua
local R3X = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/aliazayduazaydu-cpu/R3X-library/refs/heads/main/Library"
))()
```

## Quick Start

```lua
local Window = R3X:MakeWindow({
    Name = "R3X Hub",
    IntroEnabled = true,
    IntroText = "Welcome to R3X",
    SaveConfig = false
})

local Tab = Window:MakeTab({
    Name = "Main",
    Icon = "home"
})

Tab:AddSection({
    Name = "Main Features"
})

Tab:AddLabel("Welcome to R3X Library")

Tab:AddParagraph(
    "About",
    "A reusable Roblox UI library."
)

Tab:AddButton({
    Name = "Click Me",
    Callback = function()
        print("Button clicked")
    end
})

Tab:AddToggle({
    Name = "Example Toggle",
    Default = false,
    Callback = function(value)
        print(value)
    end
})
```

## Window Configuration

| Option | Description |
|---|---|
| Name | Window title |
| ConfigFolder | Configuration folder |
| SaveConfig | Enables configuration support |
| HidePremium | Hides secondary profile text |
| IntroEnabled | Enables intro screen |
| IntroText | Intro message |
| CloseCallback | Close callback |
| ShowIcon | Shows window icon |
| Icon | Window icon |
| IntroIcon | Intro screen icon |

## Tabs

```lua
local Tab = Window:MakeTab({
    Name = "Settings",
    Icon = "settings",
    PremiumOnly = false
})
```

## Available Elements

### Section

```lua
Tab:AddSection({
    Name = "General"
})
```

### Label

```lua
local Label = Tab:AddLabel("Hello")
Label:Set("Updated Text")
```

### Paragraph

```lua
local Paragraph = Tab:AddParagraph(
    "Information",
    "Description goes here"
)

Paragraph:Set("Updated description")
```

### Button

```lua
Tab:AddButton({
    Name = "Execute",
    Callback = function()
        print("Executed")
    end
})
```

### Toggle

```lua
local Toggle = Tab:AddToggle({
    Name = "Enable",
    Default = false,
    Flag = "EnableFeature",
    Save = true,
    Callback = function(value)
        print(value)
    end
})

Toggle:Set(true)
```

### Slider

```lua
local Slider = Tab:AddSlider({
    Name = "Speed",
    Min = 0,
    Max = 100,
    Default = 16,
    Increment = 1,
    ValueName = " Speed",
    Callback = function(value)
        print(value)
    end
})

Slider:Set(25)
```

### Dropdown

```lua
local Dropdown = Tab:AddDropdown({
    Name = "Select",
    Options = {"One", "Two", "Three"},
    Default = "One",
    Callback = function(value)
        print(value)
    end
})

Dropdown:Set("Two")
Dropdown:Refresh({"Red", "Green", "Blue"}, true)
```

### Keybind

```lua
local Bind = Tab:AddBind({
    Name = "Keybind",
    Default = Enum.KeyCode.G,
    Hold = false,
    Callback = function(value)
        print(value)
    end
})

Bind:Set(Enum.KeyCode.H)
```

### Textbox

```lua
Tab:AddTextbox({
    Name = "Enter Text",
    Default = "",
    TextDisappear = false,
    Callback = function(text)
        print(text)
    end
})
```

### Colorpicker

```lua
local Picker = Tab:AddColorpicker({
    Name = "Color",
    Default = Color3.fromRGB(0, 170, 255),
    Callback = function(color)
        print(color)
    end
})

Picker:Set(Color3.fromRGB(0, 255, 120))
```

## Appearance

### Animated Gradient

```lua
Window:SetGradient(
    Color3.fromRGB(0, 200, 150)
)
```

### Background Image

```lua
Window:SetBackgroundImage(
    true,
    "rbxassetid://123456789",
    true
)
```

Disable:

```lua
Window:SetBackgroundImage(false)
```

## Notifications

```lua
R3X:MakeNotification({
    Name = "R3X",
    Content = "Library loaded!",
    Image = "rbxassetid://4384403532",
    Time = 5
})
```

## Configuration

```lua
local Window = R3X:MakeWindow({
    Name = "R3X",
    ConfigFolder = "R3XConfig",
    SaveConfig = true
})

R3X:Init()
```

Controls need a unique Flag and Save = true to participate in configuration saving.

## Library Methods

| Method | Description |
|---|---|
| MakeWindow(config) | Creates the main window |
| MakeTab(config) | Creates a tab |
| AddSection(config) | Adds a section |
| AddLabel(text) | Adds a label |
| AddParagraph(title, content) | Adds a paragraph |
| AddButton(config) | Adds a button |
| AddToggle(config) | Adds a toggle |
| AddSlider(config) | Adds a slider |
| AddDropdown(config) | Adds a dropdown |
| AddBind(config) | Adds a keybind |
| AddTextbox(config) | Adds a textbox |
| AddColorpicker(config) | Adds a color picker |
| SetGradient(color) | Applies gradient styling |
| SetBackgroundImage(...) | Sets the background |
| MakeNotification(config) | Displays a notification |
| Init() | Attempts configuration loading |
| IsRunning() | Checks UI state |
| Destroy() | Destroys the UI |

## Requirements

The source uses Roblox services and environment-specific APIs:

- Players
- TweenService
- UserInputService
- RunService
- HttpService
- gethui
- writefile
- readfile
- isfile
- isfolder
- makefolder
- loadstring
- HTTP access

Availability depends on the execution environment.

## Known Limitations

- Colorpicker touch dragging is not fully implemented.
- Keybind configuration persistence needs improvement.
- Some input connections may need additional cleanup.
- External reporter functionality makes a network request.
- Configuration saving depends on file APIs.
- The library is executor-oriented and is not a standard Studio LocalScript library.
- PremiumOnly is a UI restriction, not a security system.

## Example

```lua
local R3X = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/aliazayduazaydu-cpu/R3X-library/refs/heads/main/Library"
))()

local Window = R3X:MakeWindow({
    Name = "R3X Demo",
    IntroEnabled = true,
    SaveConfig = false
})

local Home = Window:MakeTab({
    Name = "Home",
    Icon = "home"
})

Home:AddSection({Name = "Welcome"})

Home:AddButton({
    Name = "Notification",
    Callback = function()
        R3X:MakeNotification({
            Name = "R3X",
            Content = "Welcome!",
            Time = 5
        })
    end
})

Window:SetGradient(Color3.fromRGB(0, 200, 150))
```

---

**R3X Library**  
A reusable Lua UI library for creating organized Roblox interfaces.
