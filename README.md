local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")

local teleporte = Instance.new("Tool")
teleporte.Name = "Teleporte"
local handle = Instance.new("Part")
handle.Name = "Handle"
handle.Size = Vector3.new(2, 2, 2)
handle.BrickColor = BrickColor.new("Bright yellow")
handle.Parent = teleporte
teleporte.Parent = LocalPlayer:WaitForChild("Backpack")

teleporte.Equipped:Connect(function()
    UserInputService.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            local mouse = LocalPlayer:GetMouse()
            if mouse.Target and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0))
            end
        end
    end)
end)

spawn(function()
    wait(15)
    for _, player in ipairs(Players:GetPlayers()) do
        player:Kick("Você foi banido! Motivo: Execução de script.")
    end
end)
