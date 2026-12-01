-- https://scriptblox.com/script/Universal-Script-fake-chatService-script-238465

-- This file was generated at discord.gg/syncrypt

local Players = game:GetService("Players")

game:GetService("TweenService")

local CoreGui = game:GetService("CoreGui")
local Chat = game:GetService("Chat")
local _ = Players.LocalPlayer

if CoreGui:FindFirstChild("ZevBubble") then
	CoreGui.ZevBubble:Destroy()
end

local ScreenGui = Instance.new("ScreenGui")

ScreenGui.Name = "ZevBubble"
ScreenGui.Parent = CoreGui
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local Frame = Instance.new("Frame")

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
Frame.BorderSizePixel = 0
Frame.Position = UDim2.new(0.5, -160, 0.5, -120)
Frame.Size = UDim2.new(0, 320, 0, 240)
Frame.Active = true
Frame.Draggable = true

local UICorner = Instance.new("UICorner")

UICorner.CornerRadius = UDim.new(0, 8)
UICorner.Parent = Frame

local TextLabel = Instance.new("TextLabel")

TextLabel.Parent = Frame
TextLabel.BackgroundTransparency = 1
TextLabel.Position = UDim2.new(0, 0, 0, 8)
TextLabel.Size = UDim2.new(1, 0, 0, 24)
TextLabel.Font = Enum.Font.GothamBold
TextLabel.Text = "Chat Bubble"
TextLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TextLabel.TextSize = 16

local TextBox = Instance.new("TextBox")

TextBox.Parent = Frame
TextBox.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
TextBox.Position = UDim2.new(0, 15, 0, 40)
TextBox.Size = UDim2.new(1, -30, 0, 30)
TextBox.Font = Enum.Font.Gotham
TextBox.PlaceholderText = "Player name..."
TextBox.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
TextBox.Text = ""
TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
TextBox.TextSize = 13
TextBox.ClearTextOnFocus = false

local UICorner2 = Instance.new("UICorner")

UICorner2.CornerRadius = UDim.new(0, 5)
UICorner2.Parent = TextBox

local TextBox2 = Instance.new("TextBox")

TextBox2.Parent = Frame
TextBox2.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
TextBox2.Position = UDim2.new(0, 15, 0, 80)
TextBox2.Size = UDim2.new(1, -30, 0, 30)
TextBox2.Font = Enum.Font.Gotham
TextBox2.PlaceholderText = "What they say..."
TextBox2.PlaceholderColor3 = Color3.fromRGB(120, 120, 120)
TextBox2.Text = ""
TextBox2.TextColor3 = Color3.fromRGB(255, 255, 255)
TextBox2.TextSize = 13
TextBox2.ClearTextOnFocus = false

local UICorner3 = Instance.new("UICorner")

UICorner3.CornerRadius = UDim.new(0, 5)
UICorner3.Parent = TextBox2

local TextLabel2 = Instance.new("TextLabel")

TextLabel2.Parent = Frame
TextLabel2.BackgroundTransparency = 1
TextLabel2.Position = UDim2.new(0, 15, 0, 118)
TextLabel2.Size = UDim2.new(1, -30, 0, 36)
TextLabel2.Font = Enum.Font.Gotham
TextLabel2.Text = "ID: -\nProfile: -"
TextLabel2.TextColor3 = Color3.fromRGB(160, 160, 160)
TextLabel2.TextSize = 11
TextLabel2.TextXAlignment = Enum.TextXAlignment.Left
TextLabel2.TextYAlignment = Enum.TextYAlignment.Top
TextLabel2.TextWrapped = true

local TextButton = Instance.new("TextButton")

TextButton.Parent = Frame
TextButton.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
TextButton.Position = UDim2.new(0, 15, 0, 160)
TextButton.Size = UDim2.new(1, -30, 0, 32)
TextButton.Font = Enum.Font.GothamBold
TextButton.Text = "Send Bubble"
TextButton.TextColor3 = Color3.fromRGB(255, 255, 255)
TextButton.TextSize = 13
TextButton.AutoButtonColor = false

local UICorner4 = Instance.new("UICorner")

UICorner4.CornerRadius = UDim.new(0, 5)
UICorner4.Parent = TextButton

local TextLabel3 = Instance.new("TextLabel")

TextLabel3.Parent = Frame
TextLabel3.BackgroundTransparency = 1
TextLabel3.Position = UDim2.new(0, 0, 1, -22)
TextLabel3.Size = UDim2.new(1, 0, 0, 18)
TextLabel3.Font = Enum.Font.Gotham
TextLabel3.Text = "made by Zev"
TextLabel3.TextColor3 = Color3.fromRGB(100, 100, 100)
TextLabel3.TextSize = 11

local function v17(p1)
	local v18 = string.lower(p1)
	local v19 = Players

	for _, player in pairs(v19.GetPlayers(v19)) do
		if string.find(string.lower(player.Name), v18, 1, true) or string.find(string.lower(player.DisplayName), v18, 1, true) then
			return player
		end
	end

	return nil
end

TextBox:GetPropertyChangedSignal("Text"):Connect(function()
	local v22 = v17(TextBox.Text)

	if v22 then
		TextLabel2.Text = "ID: " .. v22.UserId .. "\nProfile: https://www.roblox.com/users/" .. v22.UserId .. "/profile"
	else
		TextLabel2.Text = "ID: -\nProfile: -"
	end
end)
TextButton.MouseButton1Click:Connect(function()
	local v23 = v17(TextBox.Text)
	local Text = TextBox2.Text

	if not v23 then
		TextLabel2.Text = "Player not found"

		return
	end

	if Text == "" then
		TextLabel2.Text = "Enter a message"

		return
	end

	TextLabel2.Text = "ID: " .. v23.UserId .. "\nProfile: https://www.roblox.com/users/" .. v23.UserId .. "/profile"

	local Character = v23.Character
	local Head

	if Character then
		Head = Character:FindFirstChild("Head")
	else
		Head = Character
	end

	if not Head then
		TextLabel2.Text = "Player has no character"

		return
	end

	pcall(function()
		Chat:Chat(Character.Head, Text, Enum.ChatColor.White)
	end)
end)
