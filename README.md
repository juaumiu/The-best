local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")

local Workspace = game:GetService("Workspace")

-- Nome da pasta ou tag onde estão os computadores
-- Você pode mudar conforme seu jogo (exemplo: "Computadores", "PCs", etc)
local COMPUTADOR_FOLDER_NAME = "Computadores"

-- Função para criar o highlight laranja
local function createHighlight(obj)
	if not obj:FindFirstChild("ESP_Highlight") then
		local highlight = Instance.new("Highlight")
		highlight.Name = "ESP_Highlight"
		highlight.FillColor = Color3.fromRGB(255, 120, 0) -- laranja forte
		highlight.OutlineColor = Color3.fromRGB(255, 180, 0)
		highlight.FillTransparency = 0.4
		highlight.Parent = obj
	end
end

-- Função para remover o highlight
local function removeHighlight(obj)
	if obj:FindFirstChild("ESP_Highlight") then
		obj.ESP_Highlight:Destroy()
	end
end

-- Função para criar o destaque visual
local function createHighlight(player)
	if player.Character and not player.Character:FindFirstChild("ESP_Highlight") then
		-- Cria o highlight vermelho
		local highlight = Instance.new("Highlight")
		highlight.Name = "ESP_Highlight"
		highlight.FillColor = Color3.fromRGB(255, 0, 0)
		highlight.OutlineColor = Color3.fromRGB(255, 0, 0)
		highlight.FillTransparency = 0.5
		highlight.Parent = player.Character
		
		-- Cria um BillboardGui com nome e distância
		local billboard = Instance.new("BillboardGui")
		billboard.Name = "ESP_NameTag"
		billboard.Size = UDim2.new(0, 200, 0, 50)
		billboard.StudsOffset = Vector3.new(0, 3, 0)
		billboard.AlwaysOnTop = true
		billboard.Parent = player.Character:FindFirstChild("Head") or player.Character:FindFirstChildWhichIsA("BasePart")

		local textLabel = Instance.new("TextLabel")
		textLabel.Size = UDim2.new(1, 0, 1, 0)
		textLabel.BackgroundTransparency = 1
		textLabel.TextColor3 = Color3.fromRGB(255, 0, 0)
		textLabel.TextStrokeTransparency = 0
		textLabel.TextScaled = true
		textLabel.Font = Enum.Font.SourceSansBold
		textLabel.Parent = billboard

		-- Atualiza o texto com nome e distância
		RunService.RenderStepped:Connect(function()
			if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
				local distance = (player.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
				textLabel.Text = string.format("%s\n%.0f studs", player.Name, distance)
			end
		end)
	end
end

-- Função para remover destaque
local function removeHighlight(player)
	if player.Character then
		if player.Character:FindFirstChild("ESP_Highlight") then
			player.Character.ESP_Highlight:Destroy()
		end
		if player.Character:FindFirstChild("Head") and player.Character.Head:FindFirstChild("ESP_NameTag") then
			player.Character.Head.ESP_NameTag:Destroy()
		end
	end
end

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "JP Hub",
   Icon = 0, -- Icon in Topbar. Can use Lucide Icons (string) or Roblox Image (number). 0 to use no icon (default).
   LoadingTitle = "JP Hub",
   LoadingSubtitle = "by Sirius",
   ShowText = "JP Hub", -- for mobile users to unhide rayfield, change if you'd like
   Theme = "Dark", -- Check https://docs.sirius.menu/rayfield/configuration/themes

   ToggleUIKeybind = "K", -- The keybind to toggle the UI visibility (string like "K" or Enum.KeyCode)

   DisableRayfieldPrompts = false,
   DisableBuildWarnings = false, -- Prevents Rayfield from warning when the script has a version mismatch with the interface

   ConfigurationSaving = {
      Enabled = true,
      FolderName = nil, -- Create a custom folder for your hub/game
      FileName = "Big Hub"
   },

   Discord = {
      Enabled = false, -- Prompt the user to join your Discord server if their executor supports it
      Invite = "noinvitelink", -- The Discord invite code, do not include discord.gg/. E.g. discord.gg/ ABCD would be ABCD
      RememberJoins = true -- Set this to false to make them join the discord every time they load it up
   },

   KeySystem = false, -- Set this to true to use our key system
   KeySettings = {
      Title = "Untitled",
      Subtitle = "Key System",
      Note = "No method of obtaining the key is provided", -- Use this to tell the user how to get a key
      FileName = "Key", -- It is recommended to use something unique as other scripts using Rayfield may overwrite your key file
      SaveKey = true, -- The user's key will be saved, but if you change the key, they will be unable to use your script
      GrabKeyFromSite = false, -- If this is true, set Key below to the RAW site you would like Rayfield to get the key from
      Key = {"Hello"} -- List of keys that will be accepted by the system, can be RAW file links (pastebin, github etc) or simple strings ("hello","key22")
   }
})

local Maintab = Window:CreateTab("Maintab", 4483362458) -- Title, Image

local highlightEnabled = false

local Toggle = Maintab:CreateToggle({
	Name = "PlayerESP",
	CurrentValue = false,
	Flag = "PlayerESP",
	Callback = function(Value)
		highlightEnabled = Value

		if highlightEnabled then
			for _, player in pairs(Players:GetPlayers()) do
				if player ~= LocalPlayer then
					createHighlight(player)
				end
			end
			Players.PlayerAdded:Connect(function(player)
				if player ~= LocalPlayer then
					player.CharacterAdded:Connect(function()
						createHighlight(player)
					end)
				end
			end)
		else
			for _, player in pairs(Players:GetPlayers()) do
				removeHighlight(player)
			end
		end
	end,
})

local Toggle = Maintab:CreateToggle({
    Name = "EspComputador",
    CurrentValue = false,
    Flag = "EspComputador",
    Callback = function(Value)
        -- Procurar todos os computadores no jogo
        for _, computador in pairs(workspace:GetDescendants()) do
            if computador.Name == "Computador" or computador:FindFirstChild("Computador") then
                -- Se o toggle estiver ativado, criar o destaque
                if Value then
                    -- Verifica se já tem highlight
                    if not computador:FindFirstChild("ObjetivoHighlight") then
                        local highlight = Instance.new("Highlight")
                        highlight.Name = "ObjetivoHighlight"
                        highlight.FillColor = Color3.fromRGB(255, 140, 0) -- Laranja
                        highlight.OutlineColor = Color3.fromRGB(255, 200, 120)
                        highlight.FillTransparency = 0.4
                        highlight.OutlineTransparency = 0
                        highlight.Adornee = computador
                        highlight.Parent = computador
                    end
                else
                    -- Se o toggle for desativado, remover o destaque
                    local highlight = computador:FindFirstChild("ObjetivoHighlight")
                    if highlight then
                        highlight:Destroy()
                    end
                end
            end
        end
    end,
})
