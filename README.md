
-- THANGHUB | BLOX FRUITS
-- UI VERSION 1.0

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "ThangHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.new(0, 280, 0, 300)
main.Position = UDim2.new(0.5, -140, 0.5, -150)
main.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = main

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 48)
title.BackgroundColor3 = Color3.fromRGB(35, 95, 190)
title.Text = "⚡ THANGHUB"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextSize = 23
title.Font = Enum.Font.GothamBold
title.Parent = main

local function createButton(name, y, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -24, 0, 42)
    button.Position = UDim2.new(0, 12, 0, y)
    button.BackgroundColor3 = Color3.fromRGB(38, 42, 55)
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 15
    button.Font = Enum.Font.GothamBold
    button.Text = name .. " : OFF"
    button.Parent = main

    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 8)
    c.Parent = button

    local enabled = false

    button.MouseButton1Click:Connect(function()
        enabled = not enabled
        button.Text = name .. (enabled and " : ON" or " : OFF")
        button.BackgroundColor3 = enabled
            and Color3.fromRGB(30, 125, 85)
            or Color3.fromRGB(38, 42, 55)

        callback(enabled)
    end)
end

createButton("Auto Chest", 65, function(enabled)
    print("Auto Chest:", enabled)
end)

createButton("Auto Farm", 115, function(enabled)
    print("Auto Farm:", enabled)
end)

createButton("Auto Beli", 165, function(enabled)
    print("Auto Beli:", enabled)
end)

createButton("Settings", 215, function(enabled)
    print("Settings:", enabled)
end)

local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, 0, 0, 25)
footer.Position = UDim2.new(0, 0, 1, -27)
footer.BackgroundTransparency = 1
footer.Text = "THANGDEPTRAI | VERSION 1.0"
footer.TextColor3 = Color3.fromRGB(130, 150, 180)
footer.TextSize = 10
footer.Font = Enum.Font.Gotham
footer.Parent = main
