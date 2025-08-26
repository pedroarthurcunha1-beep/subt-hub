# subt-hub--// Subt Hub
-- LocalScript

-- Serviços
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoidRootPart = character:WaitForChild("HumanoidRootPart")

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "SubtHub"
screenGui.Parent = player:WaitForChild("PlayerGui")

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 200, 0, 100)
mainFrame.Position = UDim2.new(0.5, -100, 0.5, -50)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

local title = Instance.new("TextLabel")
title.Text = "Subt Hub"
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundColor3 = Color3.fromRGB(45, 45, 45)
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.SourceSansBold
title.TextSize = 20
title.Parent = mainFrame

local statusLabel = Instance.new("TextLabel")
statusLabel.Text = "Fly: OFF"
statusLabel.Size = UDim2.new(1, 0, 0, 70)
statusLabel.Position = UDim2.new(0, 0, 0, 30)
statusLabel.BackgroundTransparency = 1
statusLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
statusLabel.Font = Enum.Font.SourceSans
statusLabel.TextSize = 18
statusLabel.Parent = mainFrame

-- Variáveis do Fly
local flying = false
local flyTween = nil

-- Função para ativar/desativar fly
local function toggleFly()
	flying = not flying
	
	if flying then
		statusLabel.Text = "Fly: ON"
		-- Faz o personagem subir suavemente
		local goal = {CFrame = humanoidRootPart.CFrame * CFrame.new(0, 50, 0)}
		flyTween = TweenService:Create(humanoidRootPart, TweenInfo.new(3, Enum.EasingStyle.Sine, Enum.EasingDirection.Out), goal)
		flyTween:Play()
	else
		statusLabel.Text = "Fly: OFF"
		if flyTween then
			flyTween:Cancel()
		end
	end
end

-- Atalho do teclado (tecla M)
UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.M then
		toggleFly()
	end
end)
