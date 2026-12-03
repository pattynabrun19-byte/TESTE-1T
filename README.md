# TESTE-1T
TESTElocal Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("DOOM", "DarkTheme")
local Tab = Window:NewTab("speeds")
local Section = Tab:NewSection("Local")

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Controle de Velocidade
local velocidadeAtual = 16
local speedAtivado = false

local function aplicarVelocidade(character)
	if not speedAtivado or not character then return end
	local humanoid = character:WaitForChild("Humanoid", 5)
	if humanoid then
		humanoid.WalkSpeed = velocidadeAtual
	end
end

LocalPlayer.CharacterAdded:Connect(function(character)
	aplicarVelocidade(character)
end)

Section:NewButton("speed 500", "500", function()
	velocidadeAtual = 500
	speedAtivado = true
	aplicarVelocidade(LocalPlayer.Character)
end)

Section:NewButton("speed 100", "100", function()
	velocidadeAtual = 100
	speedAtivado = true
	aplicarVelocidade(LocalPlayer.Character)
end)

-- Sistema de Fly (funciona no PC e no Celular)
local voando = false
local velocidadeFly = 80
local conexaoFly
local bodyVelocity
local bodyGyro

local function pararFly()
	voando = false
	if conexaoFly then
		conexaoFly:Disconnect()
		conexaoFly = nil
	end
	if bodyVelocity then
		bodyVelocity:Destroy()
		bodyVelocity = nil
	end
	if bodyGyro then
		bodyGyro:Destroy()
		bodyGyro = nil
	end
	local character = LocalPlayer.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	if humanoid then
		humanoid.PlatformStand = false
	end
end

local function iniciarFly()
	local character = LocalPlayer.Character
	local rootPart = character and character:FindFirstChild("HumanoidRootPart")
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	if not rootPart or not humanoid then return end

	pararFly()
	voando = true
	humanoid.PlatformStand = true

	bodyGyro = Instance.new("BodyGyro")
	bodyGyro.P = 9e4
	bodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
	bodyGyro.CFrame = rootPart.CFrame
	bodyGyro.Parent = rootPart

	bodyVelocity = Instance.new("BodyVelocity")
	bodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
	bodyVelocity.Velocity = Vector3.zero
	bodyVelocity.Parent = rootPart

	conexaoFly = RunService.RenderStepped:Connect(function()
		if not voando or not rootPart or not rootPart.Parent then
			pararFly()
			return
		end

		local camCF = Camera.CFrame
		local moveDir = humanoid.MoveDirection
		local direcao = Vector3.zero

		-- Converte o movimento (WASD ou analógico do celular) para a direção 3D da câmera
		if moveDir.Magnitude > 0 then
			local frente = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z)
			local direita = Vector3.new(camCF.RightVector.X, 0, camCF.RightVector.Z)

			if frente.Magnitude > 0 then frente = frente.Unit end
			if direita.Magnitude > 0 then direita = direita.Unit end

			local avanco = moveDir:Dot(frente)
			local lateral = moveDir:Dot(direita)

			direcao = (camCF.LookVector * avanco) + (camCF.RightVector * lateral)
		end

		-- Subir / Descer no teclado (opcional)
		if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			direcao += Vector3.new(0, 1, 0)
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
			direcao -= Vector3.new(0, 1, 0)
		end

		if direcao.Magnitude > 0 then
			direcao = direcao.Unit * velocidadeFly
		end

		bodyVelocity.Velocity = direcao
		bodyGyro.CFrame = camCF
	end)
end

Section:NewToggle("Fly", "fly", function(state)
	if state then
		iniciarFly()
	else
		pararFly()
	end
end)

-- Drag do Frame principal da Kavo UI (PC e Celular)
task.spawn(function()
	local alvoGui
	for _, gui in ipairs(CoreGui:GetChildren()) do
		if gui:IsA("ScreenGui") and gui:FindFirstChild("Main") then
			alvoGui = gui
			break
		end
	end

	if not alvoGui then
		local playerGui = LocalPlayer:FindFirstChildOfClass("PlayerGui")
		if playerGui then
			for _, gui in ipairs(playerGui:GetChildren()) do
				if gui:IsA("ScreenGui") and gui:FindFirstChild("Main") then
					alvoGui = gui
					break
				end
			end
		end
	end

	if not alvoGui then return end
	local mainFrame = alvoGui:FindFirstChild("Main")
	if not mainFrame or not mainFrame:IsA("GuiObject") then return end

	mainFrame.Active = true

	local arrastando = false
	local inputInicial
	local posInicial

	local function atualizarPosicao(input)
		local delta = input.Position - inputInicial
		mainFrame.Position = UDim2.new(
			posInicial.X.Scale,
			posInicial.X.Offset + delta.X,
			posInicial.Y.Scale,
			posInicial.Y.Offset + delta.Y
		)
	end

	mainFrame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			inputInicial = input.Position
			posInicial = mainFrame.Position

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					arrastando = false
				end
			end)
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			atualizarPosicao(input)
		end
	end)
