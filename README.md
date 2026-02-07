-- RAYNIBRAYY HUB | FISH IT
-- FAST LOAD | LAZY FEATURE

if not game:IsLoaded() then game.Loaded:Wait() end

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Player = Players.LocalPlayer

-- Anti double execute
if getgenv().RaynibrayyLoaded then return end
getgenv().RaynibrayyLoaded = true

-- ===== NOTIF (NON-BLOCKING) =====
task.spawn(function()
    pcall(function()
        game.StarterGui:SetCore("SendNotification", {
            Title = "Raynibrayy Hub",
            Text = "Loaded Fast ⚡",
            Duration = 3
        })
    end)
end)

-- ===== UI (LOAD DULUAN) =====
local gui = Instance.new("ScreenGui")
gui.Name = "RaynibrayyHubUI"
gui.ResetOnSpawn = false
gui.Parent = Player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 280, 0, 170)
frame.Position = UDim2.new(0.5, -140, 0.5, -85)
frame.BackgroundColor3 = Color3.fromRGB(24,24,24)
frame.BorderSizePixel = 0
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0,38)
title.BackgroundTransparency = 1
title.Text = "🎣 RAYNIBRAYY HUB"
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.TextColor3 = Color3.new(1,1,1)

local toggle = Instance.new("TextButton", frame)
toggle.Position = UDim2.new(0.1,0,0,55)
toggle.Size = UDim2.new(0.8,0,0,40)
toggle.Text = "AUTO FISH : OFF"
toggle.Font = Enum.Font.GothamBold
toggle.TextSize = 14
toggle.BackgroundColor3 = Color3.fromRGB(60,60,60)
toggle.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", toggle).CornerRadius = UDim.new(0,8)

local close = Instance.new("TextButton", frame)
close.Position = UDim2.new(0.25,0,0,110)
close.Size = UDim2.new(0.5,0,0,34)
close.Text = "CLOSE"
close.Font = Enum.Font.GothamBold
close.TextSize = 14
close.BackgroundColor3 = Color3.fromRGB(170,50,50)
close.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", close).CornerRadius = UDim.new(0,8)

-- ===== LAZY FEATURE: AUTO FISH =====
local auto = false
local conn

local function startAuto()
    if conn then conn:Disconnect() end
    conn = RunService.Heartbeat:Connect(function()
        pcall(function() mouse1click() end)
        task.wait(0.35) -- delay aman
    end)
end

local function stopAuto()
    if conn then conn:Disconnect(); conn=nil end
end

toggle.MouseButton1Click:Connect(function()
    auto = not auto
    if auto then
        toggle.Text = "AUTO FISH : ON"
        toggle.BackgroundColor3 = Color3.fromRGB(70,120,70)
        startAuto()
    else
        toggle.Text = "AUTO FISH : OFF"
        toggle.BackgroundColor3 = Color3.fromRGB(60,60,60)
        stopAuto()
    end
end)

close.MouseButton1Click:Connect(function()
    stopAuto()
    gui:Destroy()
end)

print("RAYNIBRAYY HUB | FAST LOAD READY")
