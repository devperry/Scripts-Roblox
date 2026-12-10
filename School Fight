
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()

local currentTarget = nil
local isLocked = false
local isEnabled = false
local attackLoop = nil

local function attackPlayer(humanoid)

    local args = {
    [1] = "Hit",
    [2] = humanoid,
    [3] = false
}
pcall(function()
game:GetService("ReplicatedStorage").Remotes.Events.Melee:FireServer(unpack(args))
end)
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ClickKillGUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

if game.CoreGui:FindFirstChild("ClickKillGUI") then
    game.CoreGui:FindFirstChild("ClickKillGUI"):Destroy()
end

ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 200, 0, 120)
MainFrame.Position = UDim2.new(0.5, -100, 0.3, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = MainFrame

local UIStroke = Instance.new("UIStroke")
UIStroke.Color = Color3.fromRGB(138, 43, 226)
UIStroke.Thickness = 2
UIStroke.Parent = MainFrame

local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 25)
TitleBar.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 8)
TitleCorner.Parent = TitleBar

local TitleFix = Instance.new("Frame")
TitleFix.Size = UDim2.new(1, 0, 0.5, 0)
TitleFix.Position = UDim2.new(0, 0, 0.5, 0)
TitleFix.BackgroundColor3 = Color3.fromRGB(138, 43, 226)
TitleFix.BorderSizePixel = 0
TitleFix.Parent = TitleBar

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, 0, 1, 0)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "Click Kill (By PelusaDark)"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 14
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.Parent = TitleBar

local TargetLabel = Instance.new("TextLabel")
TargetLabel.Name = "TargetLabel"
TargetLabel.Size = UDim2.new(1, -20, 0, 25)
TargetLabel.Position = UDim2.new(0, 10, 0, 35)
TargetLabel.BackgroundTransparency = 1
TargetLabel.Text = "Target: null"
TargetLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
TargetLabel.TextSize = 12
TargetLabel.Font = Enum.Font.Gotham
TargetLabel.TextXAlignment = Enum.TextXAlignment.Left
TargetLabel.TextTruncate = Enum.TextTruncate.AtEnd
TargetLabel.Parent = MainFrame

local ButtonContainer = Instance.new("Frame")
ButtonContainer.Size = UDim2.new(1, -20, 0, 35)
ButtonContainer.Position = UDim2.new(0, 10, 0, 65)
ButtonContainer.BackgroundTransparency = 1
ButtonContainer.Parent = MainFrame

local LockButton = Instance.new("TextButton")
LockButton.Name = "LockButton"
LockButton.Size = UDim2.new(0.48, 0, 1, 0)
LockButton.Position = UDim2.new(0, 0, 0, 0)
LockButton.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
LockButton.Text = "🔓 Unlock"
LockButton.TextColor3 = Color3.fromRGB(255, 255, 255)
LockButton.TextSize = 11
LockButton.Font = Enum.Font.GothamSemibold
LockButton.Parent = ButtonContainer

local LockCorner = Instance.new("UICorner")
LockCorner.CornerRadius = UDim.new(0, 6)
LockCorner.Parent = LockButton

local ToggleButton = Instance.new("TextButton")
ToggleButton.Name = "ToggleButton"
ToggleButton.Size = UDim2.new(0.48, 0, 1, 0)
ToggleButton.Position = UDim2.new(0.52, 0, 0, 0)
ToggleButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
ToggleButton.Text = "❌ OFF"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 11
ToggleButton.Font = Enum.Font.GothamSemibold
ToggleButton.Parent = ButtonContainer

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 6)
ToggleCorner.Parent = ToggleButton


local dragging = false
local dragStart = nil
local startPos = nil

TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
    end
end)

TitleBar.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(
            startPos.X.Scale, 
            startPos.X.Offset + delta.X,
            startPos.Y.Scale, 
            startPos.Y.Offset + delta.Y
        )
    end
end)

local function updateTargetDisplay()
    if currentTarget and currentTarget.Parent then
        local lockIcon = isLocked and "🔒 " or ""
        TargetLabel.Text = "Target: " .. lockIcon .. currentTarget.Name
        TargetLabel.TextColor3 = isLocked and Color3.fromRGB(255, 200, 100) or Color3.fromRGB(100, 255, 100)
    else
        TargetLabel.Text = "Target: null"
        TargetLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        currentTarget = nil
    end
end

local function setTarget(player)
    if isLocked then return end
    if player and player ~= LocalPlayer then
        currentTarget = player
        updateTargetDisplay()
    end
end

local function toggleLock()
    isLocked = not isLocked
    if isLocked then
        LockButton.Text = "🔒 Locked"
        LockButton.BackgroundColor3 = Color3.fromRGB(255, 150, 50)
    else
        LockButton.Text = "🔓 Unlock"
        LockButton.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    end
    updateTargetDisplay()
end

local function startAttackLoop()
    if attackLoop then return end
    
    attackLoop = RunService.Heartbeat:Connect(function()
        if isEnabled and currentTarget then
            local character = currentTarget.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid and humanoid.Health > 0 then
                    attackPlayer(humanoid)
                else
                    -- Target muerto, desbloquear si no está lockeado
                    if not isLocked then
                        currentTarget = nil
                        updateTargetDisplay()
                    end
                end
            end
        end
    end)
end

local function stopAttackLoop()
    if attackLoop then
        attackLoop:Disconnect()
        attackLoop = nil
    end
end

local function toggleEnabled()
    isEnabled = not isEnabled
    if isEnabled then
        ToggleButton.Text = "✅ ON"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
        startAttackLoop()
    else
        ToggleButton.Text = "❌ OFF"
        ToggleButton.BackgroundColor3 = Color3.fromRGB(180, 50, 50)
        stopAttackLoop()
    end
end

Mouse.Button1Down:Connect(function()
    if not isEnabled then return end
    
    local target = Mouse.Target
    if target then
        local character = target:FindFirstAncestorOfClass("Model")
        if character then
            local player = Players:GetPlayerFromCharacter(character)
            if player and player ~= LocalPlayer then
                setTarget(player)
            end
        end
    end
end)

LockButton.MouseButton1Click:Connect(toggleLock)
ToggleButton.MouseButton1Click:Connect(toggleEnabled)

RunService.Heartbeat:Connect(function()
    if currentTarget then
        if not currentTarget.Parent or not currentTarget.Character then
            if not isLocked then
                currentTarget = nil
            end
            updateTargetDisplay()
        end
    end
end)


local function addHoverEffect(button, defaultColor)
    button.MouseEnter:Connect(function()
        button.BackgroundColor3 = Color3.new(
            math.min(defaultColor.R + 0.1, 1),
            math.min(defaultColor.G + 0.1, 1),
            math.min(defaultColor.B + 0.1, 1)
        )
    end)
    button.MouseLeave:Connect(function()
        if button.Name == "ToggleButton" then
            button.BackgroundColor3 = isEnabled and Color3.fromRGB(50, 180, 50) or Color3.fromRGB(180, 50, 50)
        elseif button.Name == "LockButton" then
            button.BackgroundColor3 = isLocked and Color3.fromRGB(255, 150, 50) or Color3.fromRGB(45, 45, 60)
        end
    end)
end
