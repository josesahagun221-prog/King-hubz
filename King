-- KingHub

local player = game.Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "KingHub"
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,220,0,160)
frame.Position = UDim2.new(0.4,0,0.3,0)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.Active = true
frame.Draggable = true
frame.Parent = gui

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,30)
title.Text = "KingHub"
title.BackgroundColor3 = Color3.fromRGB(20,20,20)
title.TextColor3 = Color3.new(1,1,1)
title.Parent = frame

local function crearBoton(texto,posY,func)
	local boton = Instance.new("TextButton")
	boton.Size = UDim2.new(1,0,0,35)
	boton.Position = UDim2.new(0,0,0,posY)
	boton.Text = texto
	boton.BackgroundColor3 = Color3.fromRGB(60,60,60)
	boton.TextColor3 = Color3.new(1,1,1)
	boton.Parent = frame
	
	boton.MouseButton1Click:Connect(func)
end

local function getHumanoid()
	local character = player.Character or player.CharacterAdded:Wait()
	return character:WaitForChild("Humanoid")
end

crearBoton("GodMode",35,function()
	local humanoid = getHumanoid()
	humanoid.MaxHealth = math.huge
	humanoid.Health = math.huge
end)

crearBoton("Speed",70,function()
	local humanoid = getHumanoid()
	humanoid.WalkSpeed = 80
end)

crearBoton("Super Jump",105,function()
	local humanoid = getHumanoid()
	humanoid.JumpPower = 120
end)
