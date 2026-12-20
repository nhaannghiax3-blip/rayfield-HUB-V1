# rayfield-HUB-V1
script blox fruit mobile premium 

-- IAX.ShOp | HUB PREMIUM V2
-- MOBILE HUB + ESP
-- Client-side visual ESP only
-- Server/API-dependent features are not included.

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local VIM = game:GetService("VirtualInputManager")
local CoreGui = game:GetService("CoreGui")

local Player = Players.LocalPlayer

local Rayfield = loadstring(game:HttpGet(
    "https://sirius.menu/rayfield"
))()

local Window = Rayfield:CreateWindow({
    Name = "IAX.ShOp HUB Premium V2",
    LoadingTitle = "IAX.ShOp",
    LoadingSubtitle = "Mobile Premium",
    ConfigurationSaving = {
        Enabled = false
    }
})

local MainTab = Window:CreateTab("Main", 4483362458)
local LevelTab = Window:CreateTab("Level", 4483362458)
local BossTab = Window:CreateTab("Boss", 4483362458)
local ChestTab = Window:CreateTab("Chest", 4483362458)
local FruitTab = Window:CreateTab("Fruit", 4483362458)
local SystemTab = Window:CreateTab("System", 4483362458)

-- CONFIG
local Config = {
    AutoClick = false,
    FlyFarm = false,
    NoClip = false,

    CenterCursor = true,
    ClickDelay = 0.15,
    Height = 15,

    EnemyESP = false,
    BossESP = false,
    ChestESP = false,
    FruitESP = false,

    FruitDistance = true,
    FruitPosition = true
}

-- GUI
local Gui = Instance.new("ScreenGui")
Gui.Name = "IAX_Mobile"
Gui.ResetOnSpawn = false
Gui.Parent = CoreGui

-- LOGO TOGGLE
local Logo = Instance.new("ImageButton")
Logo.Name = "IAXLogo"
Logo.Size = UDim2.new(0, 55, 0, 55)
Logo.Position = UDim2.new(0, 15, 0.4, 0)
Logo.BackgroundTransparency = 1
Logo.Image = "rbxassetid://100320246913834"
Logo.Parent = Gui
Logo.Active = true
Logo.Draggable = true

Logo.MouseButton1Click:Connect(function()
    Window:Toggle()
end)

-- CENTER CURSOR
local Cursor = Instance.new("Frame")
Cursor.Name = "CenterCursor"
Cursor.Size = UDim2.new(0, 8, 0, 8)
Cursor.Position = UDim2.new(0.5, -4, 0.5, -4)
Cursor.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
Cursor.BorderSizePixel = 0
Cursor.Parent = Gui

local CursorStroke = Instance.new("UIStroke")
CursorStroke.Color = Color3.fromRGB(0, 0, 0)
CursorStroke.Thickness = 1.5
CursorStroke.Parent = Cursor

-- TARGET
local function GetTarget()
    local Enemies = workspace:FindFirstChild("Enemies")
    if not Enemies then return nil end

    local Character = Player.Character
    local Root = Character and Character:FindFirstChild("HumanoidRootPart")
    if not Root then return nil end

    local Target = nil
    local Distance = math.huge

    for _, Enemy in ipairs(Enemies:GetChildren()) do
        local Humanoid = Enemy:FindFirstChildOfClass("Humanoid")
        local EnemyRoot = Enemy:FindFirstChild("HumanoidRootPart")

        if Humanoid and EnemyRoot and Humanoid.Health > 0 then
            local D = (Root.Position - EnemyRoot.Position).Magnitude

            if D < Distance then
                Distance = D
                Target = Enemy
            end
        end
    end

    return Target
end

-- CENTER AUTO CLICK
task.spawn(function()
    while task.wait(Config.ClickDelay) do
        if Config.AutoClick then
            pcall(function()
                VIM:SendMouseButtonEvent(
                    workspace.CurrentCamera.ViewportSize.X / 2,
                    workspace.CurrentCamera.ViewportSize.Y / 2,
                    0, true, game, 0
                )

                VIM:SendMouseButtonEvent(
                    workspace.CurrentCamera.ViewportSize.X / 2,
                    workspace.CurrentCamera.ViewportSize.Y / 2,
                    0, false, game, 0
                )
            end)
        end
    end
end)

-- FLY FARM (EXISTING FEATURE)
RunService.Heartbeat:Connect(function()
    if Config.FlyFarm then
        pcall(function()
            local Character = Player.Character
            local Root = Character and Character:FindFirstChild("HumanoidRootPart")
            local Target = GetTarget()

            if Root and Target then
                local EnemyRoot = Target:FindFirstChild("HumanoidRootPart")

                if EnemyRoot then
                    Root.CFrame = EnemyRoot.CFrame * CFrame.new(0, Config.Height, 0)
                end
            end
        end)
    end
end)

