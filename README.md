--[[
    MM2Panel.client.lua
    Interface para um jogo próprio inspirado em Murder Mystery.

    IMPORTANTE:
    Este LocalScript NÃO concede funções ao jogador.
    Ele apenas solicita ações ao servidor.
]]

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local LocalPlayer = Players.LocalPlayer

local Remotes = ReplicatedStorage:WaitForChild("MM2Remotes")

local ShootRemote = Remotes:WaitForChild("RequestSheriffShoot")
local TeleportRemote = Remotes:WaitForChild("RequestMurdererTeleport")
local AttackRemote = Remotes:WaitForChild("RequestMurdererAttack")

--------------------------------------------------
-- CONFIGURAÇÃO
--------------------------------------------------

local ESP = {
    Sheriff = false,
    Murderer = false,
    Players = false
}

local Noclip = false
local AutoShoot = false
local TeleportPlayers = false
local AttackPlayers = false

local Highlights = {}

--------------------------------------------------
-- GUI
--------------------------------------------------

local gui = Instance.new("ScreenGui")
gui.Name = "MM2ControlPanel"
gui.ResetOnSpawn = false
gui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.fromOffset(330, 520)
Main.Position = UDim2.new(0, 20, 0.5, -260)
Main.BackgroundColor3 = Color3.fromRGB(25, 25, 32)
Main.BorderSizePixel = 0
Main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = Main

--------------------------------------------------
-- TÍTULO
--------------------------------------------------

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -50, 0, 45)
Title.Position = UDim2.fromOffset(15, 5)
Title.BackgroundTransparency = 1
Title.Text = "MURDER MYSTERY"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 20
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Main

--------------------------------------------------
-- BOTÃO MINIMIZAR
--------------------------------------------------

local Minimize = Instance.new("TextButton")
Minimize.Size = UDim2.fromOffset(35, 35)
Minimize.Position = UDim2.new(1, -42, 0, 8)
Minimize.Text = "-"
Minimize.TextSize = 22
Minimize.Font = Enum.Font.GothamBold
Minimize.TextColor3 = Color3.new(1, 1, 1)
Minimize.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
Minimize.Parent = Main

Instance.new("UICorner", Minimize).CornerRadius = UDim.new(0, 8)

--------------------------------------------------
-- SCROLL
--------------------------------------------------

local Scroll = Instance.new("ScrollingFrame")
Scroll.Size = UDim2.new(1, -20, 1, -60)
Scroll.Position = UDim2.fromOffset(10, 55)
Scroll.BackgroundTransparency = 1
Scroll.BorderSizePixel = 0
Scroll.ScrollBarThickness = 5
Scroll.Parent = Main

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 7)
Layout.Parent = Scroll

--------------------------------------------------
-- FUNÇÃO PARA LABEL
--------------------------------------------------

local function CreateLabel(text)

    local label = Instance.new("TextLabel")

    label.Size = UDim2.new(1, -10, 0, 30)
    label.BackgroundColor3 = Color3.fromRGB(35, 35, 45)

    label.Text = text
    label.TextColor3 = Color3.fromRGB(230, 230, 230)

    label.TextSize = 14
    label.Font = Enum.Font.Gotham

    label.Parent = Scroll

    Instance.new("UICorner", label).CornerRadius = UDim.new(0, 7)

    return label
end

--------------------------------------------------
-- INFORMAÇÕES
--------------------------------------------------

local Info = CreateLabel("Carregando informações...")

local function GetRole()

    -- O servidor deve manter esse atributo.
    return LocalPlayer:GetAttribute("Role") or "Unknown"

end

local function GetRoundStatus()

    return ReplicatedStorage:GetAttribute("RoundStatus") or "Waiting"

end

local function GetLevel()

    return LocalPlayer:GetAttribute("Level") or 0

end

local function CountAlive()

    local count = 0

    for _, player in ipairs(Players:GetPlayers()) do

        if player:GetAttribute("Alive") == true then
            count += 1
        end

    end

    return count

end

local function UpdateInfo()

    Info.Text =
        "Player: " .. LocalPlayer.Name ..
        "\nRole: " .. GetRole() ..
        "\nRound: " .. GetRoundStatus() ..
        "\nAlive: " .. CountAlive() ..
        "\nLevel: " .. tostring(GetLevel())

end

--------------------------------------------------
-- BOTÕES
--------------------------------------------------

local Buttons = {}

