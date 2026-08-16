--[[
    MM2 STYLE CONTROL PANEL
    Para experiência própria no Roblox Studio

    LocalScript
    StarterPlayer > StarterPlayerScripts

    Recursos:
    • Informações da rodada
    • Player ESP
    • Sheriff/Murderer quando fornecidos pelo servidor
    • Controle de intensidade
    • Imortalidade de teste validada pelo servidor
    • STOP ALL
    • Interface para PC e celular
]]

------------------------------------------------------------
-- CONFIGURAÇÕES
------------------------------------------------------------

local CONFIG = {
    UpdateInterval = 0.25,

    MinUpdateInterval = 0.10,
    MaxUpdateInterval = 1.00,

    ESPMaxDistance = 300,

    ShowDistance = true,
    ShowNames = true,

    -- Estrutura esperada:
    --
    -- ReplicatedStorage
    --   Remotes
    --      RequestTestProtection
    --
    ProtectionRemoteName = "RequestTestProtection",

    PanelWidth = 400,
    PanelHeight = 520,
}

------------------------------------------------------------
-- SERVIÇOS
------------------------------------------------------------

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

------------------------------------------------------------
-- ESTADO DO SISTEMA
------------------------------------------------------------

local State = {
    ESP = false,
    TestProtection = false,

    -- Controla as atualizações automáticas.
    AutoUpdate = true,

    -- Usado para encerrar o loop atual.
    LoopToken = 0,

    ServerProtectionAuthorized = false,
}

local Connections = {}
local ESPObjects = {}

------------------------------------------------------------
-- FUNÇÕES BÁSICAS
------------------------------------------------------------

local function isAlive(object)
    return object ~= nil and object.Parent ~= nil
end

local function getCharacter(player)
    if not player then
        return nil
    end

    local character = player.Character

    if character and character.Parent then
        return character
    end

    return nil
end

local function getRoot(character)
    if not character then
        return nil
    end

    return character:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid(character)
    if not character then
        return nil
    end

    return character:FindFirstChildOfClass("Humanoid")
end

local function isCharacterAlive(player)
    local character = getCharacter(player)
    local humanoid = getHumanoid(character)

    if humanoid and humanoid.Health > 0 then
        return true
    end

    return false
end

------------------------------------------------------------
-- DISTÂNCIA
------------------------------------------------------------

local function getDistanceFromLocalPlayer(player)
    local myCharacter = getCharacter(LocalPlayer)
    local targetCharacter = getCharacter(player)

    local myRoot = getRoot(myCharacter)
    local targetRoot = getRoot(targetCharacter)

    if not myRoot or not targetRoot then
        return nil
    end

    return (myRoot.Position - targetRoot.Position).Magnitude
end

------------------------------------------------------------
-- PAPEL DO JOGADOR
------------------------------------------------------------

-- IMPORTANTE:
-- O cliente somente consulta um atributo que o próprio
-- jogo tenha decidido replicar.

local function getRole(player)
    if not player then
        return nil
    end

    local role = player:GetAttribute("Role")

    if role == "Sheriff" then
        return "Sheriff"
    end

    if role == "Murderer" then
        return "Murderer"
    end

    return nil
end

------------------------------------------------------------
-- GUI PRINCIPAL
------------------------------------------------------------

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "MM2ControlPanel"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = PlayerGui

------------------------------------------------------------
-- PAINEL
------------------------------------------------------------

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.fromOffset(
    CONFIG.PanelWidth,
    CONFIG.PanelHeight
)
MainFrame.Position = UDim2.fromScale(0.5, 0.5)
MainFrame.AnchorPoint = Vector2.new(0.5, 0.5)
MainFrame.BackgroundColor3 = Color3.fromRGB(24, 24, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Parent = ScreenGui

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 14)
MainCorner.Parent = MainFrame

local MainStroke = Instance.new("UIStroke")
MainStroke.Thickness = 1
MainStroke.Color = Color3.fromRGB(70, 70, 80)
MainStroke.Parent = MainFrame

------------------------------------------------------------
-- TÍTULO
------------------------------------------------------------

local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, -20, 0, 45)
Title.Position = UDim2.fromOffset(10, 0)
Title.BackgroundTransparency = 1
Title.Text = "MM2 • CONTROL PANEL"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 18
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = MainFrame

------------------------------------------------------------
-- STATUS GERAL
------------------------------------------------------------

local SystemStatus = Instance.new("TextLabel")
SystemStatus.Size = UDim2.new(1, -20, 0, 25)
SystemStatus.Position = UDim2.fromOffset(10, 42)
SystemStatus.BackgroundTransparency = 1
SystemStatus.Text = "Sistema: ATIVO"
SystemStatus.TextColor3 = Color3.fromRGB(120, 255, 150)
SystemStatus.TextSize = 12
SystemStatus.Font = Enum.Font.GothamMedium
SystemStatus.TextXAlignment = Enum.TextXAlignment.Left
SystemStatus.Parent = MainFrame

------------------------------------------------------------
-- SCROLL
------------------------------------------------------------