-- NO CLIP (EXISTING FEATURE)
RunService.Stepped:Connect(function()
    if Config.NoClip then
        pcall(function()
            local Character = Player.Character
            if Character then
                for _, Part in ipairs(Character:GetDescendants()) do
                    if Part:IsA("BasePart") then
                        Part.CanCollide = false
                    end
                end
            end
        end)
    end
end)

-- ESP FOLDER
local ESPFolder = Instance.new("Folder")
ESPFolder.Name = "IAX_ESP"
ESPFolder.Parent = Gui

local ESPObjects = {}

local FruitNames = {
    "Rocket", "Spin", "Chop", "Spring", "Bomb",
    "Smoke", "Spike", "Flame", "Falcon", "Ice",
    "Sand", "Dark", "Diamond", "Light", "Rubber",
    "Barrier", "Ghost", "Magma", "Quake", "Buddha",
    "Love", "Spider", "Sound", "Phoenix", "Portal",
    "Rumble", "Pain", "Blizzard", "Gravity", "Mammoth",
    "T-Rex", "Dough", "Shadow", "Venom", "Control",
    "Spirit", "Dragon", "Leopard", "Kitsune"
}

local function IsFruitName(Name)
    local Lower = string.lower(Name)

    if string.find(Lower, "fruit") then
        return true
    end

    for _, Fruit in ipairs(FruitNames) do
        if string.find(Lower, string.lower(Fruit), 1, true) then
            return true
        end
    end

    return false
end

local function GetRoot(Object)
    if Object:IsA("BasePart") then
        return Object
    end

    if Object:IsA("Tool") then
        return Object:FindFirstChild("Handle")
    end

    if Object:IsA("Model") then
        return Object.PrimaryPart
            or Object:FindFirstChild("HumanoidRootPart")
            or Object:FindFirstChildWhichIsA("BasePart", true)
    end

    return nil
end

local function GetCategory(Object)
    local Name = string.lower(Object.Name)

    if string.find(Name, "chest") or string.find(Name, "treasure") then
        return "CHEST"
    end

    if Object:IsA("Tool") and IsFruitName(Object.Name) then
        return "FRUIT"
    end

    if Object:IsA("Model") and IsFruitName(Object.Name) then
        return "FRUIT"
    end

    local Enemies = workspace:FindFirstChild("Enemies")

    if Enemies and Object:IsA("Model") and Object.Parent == Enemies then
        local Humanoid = Object:FindFirstChildOfClass("Humanoid")

        if Humanoid then
            if string.find(Name, "boss")
                or Humanoid.MaxHealth >= 5000 then
                return "BOSS"
            end

            return "ENEMY"
        end
    end

    return nil
end

local function IsEnabled(Category)
    if Category == "ENEMY" then
        return Config.EnemyESP
    elseif Category == "BOSS" then
        return Config.BossESP
    elseif Category == "CHEST" then
        return Config.ChestESP
    elseif Category == "FRUIT" then
        return Config.FruitESP
    end

    return false
end

local Colors = {
    ENEMY = Color3.fromRGB(255, 80, 80),
    BOSS = Color3.fromRGB(255, 0, 200),
    CHEST = Color3.fromRGB(255, 220, 0),
    FRUIT = Color3.fromRGB(0, 255, 120)
}

local function CreateESP(Object, Root, Category)
    local Billboard = Instance.new("BillboardGui")
    Billboard.Name = "IAX_" .. Category
    Billboard.Adornee = Root
    Billboard.Size = UDim2.new(0, 220, 0, 70)
    Billboard.StudsOffset = Vector3.new(0, 3, 0)
    Billboard.AlwaysOnTop = true
    Billboard.Parent = ESPFolder

    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, 0, 1, 0)
    Label.BackgroundTransparency = 1
    Label.TextColor3 = Colors[Category]
    Label.TextStrokeTransparency = 0
    Label.TextSize = 13
    Label.Font = Enum.Font.GothamBold
    Label.TextWrapped = true
    Label.Parent = Billboard

    ESPObjects[Object] = {
        Billboard = Billboard,
        Label = Label,
        Root = Root,
        Category = Category
    }
end

local function RemoveESP(Object)
    local Data = ESPObjects[Object]

    if Data then
        Data.Billboard:Destroy()
        ESPObjects[Object] = nil
    end
end

