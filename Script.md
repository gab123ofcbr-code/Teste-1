-- ===================== SERVIÇOS =====================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer

-- ===================== GUI =====================
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")
gui.ResetOnSpawn = false

-- ===================== BOTÃO FLUTUANTE (ABRIR UI) =====================
local floatBtn = Instance.new("TextButton", gui)
floatBtn.Size = UDim2.new(0,60,0,60)
floatBtn.Position = UDim2.new(0,20,0.5,-30)
floatBtn.Text = "≡"
floatBtn.TextSize = 28
floatBtn.Font = Enum.Font.GothamBold
floatBtn.TextColor3 = Color3.new(1,1,1)
floatBtn.BackgroundColor3 = Color3.fromRGB(80,80,80)
floatBtn.Active = true
floatBtn.Draggable = true
Instance.new("UICorner", floatBtn).CornerRadius = UDim.new(1,0)

-- ===================== BOTÃO FLUTUANTE DE TP =====================
local tpFloat = Instance.new("TextButton", gui)
tpFloat.Size = UDim2.new(0,60,0,60)
tpFloat.Position = UDim2.new(1,-80,0.5,-30)
tpFloat.Text = "TP"
tpFloat.TextSize = 18
tpFloat.Font = Enum.Font.GothamBold
tpFloat.TextColor3 = Color3.new(1,1,1)
tpFloat.BackgroundColor3 = Color3.fromRGB(40,120,200)
tpFloat.Active = true
tpFloat.Draggable = true
Instance.new("UICorner", tpFloat).CornerRadius = UDim.new(1,0)

tpFloat.MouseButton1Click:Connect(function()
	local c = player.Character
	if c and c:FindFirstChild("HumanoidRootPart") then
		c.HumanoidRootPart.CFrame = CFrame.new(163,34,134)
	end
end)

-- ===================== JANELA PRINCIPAL =====================
local main = Instance.new("Frame", gui)
main.Size = UDim2.fromScale(0.55,0.55)
main.Position = UDim2.fromScale(0.22,0.2)
main.BackgroundColor3 = Color3.fromRGB(25,25,25)
main.BackgroundTransparency = 0.15
main.Visible = true
main.Active = true
main.Draggable = true
Instance.new("UICorner", main).CornerRadius = UDim.new(0,16)

floatBtn.MouseButton1Click:Connect(function()
	main.Visible = not main.Visible
end)

-- ===================== TOPO =====================
local top = Instance.new("TextLabel", main)
top.Size = UDim2.new(1,0,0,40)
top.Text = "Script Hub"
top.Font = Enum.Font.GothamBold
top.TextSize = 16
top.TextColor3 = Color3.new(1,1,1)
top.BackgroundColor3 = Color3.fromRGB(35,35,35)

-- ===================== ABAS =====================
local tabs = Instance.new("Frame", main)
tabs.Position = UDim2.new(0,0,0,40)
tabs.Size = UDim2.new(1,0,0,40)
tabs.BackgroundTransparency = 1

local pages = Instance.new("Folder", main)

local function createTab(name, x)
	local btn = Instance.new("TextButton", tabs)
	btn.Size = UDim2.new(0,120,1,0)
	btn.Position = UDim2.new(0,x,0,0)
	btn.Text = name
	btn.BackgroundColor3 = Color3.fromRGB(45,45,45)
	btn.TextColor3 = Color3.new(1,1,1)
	btn.Font = Enum.Font.Gotham

	local page = Instance.new("ScrollingFrame", pages)
	page.Position = UDim2.new(0,0,0,80)
	page.Size = UDim2.new(1,0,1,-80)
	page.AutomaticCanvasSize = Enum.AutomaticSize.Y
	page.CanvasSize = UDim2.new()
	page.ScrollBarImageTransparency = 0.3
	page.Visible = false
	page.BackgroundTransparency = 1

	local layout = Instance.new("UIListLayout", page)
	layout.Padding = UDim.new(0,10)

	btn.MouseButton1Click:Connect(function()
		for _,p in pairs(pages:GetChildren()) do p.Visible = false end
		page.Visible = true
	end)

	return page
end

local MainTab = createTab("Main",0)
local ConfigTab = createTab("Config",120)
MainTab.Visible = true

-- ===================== BOTÃO PADRÃO =====================
local function mkBtn(parent,text)
	local b = Instance.new("TextButton", parent)
	b.Size = UDim2.new(0.9,0,0,40)
	b.Text = text
	b.Font = Enum.Font.GothamBold
	b.TextSize = 14
	b.TextColor3 = Color3.new(1,1,1)
	b.BackgroundColor3 = Color3.fromRGB(60,60,60)
	Instance.new("UICorner", b).CornerRadius = UDim.new(0,12)
	return b