local Scroll = Instance.new("ScrollingFrame")
Scroll.Name = "Content"
Scroll.Size = UDim2.new(1, -20, 1, -75)
Scroll.Position = UDim2.fromOffset(10, 70)
Scroll.BackgroundTransparency = 1
Scroll.BorderSizePixel = 0
Scroll.ScrollBarThickness = 5
Scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
Scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
Scroll.Parent = MainFrame

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 7)
Layout.SortOrder = Enum.SortOrder.LayoutOrder
Layout.Parent = Scroll

------------------------------------------------------------
-- SEÇÃO
------------------------------------------------------------

local function createSection(text)

    local section = Instance.new("TextLabel")

    section.Size = UDim2.new(1, -5, 0, 28)
    section.BackgroundTransparency = 1

    section.Text = text
    section.TextColor3 = Color3.fromRGB(180, 180, 195)
    section.TextSize = 13
    section.Font = Enum.Font.GothamBold

    section.TextXAlignment = Enum.TextXAlignment.Left

    section.Parent = Scroll

    return section
end

------------------------------------------------------------
-- BOTÃO
------------------------------------------------------------

local function createButton(text)

    local button = Instance.new("TextButton")

    button.Size = UDim2.new(1, -5, 0, 42)

    button.BackgroundColor3 =
        Color3.fromRGB(43, 43, 52)

    button.Text = text

    button.TextColor3 =
        Color3.fromRGB(240, 240, 245)

    button.TextSize = 13
    button.Font = Enum.Font.GothamMedium

    button.AutoButtonColor = true

    button.Parent = Scroll

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = button

    return button
end

------------------------------------------------------------
-- TOGGLE
------------------------------------------------------------

local function createToggle(name, callback)

    local button = createButton(name .. " [OFF]")

    local enabled = false

    local function setState(value)

        enabled = value

        if enabled then

            button.Text = name .. " [ON]"

            button.BackgroundColor3 =
                Color3.fromRGB(45, 115, 70)

        else

            button.Text = name .. " [OFF]"

            button.BackgroundColor3 =
                Color3.fromRGB(43, 43, 52)
        end
    end

    button.Activated:Connect(function()

        setState(not enabled)

        if callback then
            callback(enabled)
        end

    end)

    return button, setState
end

------------------------------------------------------------
-- INFORMAÇÕES DA PARTIDA
------------------------------------------------------------

createSection("INFORMAÇÕES DA PARTIDA")

local RoundInfo = Instance.new("TextLabel")

RoundInfo.Size = UDim2.new(1, -5, 0, 155)

RoundInfo.BackgroundColor3 =
    Color3.fromRGB(34, 34, 42)

RoundInfo.TextColor3 =
    Color3.fromRGB(235, 235, 240)

RoundInfo.TextSize = 13
RoundInfo.Font = Enum.Font.Gotham

RoundInfo.TextWrapped = true

RoundInfo.TextXAlignment =
    Enum.TextXAlignment.Left

RoundInfo.TextYAlignment =
    Enum.TextYAlignment.Top

RoundInfo.Text = "Carregando..."

RoundInfo.Parent = Scroll

local RoundCorner = Instance.new("UICorner")
RoundCorner.CornerRadius = UDim.new(0, 8)
RoundCorner.Parent = RoundInfo

------------------------------------------------------------
-- DADOS DA RODADA
------------------------------------------------------------

local function getRoundStatus()

    local value =
        ReplicatedStorage:GetAttribute("RoundStatus")

    if value == nil then
        return "Aguardando..."
    end

    return tostring(value)
end

local function getRoundTime()

    local value =
        ReplicatedStorage:GetAttribute("RoundTime")

    if typeof(value) == "number" then
        return math.max(0, math.floor(value))
    end

    return 0
end

------------------------------------------------------------
-- ATUALIZAR INFORMAÇÕES
------------------------------------------------------------

local function updateRoundInfo()

    if not isAlive(RoundInfo) then
        return
    end

    local alive = 0
    local eliminated = 0

    local sheriff = "Desconhecido"
    local murderer = "Desconhecido"

    for _, player in ipairs(Players:GetPlayers()) do

        if isCharacterAlive(player) then
            alive += 1
        else
            eliminated += 1
        end

        local role = getRole(player)

        if role == "Sheriff" then
            sheriff = player.Name

        elseif role == "Murderer" then
            murderer = player.Name
        end
    end

    RoundInfo.Text =
        "Jogador: " .. LocalPlayer.Name ..

        "\n\nStatus: " ..
        getRoundStatus() ..

        "\nJogadores vivos: " ..
        tostring(alive) ..

        "\nJogadores eliminados: " ..
        tostring(eliminated) ..

        "\nTempo restante: " ..
        tostring(getRoundTime()) ..
        "s" ..

        "\n\nSheriff: " ..
        sheriff ..

        "\nMurderer: " ..
        murderer
end

------------------------------------------------------------
-- ESP
------------------------------------------------------------

local function removeESP(player)

    local data = ESPObjects[player]

    if not data then
        return
    end

    if data.Highlight then
        data.Highlight:Destroy()
    end

    if data.Billboard then
        data.Billboard:Destroy()
    end

    ESPObjects[player] = nil
