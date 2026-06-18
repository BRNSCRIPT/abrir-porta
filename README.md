local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

local Remote = require(
    ReplicatedStorage:WaitForChild("Packages"):WaitForChild("Remotes")
).Event("OpenDoor")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")

local botao = Instance.new("TextButton")
botao.Parent = gui
botao.Size = UDim2.new(0, 200, 0, 60)
botao.Position = UDim2.new(0.5, -100, 0.8, 0)

botao.Text = "ABRIR PORTA"
botao.TextScaled = true

botao.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
botao.TextColor3 = Color3.new(1,1,1)

botao.MouseButton1Click:Connect(function()
    Remote:FireServer()
end)