end

-- ===================== FUNÇÕES =====================
-- TP (UI)
mkBtn(MainTab,"TP").MouseButton1Click:Connect(function()
	local c = player.Character
	if c and c:FindFirstChild("HumanoidRootPart") then
		c.HumanoidRootPart.CFrame = CFrame.new(163,34,134)
	end
end)

-- BRING
local Bring = false
local bringBtn = mkBtn(MainTab,"Bring")
bringBtn.MouseButton1Click:Connect(function()
	Bring = not Bring
	bringBtn.Text = Bring and "Bring: ON" or "Bring"
end)

-- AIMBOT (Bot Pro)
local Aim = false
local aimBtn = mkBtn(MainTab,"Bot Pro")
aimBtn.MouseButton1Click:Connect(function()
	Aim = not Aim
	aimBtn.Text = Aim and "Bot Pro: ON" or "Bot Pro"
end)

-- HITBOX
local Hitbox = false
local HITBOX_HRP = Vector3.new(10,10,10)
local HITBOX_HEAD = Vector3.new(6,6,6)

local hitBtn = mkBtn(MainTab,"Hitbox ☠️")
hitBtn.MouseButton1Click:Connect(function()
	Hitbox = not Hitbox
	hitBtn.Text = Hitbox and "Hitbox ☠️: ON" or "Hitbox ☠️"
end)

-- ===================== LOOP PRINCIPAL =====================
RunService.RenderStepped:Connect(function()
	local char = player.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	if not hrp then return end

	-- player mais próximo
	local closest, dist = nil, math.huge
	for _,plr in pairs(Players:GetPlayers()) do
		if plr ~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			local d = (plr.Character.HumanoidRootPart.Position - hrp.Position).Magnitude
			if d < dist then
				dist = d
				closest = plr
			end
		end
	end

	if closest and closest.Character then
		local targetHRP = closest.Character:FindFirstChild("HumanoidRootPart")

		-- BRING (DISTÂNCIA 4.5)
		if Bring and targetHRP then
			local distance = 4.5
			local cf = targetHRP.CFrame * CFrame.new(0,0,distance)
			hrp.CFrame = CFrame.new(cf.Position, targetHRP.Position)
		end

		-- AIMBOT (sem puxar câmera)
		if Aim and targetHRP then
			hrp.CFrame = CFrame.new(
				hrp.Position,
				Vector3.new(targetHRP.Position.X, hrp.Position.Y, targetHRP.Position.Z)
			)
		end
	end

	-- HITBOX
	if Hitbox then
		for _,plr in pairs(Players:GetPlayers()) do
			if plr ~= player and plr.Character then
				local c = plr.Character
				local hrp2 = c:FindFirstChild("HumanoidRootPart")
				local head = c:FindFirstChild("Head")

				if hrp2 then
					hrp2.Size = HITBOX_HRP
					hrp2.CanCollide = false
					hrp2.Transparency = 0.5
				end
				if head then
					head.Size = HITBOX_HEAD
					head.CanCollide = false
					head.Transparency = 0.5
				end
			end
		end
	end
end)

-- ===================== CONFIG: TRANSPARÊNCIA (CAMUFLADO) =====================
local sliderBg = Instance.new("Frame", ConfigTab)
sliderBg.Size = UDim2.new(0.9,0,0,16)
sliderBg.BackgroundColor3 = Color3.fromRGB(60,60,60)
Instance.new("UICorner", sliderBg).CornerRadius = UDim.new(1,0)

local sliderFill = Instance.new("Frame", sliderBg)
sliderFill.Size = UDim2.new(0.2,0,1,0)
sliderFill.BackgroundColor3 = Color3.fromRGB(120,120,120)
Instance.new("UICorner", sliderFill).CornerRadius = UDim.new(1,0)

local knob = Instance.new("Frame", sliderBg)
knob.Size = UDim2.new(0,22,0,22)
knob.Position = UDim2.new(0.2,-11,0.5,-11)
knob.BackgroundColor3 = Color3.fromRGB(200,200,200)
Instance.new("UICorner", knob).CornerRadius = UDim.new(1,0)

local dragging = false
local MIN_T, MAX_T = 0.1, 0.9

knob.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		dragging = true
	end
end)

UIS.InputEnded:Connect(function()
	dragging = false
end)

UIS.InputChanged:Connect(function(i)
	if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
		local rel = math.clamp(
			(i.Position.X - sliderBg.AbsolutePosition.X) / sliderBg.AbsoluteSize.X,
			0,1
		)
		sliderFill.Size = UDim2.new(rel,0,1,0)
		knob.Position = UDim2.new(rel,-11,0.5,-11)
		main.BackgroundTransparency = MIN_T + (MAX_T - MIN_T) * rel
	end
end)