local function UpdateESP()
    local Character = Player.Character
    local PlayerRoot = Character and Character:FindFirstChild("HumanoidRootPart")

    if not PlayerRoot then return end

    for Object, Data in pairs(ESPObjects) do
        if not Object.Parent
            or not Data.Root
            or not Data.Root.Parent
            or not IsEnabled(Data.Category) then

            RemoveESP(Object)
        else
            local Distance = (PlayerRoot.Position - Data.Root.Position).Magnitude
            local Position = Data.Root.Position

            local Text = Data.Category .. " | " .. Object.Name

            if Data.Category == "FRUIT" then
                if Config.FruitDistance then
                    Text = Text .. "\nDistance: " .. math.floor(Distance) .. " m"
                end

                if Config.FruitPosition then
                    Text = Text .. string.format(
                        "\nX: %.1f | Y: %.1f | Z: %.1f",
                        Position.X, Position.Y, Position.Z
                    )
                end
            else
                Text = Text .. "\n" .. math.floor(Distance) .. " m"
            end

            Data.Label.Text = Text
        end
    end
end

local function ScanESP()
    for _, Object in ipairs(workspace:GetDescendants()) do
        if not ESPObjects[Object] then
            local Category = GetCategory(Object)

            if Category and IsEnabled(Category) then
                local Root = GetRoot(Object)

                if Root then
                    CreateESP(Object, Root, Category)
                end
            end
        end
    end

    UpdateESP()
end

task.spawn(function()
    while task.wait(1.2) do
        pcall(ScanESP)
    end
end)

-- MAIN MENU
MainTab:CreateSection("Main Features")

MainTab:CreateToggle({
    Name = "CENTER CURSOR",
    CurrentValue = true,
    Callback = function(Value)
        Cursor.Visible = Value
        Config.CenterCursor = Value
    end
})

MainTab:CreateToggle({
    Name = "AUTO CLICK CENTER",
    CurrentValue = false,
    Callback = function(Value)
        Config.AutoClick = Value
    end
})

MainTab:CreateSlider({
    Name = "CLICK SPEED",
    Range = {0.05, 1},
    Increment = 0.05,
    CurrentValue = 0.15,
    Callback = function(Value)
        Config.ClickDelay = Value
    end
})

MainTab:CreateToggle({
    Name = "FLY FARM",
    CurrentValue = false,
    Callback = function(Value)
        Config.FlyFarm = Value
    end
})

MainTab:CreateToggle({
    Name = "NO CLIP",
    CurrentValue = false,
    Callback = function(Value)
        Config.NoClip = Value
    end
})

MainTab:CreateSlider({
    Name = "FLY HEIGHT",
    Range = {5, 60},
    Increment = 1,
    CurrentValue = 15,
    Callback = function(Value)
        Config.Height = Value
    end
})

-- LEVEL ESP
LevelTab:CreateSection("Enemy ESP")

LevelTab:CreateToggle({
    Name = "ENEMY ESP",
    CurrentValue = false,
    Callback = function(Value)
        Config.EnemyESP = Value
    end
})

-- BOSS ESP
BossTab:CreateSection("Boss ESP")

BossTab:CreateToggle({
    Name = "BOSS ESP",
    CurrentValue = false,
    Callback = function(Value)
        Config.BossESP = Value
    end
})

-- CHEST ESP
ChestTab:CreateSection("Chest ESP")

ChestTab:CreateToggle({
    Name = "CHEST ESP",
    CurrentValue = false,
    Callback = function(Value)
        Config.ChestESP = Value
    end
})

-- FRUIT ESP
FruitTab:CreateSection("Fruit Information")

FruitTab:CreateToggle({
    Name = "FRUIT ESP",
    CurrentValue = false,
    Callback = function(Value)
        Config.FruitESP = Value
    end
})

FruitTab:CreateToggle({
    Name = "FRUIT DISTANCE",
    CurrentValue = true,
    Callback = function(Value)
        Config.FruitDistance = Value
    end
})

FruitTab:CreateToggle({
    Name = "FRUIT POSITION X/Y/Z",
    CurrentValue = true,
    Callback = function(Value)
        Config.FruitPosition = Value
    end
})

-- SYSTEM
SystemTab:CreateSection("System Control")

SystemTab:CreateButton({
    Name = "STOP ALL",
    Callback = function()
        Config.AutoClick = false
        Config.FlyFarm = false
        Config.NoClip = false

        Config.EnemyESP = false
        Config.BossESP = false
        Config.ChestESP = false
        Config.FruitESP = false

        for Object in pairs(ESPObjects) do
            RemoveESP(Object)
        end

        Rayfield:Notify({
            Title = "IAX.ShOp HUB",
            Content = "All features stopped",
            Duration = 3
        })
    end
})

Rayfield:Notify({
    Title = "IAX.ShOp HUB Premium V2",
    Content = "Mobile Hub Started!",
    Duration = 5
})