end

local function createESP(player)

    if player == LocalPlayer then
        return
    end

    local character =
        getCharacter(player)

    if not character then
        return
    end

    removeESP(player)

    --------------------------------------------------------
    -- HIGHLIGHT
    --------------------------------------------------------

    local highlight =
        Instance.new("Highlight")

    highlight.Name = "PlayerESP"

    highlight.DepthMode =
        Enum.HighlightDepthMode.AlwaysOnTop

    highlight.FillTransparency = 0.75
    highlight.OutlineTransparency = 0.1

    highlight.Parent = character

    --------------------------------------------------------
    -- NOME
    --------------------------------------------------------

    local billboard =
        Instance.new("BillboardGui")

    billboard.Name = "PlayerESP_Name"

    billboard.Size =
        UDim2.fromOffset(240, 55)

    billboard.StudsOffset =
        Vector3.new(0, 3.2, 0)

    billboard.AlwaysOnTop = true

    billboard.Parent = character

    local text =
        Instance.new("TextLabel")

    text.Size =
        UDim2.fromScale(1, 1)

    text.BackgroundTransparency = 1

    text.TextColor3 =
        Color3.new(1, 1, 1)

    text.TextStrokeTransparency = 0.2

    text.TextSize = 13

    text.Font =
        Enum.Font.GothamBold

    text.Parent = billboard

    ESPObjects[player] = {
        Highlight = highlight,
        Billboard = billboard,
        Text = text,
    }
end

------------------------------------------------------------
-- ATUALIZAR ESP
------------------------------------------------------------

local function updateESPPlayer(player)

    if not State.ESP then
        return
    end

    if player == LocalPlayer then
        return
    end

    local character =
        getCharacter(player)

    if not character then
        removeESP(player)
        return
    end

    local data =
        ESPObjects[player]

    if not data then

        createESP(player)

        data =
            ESPObjects[player]

        if not data then
            return
        end
    end

    local distance =
        getDistanceFromLocalPlayer(player)

    --------------------------------------------------------
    -- DISTÂNCIA MÁXIMA
    --------------------------------------------------------

    if distance and
        distance > CONFIG.ESPMaxDistance then

        data.Highlight.Enabled = false
        data.Billboard.Enabled = false

        return
    end

    data.Highlight.Enabled = true
    data.Billboard.Enabled = true

    --------------------------------------------------------
    -- PAPEL
    --------------------------------------------------------

    local role =
        getRole(player)

    if role == "Sheriff" then

        data.Highlight.FillColor =
            Color3.fromRGB(50, 120, 255)

        data.Highlight.OutlineColor =
            Color3.fromRGB(100, 170, 255)

    elseif role == "Murderer" then

        data.Highlight.FillColor =
            Color3.fromRGB(220, 50, 50)

        data.Highlight.OutlineColor =
            Color3.fromRGB(255, 90, 90)

    else

        data.Highlight.FillColor =
            Color3.fromRGB(220, 220, 220)

        data.Highlight.OutlineColor =
            Color3.fromRGB(255, 255, 255)
    end

    --------------------------------------------------------
    -- TEXTO
    --------------------------------------------------------

    local displayText =
        player.Name

    if role then

        displayText =
            displayText ..
            " [" ..
            role ..
            "]"
    end

    if CONFIG.ShowDistance and distance then

        displayText =
            displayText ..
            "\n" ..
            math.floor(distance) ..
            " studs"
    end

    data.Text.Text =
        displayText
end

------------------------------------------------------------
-- ATUALIZAR TODOS OS ESP
------------------------------------------------------------

local function updateAllESP()

    if not State.ESP then
        return
    end

    for _, player in ipairs(Players:GetPlayers()) do

        if player ~= LocalPlayer then
            updateESPPlayer(player)
        end
    end
end

------------------------------------------------------------
-- LIMPAR ESP
------------------------------------------------------------

local function clearAllESP()

    for player in pairs(ESPObjects) do
        removeESP(player)
    end
end

------------------------------------------------------------
-- GARANTIR QUE O LOOP ESTEJA ATIVO
------------------------------------------------------------

local function startUpdateLoop()

    if State.AutoUpdate then
        return
    end

    State.AutoUpdate = true

    State.LoopToken += 1

    local myToken =
        State.LoopToken

    task.spawn(function()

        while State.AutoUpdate
            and State.LoopToken == myToken
            and ScreenGui.Parent do

            updateRoundInfo()

            if State.ESP then
                updateAllESP()
            end

            task.wait(CONFIG.UpdateInterval)
        end

    end)
end

------------------------------------------------------------
-- PARAR ATUALIZAÇÕES
------------------------------------------------------------

local function stopUpdateLoop()

    State.AutoUpdate = false

    State.LoopToken += 1
end

------------------------------------------------------------
-- ESP TOGGLE
------------------------------------------------------------

createSection("VISUALIZAÇÃO")

local ESPButton
local SetESPState

ESPButton, SetESPState =
    createToggle(
        "PLAYER ESP",