local function CreateToggle(name, callback)

    local Button = Instance.new("TextButton")

    Button.Size = UDim2.new(1, -10, 0, 38)
    Button.BackgroundColor3 = Color3.fromRGB(45, 45, 55)

    Button.TextColor3 = Color3.new(1, 1, 1)
    Button.TextSize = 14
    Button.Font = Enum.Font.GothamMedium

    Button.Text = name .. " : OFF"

    Button.Parent = Scroll

    Instance.new("UICorner", Button).CornerRadius = UDim.new(0, 8)

    local state = false

    Button.MouseButton1Click:Connect(function()

        state = not state

        Button.Text =
            name .. " : " .. (state and "ON" or "OFF")

        callback(state)

    end)

    Buttons[name] = {
        Button = Button,
        GetState = function()
            return state
        end,
        SetState = function(value)

            state = value

            Button.Text =
                name .. " : " .. (state and "ON" or "OFF")

            callback(state)

        end
    }

    return Button

end

--------------------------------------------------
-- ESP
--------------------------------------------------

local function RemoveHighlight(player)

    if Highlights[player] then

        Highlights[player]:Destroy()
        Highlights[player] = nil

    end

end

local function ApplyHighlight(player)

    if player == LocalPlayer then
        return
    end

    local role = player:GetAttribute("Role")

    local enabled = false

    if role == "Sheriff" and ESP.Sheriff then
        enabled = true

    elseif role == "Murderer" and ESP.Murderer then
        enabled = true

    elseif role == "Innocent" and ESP.Players then
        enabled = true

    end

    if not enabled then
        RemoveHighlight(player)
        return
    end

    local character = player.Character

    if not character then
        return
    end

    if not Highlights[player] then

        local highlight = Instance.new("Highlight")

        highlight.Name = "MM2ESP"
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.FillTransparency = 0.65
        highlight.OutlineTransparency = 0

        highlight.Parent = character

        Highlights[player] = highlight

    else

        Highlights[player].Parent = character

    end

end

local function UpdateESP()

    for _, player in ipairs(Players:GetPlayers()) do
        ApplyHighlight(player)
    end

end

CreateToggle("ESP Sheriff", function(value)

    ESP.Sheriff = value
    UpdateESP()

end)

CreateToggle("ESP Murderer", function(value)

    ESP.Murderer = value
    UpdateESP()

end)

CreateToggle("ESP Players", function(value)

    ESP.Players = value
    UpdateESP()

end)

--------------------------------------------------
-- NOCLIP
--------------------------------------------------

CreateToggle("Noclip", function(value)

    Noclip = value

end)

RunService.Stepped:Connect(function()

    if not Noclip then
        return
    end

    local character = LocalPlayer.Character

    if not character then
        return
    end

    for _, object in ipairs(character:GetDescendants()) do

        if object:IsA("BasePart") then
            object.CanCollide = false
        end

    end

end)

--------------------------------------------------
-- SHERIFF
--------------------------------------------------

CreateToggle("Auto Shoot", function(value)

    AutoShoot = value

    if not value then
        return
    end

    if GetRole() ~= "Sheriff" then
        AutoShoot = false
        Buttons["Auto Shoot"].SetState(false)
        return
    end

end)

--------------------------------------------------
-- MURDERER
--------------------------------------------------

CreateToggle("Teleport Players", function(value)

    TeleportPlayers = value

end)

CreateToggle("Attack Players", function(value)

    AttackPlayers = value

end)

--------------------------------------------------
-- ENCONTRAR MURDERER
--------------------------------------------------

local function FindMurderer()

    for _, player in ipairs(Players:GetPlayers()) do

        if player ~= LocalPlayer
            and player:GetAttribute("Role") == "Murderer"
            and player:GetAttribute("Alive") == true then

            return player

        end

    end

    return nil

end

--------------------------------------------------
-- AUTO SHOOT
--------------------------------------------------

local shootTimer = 0

RunService.Heartbeat:Connect(function(dt)

    if not AutoShoot then
        return
    end

    if GetRole() ~= "Sheriff" then
        AutoShoot = false

        if Buttons["Auto Shoot"] then
            Buttons["Auto Shoot"].SetState(false)
        end

        return
    end

    if GetRoundStatus() ~= "Playing" then
        AutoShoot = false

        if Buttons["Auto Shoot"] then
            Buttons["Auto Shoot"].SetState(false)
        end

        return
    end

    shootTimer += dt

    if shootTimer < 0.25 then
        return
    end

    shootTimer = 0

    local murderer = FindMurderer()

    if murderer then
        ShootRemote:FireServer(murderer)
    end

end)

