<div align="center">

# wmnr

**Single-file executor-side UI library for Roblox**

Three-window layout · live themes · key system · watermark · dependencies · config saving

![version](https://img.shields.io/badge/version-2.3.0-ec5aa5?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-4c8dbe?style=flat-square)
![language](https://img.shields.io/badge/language-Lua-blueviolet?style=flat-square&logo=lua)
![platform](https://img.shields.io/badge/platform-Roblox-red?style=flat-square&logo=roblox)

[![Discord](https://img.shields.io/badge/Join%20our%20Discord-5865F2?style=flat-square&logo=discord&logoColor=white&labelColor=5865F2)](https://discord.gg/brhBRUHqdw)

<br>

<!-- SCREENSHOT: upload the image to the repo as docs/preview.png (the line below picks it up automatically) -->
![preview](docs/preview.png)

<br>

**Quick start**

```lua
local wmnr = loadstring(game:HttpGet("https://raw.githubusercontent.com/Ikonnns/WMNRLibrary/main/wmnr.lua"))()
```

Re-executing automatically unloads the previous copy.

</div>

---

## ◈ Features

| | |
|---|---|
| ◆ **Three-window layout** | tabs · main · tool dock, with smooth eased dragging |
| ◆ **Live theme engine** | swap palettes at runtime — the whole UI repaints instantly |
| ◆ **Key system** | link buttons, Save Key, custom validation, blocks until verified |
| ◆ **Dependencies** | elements hidden until other elements are active — re-evaluates live |
| ◆ **Privacy modes** | mask your identity everywhere, down to your display name |
| ◆ **Config saving** | flagged elements persist, auto-saved after changes |
| ◆ **Built-in tools** | players list, keybind list, free draw, notifications |

---

## ◈ Window

```lua
local Window = wmnr:CreateWindow({
    Title = "My UI",                 -- main window title
    TabsTitle = "My UI",             -- title on the tabs window (defaults to Title)
    TitleImage = "rbxassetid://0",   -- image instead of a text title (optional)
    Size = UDim2.fromOffset(760, 480),
    ToggleKey = Enum.KeyCode.RightShift,
    Version = "v1.0.0",              -- subtitle under the title
    LoadingColor = Color3.fromRGB(30, 30, 33), -- gray used by the load animation

    ConfigurationSaving = {
        Enabled = true,
        FolderName = "MyUI",
        FileName = "config",
    },

    BuiltinTools = true,             -- Players / Universal / Keybinds / Free Draw
})
```

> Returns `nil` if creation was cancelled (e.g. the key system was closed).

---

## ◈ Key system

```lua
wmnr:CreateWindow({
    KeySystem = {
        Enabled = true,              -- false = skip
        Title = "My UI",
        SubTitle = "access required",
        Note = "Join the Discord and grab a key.",
        Key = "1234-ABCD",           -- or Keys = {"K1", "K2"}
        -- CheckKey = function(k) return k:sub(1, 4) == "PRE" end,
        Link = "https://your-link.com/getkey",     -- "Get Key" button (copies)
        Links = {
            {Text = "Discord", Url = "https://discord.gg/yourserver"},
        },
        Placeholder = "XXXX-XXXX",
        SaveKey = true,              -- persists to wmnr/key.txt
        OnVerify = function(key) print("verified:", key) end,
    },
    -- ...
})
```

Blocks until a valid key is entered.

---

## ◈ Tabs

```lua
local Tab = Window:AddTab("Main")

local Left  = Tab:AddLeftGroupbox("Combat")   -- internal style (Add*)
local Right = Tab:AddRightGroupbox("Visuals")
```

| Style | Called on | Registers flags |
|---|---|---|
| `Tab:CreateToggle(...)` | Tab, lands in the latest `Tab:CreateSection(...)` | yes |
| `gb:AddToggle(...)` | any groupbox | no |

---

## ◈ Elements

Every element accepts a `Callback` and a `Dependency`.

### ▪ Toggle

```lua
Tab:CreateToggle({
    Name = "Auto Farm",
    Flag = "auto_farm",
    CurrentValue = false,
    Callback = function(v) end,
})

wmnr.Flags.auto_farm:Set(true)     -- set programmatically
```

### ▪ Slider

```lua
Tab:CreateSlider({
    Name = "WalkSpeed",
    Flag = "walkspeed",
    Range = {16, 500},
    Increment = 1,
    CurrentValue = 16,
    Suffix = "ws",
    Callback = function(v) end,
})
```

### ▪ Dropdown

```lua
Tab:CreateDropdown({
    Name = "Target Part",
    Flag = "target_part",
    Options = {"Head", "Torso", "Random"},
    CurrentOption = {"Head"},      -- always a table
    Callback = function(list) end,

    -- multi-select: MultipleOptions = true
})
```

### ▪ Keybind

```lua
Tab:CreateKeybind({
    Name = "Toggle Fly",
    Flag = "fly_key",
    CurrentKeybind = "F",
    Callback = function(keyName) end,
})
```

> Accepts any keyboard key, or **Mouse Button 2 / 3** (shown as `MB2` / `MB3`). Backspace clears, Esc cancels.

### ▪ Color picker

```lua
Tab:CreateColorPicker({
    Name = "ESP Color",
    Flag = "esp_color",
    Color = Color3.fromRGB(236, 90, 165),
    Callback = function(color) end,
})
```

### ▪ Input

```lua
Tab:CreateInput({
    Name = "Webhook URL",
    Flag = "webhook",
    PlaceholderText = "https://...",
    RemoveTextAfterFocusLost = false,
    Callback = function(text) end,
})
```

### ▪ Misc

```lua
Tab:CreateButton({Name = "Rejoin", Callback = function() end})
Tab:CreateLabel("Some info text")                    -- returns :Set(text)
Tab:CreateParagraph({Title = "Note", Content = "..."})
Tab:CreateDivider()
Tab:CreateSection("New Section")
```

### ▪ Internal style

Same elements, called on a groupbox:

```lua
local gb = Tab:AddLeftGroupbox("My Tool")

gb:AddSection("Header Text")
gb:AddLabel("A wrapped label")
gb:AddDivider()
gb:AddParagraph("Title", "Content")

local t = gb:AddToggle("my_toggle", {
    Text = "Enable",
    Default = false,
    Callback = function(v) end,
})

gb:AddSlider("my_slider", {
    Text = "Amount", Min = 0, Max = 100, Default = 50,
    Increment = 1,          -- or Rounding = decimals
    Suffix = "%",
})

gb:AddButton("Do Thing", function() end)

gb:AddInput("my_input", {
    Text = "Label",         -- omit for a compact row
    Placeholder = "type here...",
})

gb:AddKeybind("my_key", {Text = "Keybind", Default = Enum.KeyCode.B})

gb:AddColorPicker("my_color", {Text = "Color", Default = Color3.fromRGB(255, 255, 255)})

gb:AddDropdown("my_dd", {
    Text = "Pick",
    Values = {"One", "Two"},
    Default = "One",        -- value or index number
    Multi = false,
})
```

Returned objects expose `:SetValue(v, silent)`. Dropdowns also `:SetValues(list)`, keybinds `:SetKey(enum)` and `:OnChanged(fn)`.

---

## ◈ Dependencies

An element with `Dependency` stays hidden until all dependencies are active (toggle on, dropdown non-empty, keybind assigned). Pass an element object, an id/flag string, or a list:

```lua
local Master = Tab:CreateToggle({Name = "Enable ESP", Flag = "esp"})

Tab:CreateSlider({
    Name = "Transparency",
    Range = {0, 100},
    Dependency = Master,           -- object
})

gb:AddToggle("esp_chams", {
    Text = "Chams",
    Dependency = "esp",            -- id / flag string
})

gb:AddToggle("esp_xray", {
    Text = "X-Ray",
    Dependency = {"esp", Master},  -- list
})
```

Re-evaluates live, supports chains.

---

## ◈ Watermark

```lua
local wm = Window:AddWatermark({
    Title = "My UI",
    Icon = "rbxassetid://0",       -- image id, or {"action", "settings"} for a Material icon
    Items = {"fps", "ping", "static text"},
    Corner = "TopLeft",            -- TopLeft / TopRight / BottomLeft / BottomRight
})

wm:SetTitle("new title")
wm:SetIcon({"social", "people"})
wm:SetItems({"fps"})
wm:SetCorner("BottomRight")
wm:SetVisible(false)
wm:Destroy()
```

Draggable anywhere on screen; FPS/ping update twice a second.

---

## ◈ Notifications

```lua
wmnr:Notify({
    Title = "Copied!",
    Content = "Job ID on your clipboard.",
    Duration = 4,
    Type = "info",                 -- info / success / warning / error
    Force = false,                 -- true = ignores mute
})

wmnr:Notify("quick text"):Dismiss()
```

---

## ◈ Themes

```lua
wmnr:RegisterTheme("Ocean", {
    Window       = Color3.fromRGB(15, 20, 26),
    Panel        = Color3.fromRGB(20, 27, 34),
    Border       = Color3.fromRGB(45, 60, 74),
    Accent       = Color3.fromRGB(90, 170, 255),
    AccentBright = Color3.fromRGB(180, 220, 255),
    Text         = Color3.fromRGB(220, 232, 240),
    Sub          = Color3.fromRGB(160, 180, 196),
    Dim          = Color3.fromRGB(110, 130, 146),
    Danger       = Color3.fromRGB(255, 95, 110),
    Dust         = Color3.fromRGB(220, 240, 255),
    ElementCard  = Color3.fromRGB(24, 32, 40),
    Font         = Enum.Font.Code,
})

wmnr:ApplyTheme("Ocean")            -- repaints live, remembered across launches
wmnr:SaveTheme("MyTheme")           -- writes wmnr/themes/MyTheme.json
wmnr:ApplyTheme({Accent = ...})     -- raw table also works
wmnr:GetThemes()                    -- list of theme names
wmnr:GetTheme()                     -- copy of the current palette
wmnr.Theme.Accent = ...             -- direct tweak before CreateWindow
```

Any subset of keys works; missing keys keep their current color.

---

## ◈ Settings

```lua
wmnr.Settings.PrivateMode    -- hides your avatar, ID, @username, profile link
wmnr.Settings.FullPrivacy    -- also hides your display name
wmnr.Settings.DragSmooth     -- 0-100, window drag easing
wmnr.Settings.ElementCards   -- background cards behind elements
wmnr.Settings.LoadingColor   -- load animation gray
wmnr.Settings.MuteNotifications
wmnr.Settings.NoCursorGlow
wmnr.Settings.NoPopupShadow

wmnr:SetSetting("DragSmooth", 40)   -- applies live + persists

local off = wmnr:OnSetting(function(name, value) end)
off()                               -- remove the hook
```

---

## ◈ Config saving

```lua
Window:SaveConfiguration()          -- returns true on success
Window:LoadConfiguration()
wmnr:LoadConfiguration()            -- acts on the current window
```

With `ConfigurationSaving.Enabled`, changes auto-save ~0.6s after the last change.

---

## ◈ Custom tools

```lua
Window:AddTool({
    Id = "mytool",
    Name = "My Tool",
    Icon = {"action", "build"},    -- Material icon {category, name}
    Letter = "M",                  -- fallback letter
    Size = UDim2.fromOffset(300, 360),
    Build = function(toolWindow)
        local gb = toolWindow:AddGroupbox("Content")
        gb:AddToggle("tool_toggle", {Text = "Enable"})
    end,
})

Window:OpenTool("mytool")
```

Tool windows drag by their header and block click-through.

### Links tool

The dock always contains a locked **Links** tool pinned above every other tool — it cannot be hidden or removed. It always includes the wmnr GitHub link; add your own links via the window config:

```lua
wmnr:CreateWindow({
    Links = {
        {Text = "Discord", Url = "https://discord.gg/yourserver"},
        {Text = "Website", Url = "https://your-site.com", Icon = {"content", "language"}},
        -- Icon accepts: "github" (brand icon), a Material {"category","name"} pair,
        -- or a direct image id "rbxassetid://..."
    },
    -- ...
})
```

Clicking a link copies its URL to the clipboard.

---

## ◈ Window API

| Call | Effect |
|---|---|
| `Window:Toggle()` | show/hide the menu |
| `Window:SetTabsOpen(bool)` / `Window:SetDockOpen(bool)` | expand/collapse the sides |
| `Window:Unload(immediate?, keepFiles?)` | clean up everything |
| `Window:Destroy()` | instant unload |
| `Window:Notify(cfg)` | notification |
| `Window:AddTab(name)` / `Window:CreateTab(name)` | new tab |
| `Window:AddTool(def)` / `Window:OpenTool(id)` | dock tools |
| `Window:AddWatermark(cfg)` | watermark |
| `Window:Calibrate()` / `Window:ResetCalibration()` | cursor calibration |
| `Window:SaveConfiguration()` / `Window:LoadConfiguration()` | config file |

Top-level: `wmnr:CreateWindow`, `wmnr:Notify`, `wmnr:Destroy`, `wmnr:LoadConfiguration`, the theme manager, and the settings functions.

---

## ◈ Full example

```lua
local wmnr = loadstring(game:HttpGet("https://raw.githubusercontent.com/Ikonnns/WMNRLibrary/main/wmnr.lua"))()

wmnr:RegisterTheme("Mint", {
    Accent       = Color3.fromRGB(120, 220, 180),
    AccentBright = Color3.fromRGB(190, 255, 230),
    ElementCard  = Color3.fromRGB(30, 38, 34),
})

local Window = wmnr:CreateWindow({
    Title = "Demo",
    Size = UDim2.fromOffset(760, 480),
    ToggleKey = Enum.KeyCode.RightShift,
    ConfigurationSaving = {Enabled = true, FolderName = "Demo", FileName = "config"},
})

wmnr:ApplyTheme("Mint")
Window:AddWatermark({Title = "Demo", Corner = "TopLeft", Items = {"fps", "ping"}})

local Main = Window:AddTab("Main")
local Farm = Main:AddLeftGroupbox("Farming")
local Misc = Main:AddRightGroupbox("Misc")

local Enabled = Farm:AddToggle("enabled", {
    Text = "Enable Auto Farm",
    Callback = function(v)
        wmnr:Notify({Title = "Auto Farm", Content = v and "started" or "stopped"})
    end,
})

Farm:AddSlider("delay", {
    Text = "Loop Delay", Min = 0.1, Max = 5, Default = 1,
    Increment = 0.1, Suffix = "s",
    Dependency = Enabled,
})

Farm:AddDropdown("target", {
    Text = "Target", Values = {"NPC", "Boss", "Chest"}, Default = "NPC",
    Dependency = Enabled,
})

Misc:AddKeybind("panic", {
    Text = "Panic Key", Default = Enum.KeyCode.K,
    Callback = function()
        wmnr.Flags.enabled:Set(false)
    end,
})

Misc:AddColorPicker("hudcolor", {Text = "HUD Color"})
Misc:AddButton("Copy Job ID", function()
    wmnr:Notify({Title = "Job ID", Content = game.JobId, Type = "success"})
end)
```

---

## ◈ Notes

- All data lives under the `wmnr/` folder.
- Unload or re-execution removes every GUI, connection, and hook.

---

## ◈ Community

<div align="center">

<br>

[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/brhBRUHqdw)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ikonnns/WMNRLibrary)

<br>

Updates, support and previews — come say hi.

</div>

<div align="center">

**wmnr** · MIT License · made by Ikonnns

</div>
