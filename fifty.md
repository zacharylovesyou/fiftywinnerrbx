--[[ 
    fiftywinners script
    Description: Player Tracking / Bounding Box Admin Tool
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

-- Configuration
local isTracking = false
local trackedPlayers = {} -- Stores the Highlight objects

-- 1. Create the GUI Window
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "FiftyWinnersAdminUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true -- Ensures UI covers the whole screen
screenGui.Parent = PlayerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 250, 0, 180)
mainFrame.Position = UDim2.new(0.5, -125, 0.4, -90)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainFrame.BorderSizePixel = 2
mainFrame.BorderColor3 = Color3.fromRGB(85, 170, 255) -- Professional Blue
mainFrame.Parent = screenGui

-- Branding: fiftywinners script
local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, 0, 0, 35)
titleLabel.Text = "FIFTYWINNERS SCRIPT"
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 16
titleLabel.TextColor3 = Color3.new(1, 1, 1)
titleLabel.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
titleLabel.Parent = mainFrame

local closeButton = Instance.new("TextButton")
closeButton.Name = "CloseButton"
closeButton.Size = UDim2.new(0, 30, 0, 30)
closeButton.Position = UDim2.new(1, -35, 0, 2)
closeButton.Text = "X"
closeButton.TextColor3 = Color3.new(1, 1, 1)
closeButton.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
closeButton.Parent = mainFrame

local toggleButton = Instance.new("TextButton")
toggleButton.Name = "ESP_Toggle"
toggleButton.Size = UDim2.new(0.8, 0, 0, 45)
toggleButton.Position = UDim2.new(0.1, 0, 0.4, 0)
toggleButton.Text = "ENABLE TRACKING"
toggleButton.Font = Enum.Font.GothamSemibold
toggleButton.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
toggleButton.TextColor3 = Color3.new(1, 1, 1)
toggleButton.Parent = mainFrame

local infoLabel = Instance.new("TextLabel")
infoLabel.Size = UDim2.new(1, 0, 0, 20)
infoLabel.Position = UDim2.new(0, 0, 0.8, 0)
infoLabel.Text = "Press 'K' to Toggle Menu"
infoLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
infoLabel.BackgroundTransparency = 1
infoLabel.TextSize = 12
infoLabel.Parent = mainFrame

-- 2. Tracking Logic (Bounding Boxes)
local function applyESP(player)
    if player == LocalPlayer then return end

    local function addHighlight(character)
        if not character then return end
        
        -- Use Highlight for modern bounding box effect
        local highlight = Instance.new("Highlight")
        highlight.Name = "FiftyWinnersESP"
        highlight.FillColor = Color3.new(1, 0.2, 0.2) -- Red fill
        highlight.FillTransparency = 0.6
        highlight.OutlineColor = Color3.new(1, 1, 1) -- White outline
        highlight.OutlineTransparency = 0
        highlight.Adornee = character
        highlight.Parent = screenGui
        
        trackedPlayers[player] = highlight
    end

    player.CharacterAdded:Connect(addHighlight)
    if player.Character then addHighlight(player.Character) end
end

local function removeESP()
    for _, obj in pairs(trackedPlayers) do
        obj:Destroy()
    end
    trackedPlayers = {}
end

-- 3. Interactivity
toggleButton.MouseButton1Click:Connect(function()
    isTracking = not isTracking
    if isTracking then
        toggleButton.Text = "DISABLE TRACKING"
        toggleButton.BackgroundColor3 = Color3.fromRGB(50, 180, 50)
        for _, player in pairs(Players:GetPlayers()) do
            applyESP(player)
        end
    else
        toggleButton.Text = "ENABLE TRACKING"
        toggleButton.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
        removeESP()
    end
end)

closeButton.MouseButton1Click:Connect(function()
    mainFrame.Visible = false
end)

-- Menu Toggle Keybind ('K')
UserInputService.InputBegan:Connect(function(input, processed)
    if not processed and input.KeyCode == Enum.KeyCode.K then
        mainFrame.Visible = not mainFrame.Visible
    end
end)

-- Handle players joining while ESP is on
Players.PlayerAdded:Connect(function(player)
    if isTracking then
        applyESP(player)
    end
end)

Players.PlayerRemoving:Connect(function(player)
    if trackedPlayers[player] then
        trackedPlayers[player]:Destroy()
        trackedPlayers[player] = nil
    end
end)