--------------------------------------------------
-- TELEPORT / ATAQUE
--------------------------------------------------

local function GetNearestValidTarget()

    local character = LocalPlayer.Character

    if not character then
        return nil
    end

    local root = character:FindFirstChild("HumanoidRootPart")

    if not root then
        return nil
    end

    local closest
    local distance = math.huge

    for _, player in ipairs(Players:GetPlayers()) do

        if player ~= LocalPlayer
            and player:GetAttribute("Alive") == true
            and player:GetAttribute("Role") ~= "Spectator" then

            local targetCharacter = player.Character

            if targetCharacter then

                local targetRoot =
                    targetCharacter:FindFirstChild("HumanoidRootPart")

                if targetRoot then

                    local d =
                        (root.Position - targetRoot.Position).Magnitude

                    if d < distance then

                        distance = d
                        closest = player

                    end

                end

            end

        end

    end

    return closest

end

RunService.Heartbeat:Connect(function()

    if GetRole() ~= "Murderer" then
        return
    end

    if GetRoundStatus() ~= "Playing" then
        return
    end

    if TeleportPlayers then

        local target = GetNearestValidTarget()

        if target then
            TeleportRemote:FireServer(target)
        end

    end

    if AttackPlayers then

        local target = GetNearestValidTarget()

        if target then
            AttackRemote:FireServer(target)
        end

    end

end)

--------------------------------------------------
-- STOP ALL
--------------------------------------------------

local StopAll = Instance.new("TextButton")

StopAll.Size = UDim2.new(1, -10, 0, 42)
StopAll.BackgroundColor3 = Color3.fromRGB(170, 45, 45)

StopAll.Text = "STOP ALL"
StopAll.TextColor3 = Color3.new(1, 1, 1)
StopAll.TextSize = 15
StopAll.Font = Enum.Font.GothamBold

StopAll.Parent = Scroll

Instance.new("UICorner", StopAll).CornerRadius = UDim.new(0, 8)

StopAll.MouseButton1Click:Connect(function()

    for _, data in pairs(Buttons) do

        data.SetState(false)

    end

    Noclip = false
    AutoShoot = false
    TeleportPlayers = false
    AttackPlayers = false

end)

--------------------------------------------------
-- MINIMIZAR
--------------------------------------------------

local minimized = false

Minimize.MouseButton1Click:Connect(function()

    minimized = not minimized

    Scroll.Visible = not minimized

    if minimized then
        Main.Size = UDim2.fromOffset(330, 55)
        Minimize.Text = "+"
    else
        Main.Size = UDim2.fromOffset(330, 520)
        Minimize.Text = "-"
    end

end)

--------------------------------------------------
-- ATUALIZAÇÃO
--------------------------------------------------

Players.PlayerAdded:Connect(function(player)

    player:GetAttributeChangedSignal("Role"):Connect(UpdateESP)
    player:GetAttributeChangedSignal("Alive"):Connect(UpdateESP)

end)

for _, player in ipairs(Players:GetPlayers()) do

    player:GetAttributeChangedSignal("Role"):Connect(UpdateESP)
    player:GetAttributeChangedSignal("Alive"):Connect(UpdateESP)

end

LocalPlayer:GetAttributeChangedSignal("Role"):Connect(function()

    UpdateInfo()
    UpdateESP()

    if GetRole() ~= "Sheriff" then

        AutoShoot = false

        if Buttons["Auto Shoot"] then
            Buttons["Auto Shoot"].SetState(false)
        end

    end

end)

ReplicatedStorage:GetAttributeChangedSignal("RoundStatus"):Connect(function()

    UpdateInfo()
    UpdateESP()

    if GetRoundStatus() ~= "Playing" then

        AutoShoot = false
        TeleportPlayers = false
        AttackPlayers = false

        if Buttons["Auto Shoot"] then
            Buttons["Auto Shoot"].SetState(false)
        end

        if Buttons["Teleport Players"] then
            Buttons["Teleport Players"].SetState(false)
        end

        if Buttons["Attack Players"] then
            Buttons["Attack Players"].SetState(false)
        end

    end

end)

Players.PlayerRemoving:Connect(function(player)

    RemoveHighlight(player)

end)

RunService.Heartbeat:Connect(UpdateInfo)

UpdateInfo()
UpdateESP()
