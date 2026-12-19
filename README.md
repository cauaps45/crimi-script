local UPDATE_INTERVAL = 0.25

-- ESP principal aplicado aos jogadores reais.
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local Lighting = game:GetService("Lighting")
local HttpService = game:GetService("HttpService")

-- Configuração persistente via funções de arquivo do executor.
local CONFIG_FILE = "WolfESP_config.json"
local savedConfig = {}
local canUseFiles = type(readfile) == "function" and type(writefile) == "function"
if canUseFiles then
    pcall(function()
        local decoded = HttpService:JSONDecode(readfile(CONFIG_FILE))
        if type(decoded) == "table" then
            savedConfig = decoded
        end
    end)
end
if type(savedConfig) ~= "table" then savedConfig = {} end
local function savedBool(key, fallback)
    local value = savedConfig[key]
    if type(value) == "boolean" then return value end
    return fallback
end
local function savedNumber(key, fallback)
    local value = tonumber(savedConfig[key])
    return value and math.clamp(math.floor(value + 0.5), 1, 2000) or fallback
end

-- Evita que execuções anteriores deixem ESPs ou filtros visuais presos.
local oldGui = player:WaitForChild("PlayerGui"):FindFirstChild("JoaoESPMenu")
if oldGui then oldGui:Destroy() end
local oldNightVision = Lighting:FindFirstChild("JoaoESP_NightVision")
if oldNightVision then oldNightVision:Destroy() end
local oldGreenVision = Lighting:FindFirstChild("JoaoESP_GreenNightVision")
if oldGreenVision then oldGreenVision:Destroy() end
local oldNightVisionBloom = Lighting:FindFirstChild("JoaoESP_NightVisionBloom")
if oldNightVisionBloom then oldNightVisionBloom:Destroy() end

-- Restaura iluminação alterada por uma execução anterior, se houver.
local oldNightVisionState = Lighting:FindFirstChild("JoaoESP_NightVisionState")
if oldNightVisionState then oldNightVisionState:Destroy() end

local playerHighlights = {}
local playerBillboards = {}
local RunService = game:GetService("RunService")

local function makeHighlight(name, color)
    local h = Instance.new("Highlight")
    h.Name = name
    h.FillTransparency = 1
    h.OutlineTransparency = 0
    h.OutlineColor = color
    h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    h.Enabled = false
    h.Parent = workspace
    return h
end

-- Highlights e identificações individuais dos jogadores são criados sob demanda.

-- Menu compacto para controlar cada aura separadamente.
local playersEnabled = savedBool("playersEnabled", false)
local showJoaoName = savedBool("showJoaoName", false)
local showJoaoHP = savedBool("showJoaoHP", false)
local showJoaoDistance = savedBool("showJoaoDistance", false)
local showJoaoItem = savedBool("showJoaoItem", false)
local nightVisionEnabled = savedBool("nightVisionEnabled", false)
local nightVisionEffect = Instance.new("ColorCorrectionEffect")
nightVisionEffect.Name = "JoaoESP_NightVision"
nightVisionEffect.Enabled = false
-- Visual clássico de intensificador noturno: imagem monocromática verde,
-- contraste forte e ganho de luminosidade.
nightVisionEffect.TintColor = Color3.fromRGB(105, 255, 125)
nightVisionEffect.Saturation = -1
nightVisionEffect.Contrast = 0.48
nightVisionEffect.Brightness = 0.22
nightVisionEffect.Parent = Lighting

local nightVisionBloom = Instance.new("BloomEffect")
nightVisionBloom.Name = "JoaoESP_NightVisionBloom"
nightVisionBloom.Enabled = false
nightVisionBloom.Intensity = 0.38
nightVisionBloom.Size = 32
nightVisionBloom.Threshold = 1.05
nightVisionBloom.Parent = Lighting

local originalLighting = {
    Brightness = Lighting.Brightness,
    Ambient = Lighting.Ambient,
    OutdoorAmbient = Lighting.OutdoorAmbient,
    ExposureCompensation = Lighting.ExposureCompensation,
    EnvironmentDiffuseScale = Lighting.EnvironmentDiffuseScale,
    EnvironmentSpecularScale = Lighting.EnvironmentSpecularScale,
}

local nightVisionOverlay
local function setNightVision(enabled)
    nightVisionEnabled = enabled
    nightVisionEffect.Enabled = enabled
    nightVisionBloom.Enabled = enabled
    if nightVisionOverlay then nightVisionOverlay.Visible = enabled end
    if enabled then
        Lighting.Brightness = math.max(originalLighting.Brightness, 5.5)
        Lighting.Ambient = Color3.fromRGB(115, 205, 125)
        Lighting.OutdoorAmbient = Color3.fromRGB(135, 220, 145)
        Lighting.ExposureCompensation = math.max(originalLighting.ExposureCompensation, 1.8)
        Lighting.EnvironmentDiffuseScale = 1
        Lighting.EnvironmentSpecularScale = 0.2
    else
        for property, value in pairs(originalLighting) do
            Lighting[property] = value
        end
    end
end

local gui = Instance.new("ScreenGui")
gui.Name = "JoaoESPMenu"
gui.ResetOnSpawn = false
gui.DisplayOrder = 20
gui.Parent = player:WaitForChild("PlayerGui")

-- Linhas discretas de fósforo para dar aparência de visor NVG.
nightVisionOverlay = Instance.new("Frame")
nightVisionOverlay.Name = "NightVisionScanlines"
nightVisionOverlay.Size = UDim2.fromScale(1, 1)
nightVisionOverlay.BackgroundTransparency = 1
nightVisionOverlay.BorderSizePixel = 0
nightVisionOverlay.Visible = false
nightVisionOverlay.Active = false
nightVisionOverlay.ZIndex = 0
nightVisionOverlay.Parent = gui
nightVisionOverlay.Visible = nightVisionEnabled
nightVisionEffect.Enabled = nightVisionEnabled
nightVisionBloom.Enabled = nightVisionEnabled
for i = 1, 90 do
    local line = Instance.new("Frame")
    line.Name = "Scanline"
    line.BorderSizePixel = 0
    line.BackgroundColor3 = Color3.fromRGB(105, 255, 135)
    line.BackgroundTransparency = 0.94
    line.Size = UDim2.new(1, 0, 0, 1)
    line.Position = UDim2.new(0, 0, (i - 1) / 90, 0)
    line.ZIndex = 0
    line.Parent = nightVisionOverlay
end

-- Vinheta nas bordas para lembrar a visão através de um visor NVG.
local function makeNVGShade(name, size, position, rotation)
    local shade = Instance.new("Frame")
    shade.Name = name
    shade.Size = size
    shade.Position = position
    shade.BackgroundColor3 = Color3.fromRGB(2, 12, 5)
    shade.BackgroundTransparency = 0.18
    shade.BorderSizePixel = 0
    shade.ZIndex = 1
    shade.Parent = nightVisionOverlay
    local gradient = Instance.new("UIGradient")
    gradient.Rotation = rotation
    gradient.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0.05),
        NumberSequenceKeypoint.new(1, 1),
    })
    gradient.Parent = shade
end
makeNVGShade("NVGTopShade", UDim2.new(1, 0, 0, 85), UDim2.fromScale(0, 0), 90)
makeNVGShade("NVGBottomShade", UDim2.new(1, 0, 0, 85), UDim2.new(0, 0, 1, -85), 270)
makeNVGShade("NVGLeftShade", UDim2.new(0, 75, 1, 0), UDim2.fromScale(0, 0), 0)
makeNVGShade("NVGRightShade", UDim2.new(0, 75, 1, 0), UDim2.new(1, -75, 0, 0), 180)
setNightVision(nightVisionEnabled)

local panel = Instance.new("Frame")
panel.Name = "Painel"
panel.Size = UDim2.fromOffset(240, 740)
panel.Position = UDim2.new(1, -258, 0, 18)
panel.BackgroundColor3 = Color3.fromRGB(13, 13, 19)
panel.BorderSizePixel = 0
panel.Parent = gui

local panelCorner = Instance.new("UICorner")
panelCorner.CornerRadius = UDim.new(0, 16)
panelCorner.Parent = panel

local panelStroke = Instance.new("UIStroke")
panelStroke.Color = Color3.fromRGB(137, 80, 235)
panelStroke.Transparency = 0.12
panelStroke.Parent = panel

local header = Instance.new("TextLabel")
header.Size = UDim2.new(1, -54, 0, 30)
header.Position = UDim2.fromOffset(10, 5)
header.BackgroundTransparency = 1
header.Text = "WOLF ESP  •  CONTROLE"
header.TextColor3 = Color3.fromRGB(240, 232, 255)
header.Font = Enum.Font.GothamBold
header.TextSize = 13
header.TextXAlignment = Enum.TextXAlignment.Left
header.Parent = panel
header.Active = true

local minimizeButton = Instance.new("TextButton")
minimizeButton.Name = "MinimizeMenu"
minimizeButton.Size = UDim2.fromOffset(28, 26)
minimizeButton.Position = UDim2.new(1, -38, 0, 7)
minimizeButton.BackgroundColor3 = Color3.fromRGB(119, 70, 210)
minimizeButton.BorderSizePixel = 0
minimizeButton.Text = "−"
minimizeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeButton.Font = Enum.Font.GothamBold
minimizeButton.TextSize = 20
minimizeButton.Parent = panel
local minimizeCorner = Instance.new("UICorner")
minimizeCorner.CornerRadius = UDim.new(0, 8)
minimizeCorner.Parent = minimizeButton

local function makeToggle(name, y, accent, initialText)
    local button = Instance.new("TextButton")
    button.Name = name
    button.Size = UDim2.new(1, -20, 0, 34)
    button.Position = UDim2.fromOffset(10, y)
    button.BackgroundColor3 = Color3.fromRGB(119, 70, 210)
    button.BorderSizePixel = 0
    button.Text = initialText
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Font = Enum.Font.GothamSemibold
    button.TextSize = 13
    button.AutoButtonColor = true
    button.Parent = panel

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 11)
    corner.Parent = button
    return button
end

local joaoButton = makeToggle("TogglePlayers", 38, Color3.fromRGB(145, 90, 245), "Jogadores: LIGADO")

-- Filtro de vários jogadores, separados por vírgula.
local playerFilter = type(savedConfig.playerFilter) == "string" and savedConfig.playerFilter or ""
local filterBox = Instance.new("TextBox")
filterBox.Name = "FiltroJogadores"
filterBox.Size = UDim2.new(1, -20, 0, 28)
filterBox.Position = UDim2.fromOffset(10, 78)
filterBox.BackgroundColor3 = Color3.fromRGB(29, 25, 39)
filterBox.BorderSizePixel = 0
filterBox.PlaceholderText = "Nomes: slasher, john, farofa"
filterBox.PlaceholderColor3 = Color3.fromRGB(155, 145, 170)
filterBox.Text = playerFilter
filterBox.TextColor3 = Color3.fromRGB(245, 240, 255)
filterBox.Font = Enum.Font.Gotham
filterBox.TextSize = 11
filterBox.ClearTextOnFocus = false
filterBox.Parent = panel
local filterCorner = Instance.new("UICorner")
filterCorner.CornerRadius = UDim.new(0, 9)
filterCorner.Parent = filterBox
local filterStroke = Instance.new("UIStroke")
filterStroke.Color = Color3.fromRGB(111, 72, 170)
filterStroke.Transparency = 0.35
filterStroke.Parent = filterBox
filterBox:GetPropertyChangedSignal("Text"):Connect(function()
    playerFilter = string.lower(filterBox.Text)
end)

local function isPlayerAllowed(targetPlayer)
    local query = string.gsub(playerFilter, "^%s*(.-)%s*$", "%1")
    if query == "" then return true end
    for name in string.gmatch(query, "[^,]+") do
        name = string.lower(string.gsub(name, "^%s*(.-)%s*$", "%1"))
        if name ~= "" then
            if string.lower(targetPlayer.Name) == name or string.lower(targetPlayer.DisplayName) == name then
                return true
            end
        end
    end
    return false
end

local UserInputService = game:GetService("UserInputService")

local function makeDistanceSlider(title, y, accent, initialValue)
    local value = initialValue or 250

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -20, 0, 18)
    label.Position = UDim2.fromOffset(10, y)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.fromRGB(225, 233, 243)
    label.Font = Enum.Font.GothamSemibold
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = panel

    local track = Instance.new("TextButton")
    track.Name = title .. "DistanceSlider"
    track.Size = UDim2.new(1, -28, 0, 8)
    track.Position = UDim2.fromOffset(14, y + 25)
    track.BackgroundColor3 = Color3.fromRGB(43, 32, 60)
    track.BorderSizePixel = 0
    track.Text = ""
    track.AutoButtonColor = false
    track.Parent = panel

    local trackCorner = Instance.new("UICorner")
    trackCorner.CornerRadius = UDim.new(1, 0)
    trackCorner.Parent = track

    local fill = Instance.new("Frame")
    fill.Size = UDim2.new(0, 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(145, 90, 245)
    fill.BorderSizePixel = 0
    fill.Parent = track

    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent = fill

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(14, 14)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = UDim2.new(0, 0, 0.5, 0)
    knob.BackgroundColor3 = Color3.fromRGB(245, 248, 252)
    knob.BorderSizePixel = 0
    knob.Parent = track

    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(1, 0)
    knobCorner.Parent = knob

    local dragging = false
    local function render()
        label.Text = title .. " — " .. tostring(value) .. " studs"
        local alpha = (value - 1) / 1999
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, 0, 0.5, 0)
    end

    local function setFromX(x)
        local width = track.AbsoluteSize.X
        if width <= 0 then return end
        local alpha = math.clamp((x - track.AbsolutePosition.X) / width, 0, 1)
        value = math.clamp(math.floor(1 + alpha * 1999 + 0.5), 1, 2000)
        render()
    end

    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            setFromX(input.Position.X)
        end
    end)

    knob.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            setFromX(input.Position.X)
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            setFromX(input.Position.X)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    render()
    return function() return value end, function(newValue)
        value = math.clamp(math.floor(tonumber(newValue) or value), 1, 2000)
        render()
    end
end

local function makeDiscordSwitch(name, labelText, y, getValue, setValue)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -78, 0, 24)
    label.Position = UDim2.fromOffset(10, y)
    label.BackgroundTransparency = 1
    label.Text = labelText
    label.TextColor3 = Color3.fromRGB(235, 238, 245)
    label.Font = Enum.Font.GothamSemibold
    label.TextSize = 12
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = panel

    local switch = Instance.new("TextButton")
    switch.Name = name
    switch.Size = UDim2.fromOffset(48, 24)
    switch.Position = UDim2.fromOffset(178, y)
    switch.BackgroundColor3 = Color3.fromRGB(88, 101, 112)
    switch.BorderSizePixel = 0
    switch.Text = ""
    switch.AutoButtonColor = false
    switch.Parent = panel

    local round = Instance.new("UICorner")
    round.CornerRadius = UDim.new(1, 0)
    round.Parent = switch

    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(20, 20)
    knob.Position = UDim2.fromOffset(2, 2)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Parent = switch

    local knobRound = Instance.new("UICorner")
    knobRound.CornerRadius = UDim.new(1, 0)
    knobRound.Parent = knob

    local function refresh()
        local enabled = getValue()
        switch.BackgroundColor3 = enabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
        knob.Position = enabled and UDim2.fromOffset(26, 2) or UDim2.fromOffset(2, 2)
        label.TextColor3 = enabled and Color3.fromRGB(245, 247, 255) or Color3.fromRGB(155, 162, 173)
    end

    switch.Activated:Connect(function()
        setValue(not getValue())
        refresh()
    end)

    refresh()
    return switch
end

makeDiscordSwitch("ToggleJoaoName", "Mostrar nome do jogador", 112,
    function() return showJoaoName end,
    function(v) showJoaoName = v end)

makeDiscordSwitch("ToggleJoaoHP", "Mostrar vida (HP)", 142,
    function() return showJoaoHP end,
    function(v) showJoaoHP = v end)

makeDiscordSwitch("ToggleJoaoDistance", "Mostrar distância", 172,
    function() return showJoaoDistance end,
    function(v) showJoaoDistance = v end)

makeDiscordSwitch("ToggleJoaoItem", "Mostrar item segurado", 202,
    function() return showJoaoItem end,
    function(v) showJoaoItem = v end)

local getJoaoDistance, setJoaoDistance = makeDistanceSlider("Distância dos jogadores", 270, Color3.fromRGB(55, 190, 225), savedNumber("playerDistance", 250))

local function refreshToggleButtons()
    joaoButton.Text = "Jogadores: " .. (playersEnabled and "LIGADO" or "DESLIGADO")
    joaoButton.BackgroundColor3 = playersEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
end

joaoButton.Activated:Connect(function()
    playersEnabled = not playersEnabled
    refreshToggleButtons()
end)
refreshToggleButtons()

-- Botões independentes para os dois tipos de ESP.
local registerEnabled = savedBool("registerEnabled", false)
local safesEnabled = savedBool("safesEnabled", false)
local registerButton = makeToggle("ToggleRegisterESP", 326, Color3.fromRGB(35, 145, 190), "Registers: LIGADO")
local safesButton = makeToggle("ToggleSafesESP", 362, Color3.fromRGB(190, 135, 45), "Safes: LIGADO")
local function refreshTargetButtons()
    registerButton.Text = "Registers: " .. (registerEnabled and "LIGADO" or "DESLIGADO")
    registerButton.BackgroundColor3 = registerEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
    safesButton.Text = "Safes: " .. (safesEnabled and "LIGADO" or "DESLIGADO")
    safesButton.BackgroundColor3 = safesEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
end
registerButton.Activated:Connect(function()
    registerEnabled = not registerEnabled
    refreshTargetButtons()
end)
safesButton.Activated:Connect(function()
    safesEnabled = not safesEnabled
    refreshTargetButtons()
end)
refreshTargetButtons()

local getRegisterDistance, setRegisterDistance = makeDistanceSlider("Distância dos registers", 406, Color3.fromRGB(55, 190, 225), savedNumber("registerDistance", 250))
local getSafesDistance, setSafesDistance = makeDistanceSlider("Distância dos safes", 452, Color3.fromRGB(255, 185, 65), savedNumber("safesDistance", 250))

-- ESP de ATMs: controle independente, com destaque roxo.
local atmEnabled = savedBool("atmEnabled", false)
local atmButton = makeToggle("ToggleATMESP", 502, Color3.fromRGB(145, 75, 220), "ATMs: LIGADO")
local function refreshATMButton()
    atmButton.Text = "ATMs: " .. (atmEnabled and "LIGADO" or "DESLIGADO")
    atmButton.BackgroundColor3 = atmEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
end
atmButton.Activated:Connect(function()
    atmEnabled = not atmEnabled
    refreshATMButton()
end)
refreshATMButton()
local getATMDistance, setATMDistance = makeDistanceSlider("Distância dos ATMs", 542, Color3.fromRGB(175, 105, 255), savedNumber("atmDistance", 250))

-- Controles independentes dos dois NPCs da loja.
local dealerHighlightEnabled = savedBool("dealerEnabled", false)
local armoryHighlightEnabled = savedBool("armoryEnabled", false)
local dealerMaxDistance = savedNumber("dealerDistance", 250)
local armoryMaxDistance = savedNumber("armoryDistance", 250)
local dealerGlowButton = makeToggle("ToggleDealerGlow", 596, Color3.fromRGB(210, 125, 35), "Dealer: LIGADO")
local armoryGlowButton = makeToggle("ToggleArmoryGlow", 632, Color3.fromRGB(210, 125, 35), "ArmoryDealer: LIGADO")

-- Medidores independentes de alcance para cada NPC.
local function makeShopDistanceMeter(title, y, getValue, setValue)
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -20, 0, 16)
    label.Position = UDim2.fromOffset(10, y)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.fromRGB(235, 225, 210)
    label.Font = Enum.Font.GothamSemibold
    label.TextSize = 11
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = panel

    local track = Instance.new("TextButton")
    track.Name = title .. "RangeMeter"
    track.Size = UDim2.new(1, -28, 0, 7)
    track.Position = UDim2.fromOffset(14, y + 19)
    track.BackgroundColor3 = Color3.fromRGB(43, 32, 60)
    track.BorderSizePixel = 0
    track.Text = ""
    track.AutoButtonColor = false
    track.Parent = panel
    local trackCorner = Instance.new("UICorner")
    trackCorner.CornerRadius = UDim.new(1, 0)
    trackCorner.Parent = track
    local fill = Instance.new("Frame")
    fill.BackgroundColor3 = Color3.fromRGB(145, 90, 245)
    fill.BorderSizePixel = 0
    fill.Parent = track
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent = fill
    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(13, 13)
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    knob.Position = UDim2.new(0, 0, 0.5, 0)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Parent = track
    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(1, 0)
    knobCorner.Parent = knob
    local function render()
        local alpha = (getValue() - 1) / 1999
        label.Text = title .. " — " .. tostring(getValue()) .. " studs"
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, 0, 0.5, 0)
    end
    local dragging = false
    local function setFromX(x)
        local width = track.AbsoluteSize.X
        if width <= 0 then return end
        local alpha = math.clamp((x - track.AbsolutePosition.X) / width, 0, 1)
        setValue(math.clamp(math.floor(1 + alpha * 1999 + 0.5), 1, 2000))
        render()
    end
    track.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            setFromX(input.Position.X)
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            setFromX(input.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    render()
end

makeShopDistanceMeter("Alcance do Dealer", 676,
    function() return dealerMaxDistance end,
    function(v) dealerMaxDistance = v end)
makeShopDistanceMeter("Alcance do ArmoryDealer", 720,
    function() return armoryMaxDistance end,
    function(v) armoryMaxDistance = v end)

-- ESP Trash: destaque e alcance independentes.
local trashEnabled = savedBool("trashEnabled", false)
local trashButton = makeToggle("ToggleTrashESP", 760, Color3.fromRGB(150, 95, 45), "Trash: LIGADO")
local function refreshTrashButton()
    trashButton.Text = "Trash: " .. (trashEnabled and "LIGADO" or "DESLIGADO")
    trashButton.BackgroundColor3 = trashEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
end
trashButton.Activated:Connect(function()
    trashEnabled = not trashEnabled
    refreshTrashButton()
end)
refreshTrashButton()
local getTrashDistance, setTrashDistance = makeDistanceSlider("Distância do Trash", 800, Color3.fromRGB(150, 95, 45), savedNumber("trashDistance", 250))

-- Night Vision fica como a última opção do menu.
makeDiscordSwitch("ToggleNightVision", "Night Vision", 850,
    function() return nightVisionEnabled end,
    function(v) setNightVision(v) end)

-- Salva todas as opções e alcances para carregar automaticamente na próxima execução.
local saveButton = makeToggle("SaveConfiguration", 888, Color3.fromRGB(119, 70, 210), "SALVAR CONFIGURAÇÃO")
local saveStatus = Instance.new("TextLabel")
saveStatus.Name = "SaveConfigurationStatus"
saveStatus.Size = UDim2.new(1, -20, 0, 18)
saveStatus.Position = UDim2.fromOffset(10, 924)
saveStatus.BackgroundTransparency = 1
saveStatus.Text = canUseFiles and "Pronto para salvar configuração" or "Executor sem suporte a arquivos"
saveStatus.TextColor3 = Color3.fromRGB(175, 165, 195)
saveStatus.Font = Enum.Font.Gotham
saveStatus.TextSize = 10
saveStatus.Parent = panel

local function saveConfiguration()
    if not canUseFiles then
        saveStatus.Text = "ERRO: executor sem writefile/readfile"
        saveStatus.TextColor3 = Color3.fromRGB(255, 125, 125)
        return
    end
    local config = {
        playersEnabled = playersEnabled,
        showJoaoName = showJoaoName,
        showJoaoHP = showJoaoHP,
        showJoaoDistance = showJoaoDistance,
        showJoaoItem = showJoaoItem,
        playerDistance = getJoaoDistance(),
        registerEnabled = registerEnabled,
        safesEnabled = safesEnabled,
        registerDistance = getRegisterDistance(),
        safesDistance = getSafesDistance(),
        atmEnabled = atmEnabled,
        atmDistance = getATMDistance(),
        dealerEnabled = dealerHighlightEnabled,
        armoryEnabled = armoryHighlightEnabled,
        dealerDistance = dealerMaxDistance,
        armoryDistance = armoryMaxDistance,
        trashEnabled = trashEnabled,
        trashDistance = getTrashDistance(),
        nightVisionEnabled = nightVisionEnabled,
        playerFilter = playerFilter,
    }
    local ok = pcall(function()
        writefile(CONFIG_FILE, HttpService:JSONEncode(config))
    end)
    if ok then
        saveStatus.Text = "CONFIGURAÇÃO SALVA!"
        saveStatus.TextColor3 = Color3.fromRGB(130, 255, 165)
    else
        saveStatus.Text = "Falha ao gravar arquivo"
        saveStatus.TextColor3 = Color3.fromRGB(255, 125, 125)
    end
end
saveButton.Activated:Connect(saveConfiguration)

-- O painel fica compacto; todos os controles ficam dentro de uma área rolável.
panel.Size = UDim2.fromOffset(240, 650)
local scroll = Instance.new("ScrollingFrame")
scroll.Name = "MenuScroll"
scroll.Position = UDim2.fromOffset(0, 38)
scroll.Size = UDim2.new(1, 0, 1, -42)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 6
scroll.ScrollBarImageColor3 = Color3.fromRGB(150, 165, 185)
scroll.ScrollingDirection = Enum.ScrollingDirection.Y
scroll.CanvasSize = UDim2.fromOffset(0, 970)
scroll.AutomaticCanvasSize = Enum.AutomaticSize.None
scroll.Parent = panel

local minimized = false
minimizeButton.Activated:Connect(function()
    minimized = not minimized
    scroll.Visible = not minimized
    panel.Size = minimized and UDim2.fromOffset(240, 42) or UDim2.fromOffset(240, 650)
    minimizeButton.Text = minimized and "+" or "−"
end)

-- Permite arrastar o painel pela barra superior para deixá-lo onde preferir.
local draggingPanel = false
local dragStart
local panelStart
header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingPanel = true
        dragStart = input.Position
        panelStart = panel.Position
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if draggingPanel and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        panel.Position = UDim2.new(panelStart.X.Scale, panelStart.X.Offset + delta.X,
            panelStart.Y.Scale, panelStart.Y.Offset + delta.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        draggingPanel = false
    end
end)

for _, child in ipairs(panel:GetChildren()) do
    if child:IsA("GuiObject") and child ~= header and child ~= scroll and child ~= minimizeButton then
        child.Parent = scroll
    end
end

local panelScale = Instance.new("UIScale")
panelScale.Parent = panel
local camera = workspace.CurrentCamera
local function fitPanelToScreen()
    local height = camera and camera.ViewportSize.Y or 900
    panelScale.Scale = math.clamp((height - 36) / 790, 0.65, 1)
end
fitPanelToScreen()
if camera then
    camera:GetPropertyChangedSignal("ViewportSize"):Connect(fitPanelToScreen)
end
local function refreshShopButtons()
    dealerGlowButton.Text = "Dealer: " .. (dealerHighlightEnabled and "LIGADO" or "DESLIGADO")
    dealerGlowButton.BackgroundColor3 = dealerHighlightEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
    armoryGlowButton.Text = "ArmoryDealer: " .. (armoryHighlightEnabled and "LIGADO" or "DESLIGADO")
    armoryGlowButton.BackgroundColor3 = armoryHighlightEnabled and Color3.fromRGB(119, 70, 210) or Color3.fromRGB(48, 43, 58)
end
dealerGlowButton.Activated:Connect(function() dealerHighlightEnabled = not dealerHighlightEnabled; refreshShopButtons() end)
armoryGlowButton.Activated:Connect(function() armoryHighlightEnabled = not armoryHighlightEnabled; refreshShopButtons() end)
refreshShopButtons()

-- As cores refletem somente o valor Broken alterado pelo próprio jogo.
-- O ESP não oferece controles para interagir ou alterar os objetos.
local registerSafeEntries = {}
local atmEntries = {}

local function updateATMESP(root)
    local found = {}
    local map = workspace:FindFirstChild("Map")
    local realFolder = map and map:FindFirstChild("ATMz")
    local testFolder = workspace:FindFirstChild("JoaoESP_TestObjects")
    local folders = {}
    if realFolder then table.insert(folders, realFolder) end
    if testFolder then table.insert(folders, testFolder) end

    for _, folder in ipairs(folders) do
        for _, obj in ipairs(folder:GetDescendants()) do
            local lowerName = string.lower(obj.Name)
            if string.find(lowerName, "atm", 1, true) and (obj:IsA("Model") or obj:IsA("BasePart")) then
                local part = obj:IsA("BasePart") and obj
                    or obj:FindFirstChild("HumanoidRootPart") or obj.PrimaryPart
                    or obj:FindFirstChildWhichIsA("BasePart", true)
                if part then
                    found[obj] = true
                    local entry = atmEntries[obj]
                    if not entry then
                        local bb = Instance.new("BillboardGui")
                        bb.Name = "ESP_ATM_Info"
                        bb.Size = UDim2.fromOffset(220, 28)
                        bb.StudsOffset = Vector3.new(0, 3, 0)
                        bb.AlwaysOnTop = true
                        bb.Enabled = false
                        bb.Parent = gui
                        local txt = Instance.new("TextLabel")
                        txt.Size = UDim2.fromScale(1, 1)
                        txt.BackgroundTransparency = 1
                        txt.TextColor3 = Color3.fromRGB(160, 60, 255)
                        txt.TextStrokeColor3 = Color3.fromRGB(20, 10, 30)
                        txt.TextStrokeTransparency = 0.15
                        txt.Font = Enum.Font.GothamBold
                        txt.TextSize = 13
                        txt.Parent = bb
                        local glow = Instance.new("Highlight")
                        glow.Name = "LocalATMESP"
                        glow.Adornee = obj
                        glow.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                        glow.FillColor = Color3.fromRGB(160, 60, 255)
                        glow.OutlineColor = Color3.fromRGB(160, 60, 255)
                        glow.FillTransparency = 0.5
                        glow.OutlineTransparency = 0
                        glow.Enabled = false
                        glow.Parent = gui
                        entry = {billboard = bb, text = txt, highlight = glow}
                        atmEntries[obj] = entry
                    end
                    local distance = root and (part.Position - root.Position).Magnitude or math.huge
                    local active = root ~= nil and atmEnabled and distance <= getATMDistance()
                    entry.highlight.Adornee = obj
                    entry.highlight.Enabled = active
                    entry.billboard.Adornee = part
                    entry.billboard.Enabled = active
                    if root then entry.text.Text = "ATM | " .. math.floor(distance + 0.5) .. "s" end
                end
            end
        end
    end
    for obj, entry in pairs(atmEntries) do
        if not found[obj] then
            if entry.billboard then entry.billboard:Destroy() end
            if entry.highlight then entry.highlight:Destroy() end
            atmEntries[obj] = nil
        end
    end
end
local function updateRegisterSafeESP(root)
    local found = {}
    local folders = {}
    local map = workspace:FindFirstChild("Map")
    local realFolder = map and map:FindFirstChild("BredMakurz")
    local testFolder = workspace:FindFirstChild("JoaoESP_TestObjects")
    if realFolder then table.insert(folders, realFolder) end
    if testFolder then table.insert(folders, testFolder) end

    for _, folder in ipairs(folders) do
        for _, obj in ipairs(folder:GetDescendants()) do
            local lowerName = string.lower(obj.Name)
            local kind = string.find(lowerName, "register", 1, true) and "register"
                or (string.find(lowerName, "safe", 1, true) and "safe" or nil)
            if kind and (obj:IsA("Model") or obj:IsA("Folder")) then
                local part = obj:IsA("Model") and (obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true))
                    or obj:FindFirstChildWhichIsA("BasePart", true)
                if part then
                    found[obj] = true
                    local enabled
                    local maxDistance
                    if kind == "register" then
                        enabled = registerEnabled
                        maxDistance = getRegisterDistance()
                    else
                        enabled = safesEnabled
                        maxDistance = getSafesDistance()
                    end
                    local distance = root and (part.Position - root.Position).Magnitude or math.huge
                    local active = root ~= nil and enabled and distance <= maxDistance
                    local values = obj:FindFirstChild("Values")
                    local broken = values and values:FindFirstChild("Broken")
                    local entry = registerSafeEntries[obj]
                    if not entry then
                        local bb = Instance.new("BillboardGui")
                        bb.Name = "ESP_" .. kind .. "_Info"
                        bb.Size = UDim2.fromOffset(250, 28)
                        bb.StudsOffset = Vector3.new(0, 3, 0)
                        bb.AlwaysOnTop = true
                        bb.Enabled = false
                        bb.Parent = gui
                        local txt = Instance.new("TextLabel")
                        txt.Size = UDim2.fromScale(1, 1)
                        txt.BackgroundTransparency = 1
                        txt.Font = Enum.Font.GothamBold
                        txt.TextSize = 13
                        txt.TextStrokeTransparency = 0.15
                        txt.Parent = bb
                        local glow = Instance.new("Highlight")
                        glow.Name = "LocalTargetESP"
                        glow.Adornee = obj
                        glow.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                        glow.FillTransparency = 0.5
                        glow.OutlineTransparency = 0
                        glow.Enabled = false
                        glow.Parent = gui
                        entry = {billboard = bb, text = txt, highlight = glow}
                        registerSafeEntries[obj] = entry
                    end
                    local brokenValue = broken and broken:IsA("BoolValue") and broken.Value or false
                    local stateColor = brokenValue and Color3.fromRGB(255, 60, 60) or Color3.fromRGB(0, 255, 100)
                    entry.text.TextColor3 = stateColor
                    entry.highlight.FillColor = stateColor
                    entry.highlight.OutlineColor = stateColor
                    entry.highlight.Adornee = obj
                    entry.highlight.Enabled = active
                    entry.billboard.Adornee = part
                    entry.billboard.Enabled = active
                    if root then
                        entry.text.Text = (kind == "register" and "Register" or "Safe") .. " | " .. math.floor(distance + 0.5) .. "s"
                    end
                end
            end
        end
    end
    for obj, entry in pairs(registerSafeEntries) do
        if not found[obj] then
            if entry.billboard then entry.billboard:Destroy() end
            if entry.highlight then entry.highlight:Destroy() end
            registerSafeEntries[obj] = nil
        end
    end
end
local shopEntries = {}

local function updateShopNPCs(root)
    local map = workspace:FindFirstChild("Map")
    local shopz = map and map:FindFirstChild("Shopz")
    local found = {}

    if shopz then
        for _, model in ipairs(shopz:GetDescendants()) do
            if model:IsA("Model") and (model.Name == "Dealer" or model.Name == "ArmoryDealer") then
                found[model] = true
                local isDealer = model.Name == "Dealer"
                local glowOn
                local maxDistance
                if isDealer then
                    glowOn = dealerHighlightEnabled
                    maxDistance = dealerMaxDistance
                else
                    glowOn = armoryHighlightEnabled
                    maxDistance = armoryMaxDistance
                end
                local anchor = model:FindFirstChild("Head") or model.PrimaryPart
                    or model:FindFirstChildWhichIsA("BasePart", true)
                local entry = shopEntries[model]
                if not entry then
                    local glow = Instance.new("Highlight")
                    glow.Name = "Local_" .. model.Name .. "_OrangeHighlight"
                    glow.Adornee = model
                    glow.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    glow.FillTransparency = 1
                    glow.OutlineTransparency = 0
                    glow.OutlineColor = Color3.fromRGB(255, 145, 35)
                    glow.Enabled = false
                    glow.Parent = gui
                    local bb = Instance.new("BillboardGui")
                    bb.Name = "ESP_" .. model.Name .. "_Info"
                    bb.Size = UDim2.fromOffset(250, 28)
                    bb.StudsOffset = Vector3.new(0, 2.6, 0)
                    bb.AlwaysOnTop = true
                    bb.LightInfluence = 0
                    bb.Enabled = false
                    bb.Parent = gui
                    local txt = Instance.new("TextLabel")
                    txt.Name = "InfoText"
                    txt.Size = UDim2.fromScale(1, 1)
                    txt.BackgroundTransparency = 1
                    txt.TextColor3 = Color3.fromRGB(255, 145, 35)
                    txt.TextStrokeColor3 = Color3.fromRGB(20, 12, 5)
                    txt.TextStrokeTransparency = 0.15
                    txt.Font = Enum.Font.GothamBold
                    txt.TextSize = 16
                    txt.Parent = bb
                    entry = {highlight = glow, billboard = bb, text = txt}
                    shopEntries[model] = entry
                end
                entry.highlight.Adornee = model
                entry.billboard.Adornee = anchor
                if anchor and root then
                    local distance = (anchor.Position - root.Position).Magnitude
                    local active = glowOn and distance <= maxDistance
                    entry.highlight.Enabled = active
                    entry.billboard.Enabled = active
                    entry.text.Text = model.Name .. " | " .. math.floor(distance + 0.5) .. "s"
                else
                    entry.highlight.Enabled = false
                    entry.billboard.Enabled = false
                end
            end
        end
    end
    for model, entry in pairs(shopEntries) do
        if not found[model] then
            if entry.highlight then entry.highlight:Destroy() end
            if entry.billboard then entry.billboard:Destroy() end
            shopEntries[model] = nil
        end
    end
end
local trashEntries = {}
local TRASH_COLOR = Color3.fromRGB(150, 95, 45)

local function updateTrashESP(root)
    local filter = workspace:FindFirstChild("Filter")
    local piles = filter and filter:FindFirstChild("SpawnedPiles")
    local found = {}

    if piles then
        for _, obj in ipairs(piles:GetDescendants()) do
            -- SpawnedPiles também pode conter caixas e peças auxiliares.
            -- Somente os Models identificados como S1/S2 são pilhas de lixo.
            local isTrashPile = obj:IsA("Model") and (obj.Name == "S1" or obj.Name == "S2")

            if isTrashPile then
                local anchor = obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true)

                if anchor then
                    found[obj] = true
                    local entry = trashEntries[obj]
                    if not entry then
                        local glow = Instance.new("Highlight")
                        glow.Name = "Local_Trash_Highlight"
                        glow.Adornee = obj
                        glow.DepthMode = Enum.HighlightDepthMode.Occluded
                        glow.FillColor = TRASH_COLOR
                        glow.OutlineColor = TRASH_COLOR
                        glow.FillTransparency = 1
                        glow.OutlineTransparency = 0
                        glow.Enabled = false
                        glow.Parent = gui

                        -- Não cria SelectionBoxes extras: o contorno do jogo
                        -- deve assumir quando o jogador estiver próximo.
                        local bb = Instance.new("BillboardGui")
                        bb.Name = "ESP_Trash_Info"
                        bb.Size = UDim2.fromOffset(240, 28)
                        bb.StudsOffset = Vector3.new(0, 2.5, 0)
                        bb.AlwaysOnTop = true
                        bb.LightInfluence = 0
                        bb.Enabled = false
                        bb.Parent = gui

                        local txt = Instance.new("TextLabel")
                        txt.Name = "InfoText"
                        txt.Size = UDim2.fromScale(1, 1)
                        txt.BackgroundTransparency = 1
                        txt.TextColor3 = TRASH_COLOR
                        txt.TextStrokeColor3 = Color3.fromRGB(20, 12, 5)
                        txt.TextStrokeTransparency = 0.12
                        txt.Font = Enum.Font.GothamBold
                        txt.TextSize = 14
                        txt.Parent = bb

                        entry = {highlight = glow, billboard = bb, text = txt}
                        trashEntries[obj] = entry
                    end

                    local distance = root and (anchor.Position - root.Position).Magnitude or math.huge
                    local inOriginalAuraRange = root ~= nil and distance <= 12
                    local active = trashEnabled and root ~= nil and distance <= getTrashDistance()
                    -- Perto do lixo, desliga nosso contorno para deixar o efeito original do jogo aparecer.
                    entry.highlight.Adornee = obj
                    entry.highlight.FillColor = TRASH_COLOR
                    entry.highlight.OutlineColor = TRASH_COLOR
                    entry.highlight.FillTransparency = 1
                    entry.highlight.OutlineTransparency = 0
                    entry.highlight.DepthMode = Enum.HighlightDepthMode.Occluded
                    entry.highlight.Enabled = active and not inOriginalAuraRange
                    entry.billboard.Adornee = anchor
                    entry.billboard.Enabled = active
                    entry.text.Text = "Trash | " .. math.floor(distance + 0.5) .. "s"
                end
            end
        end
    end

    for obj, entry in pairs(trashEntries) do
        if not found[obj] then
            if entry.highlight then entry.highlight:Destroy() end
            if entry.billboard then entry.billboard:Destroy() end
            trashEntries[obj] = nil
        end
    end
end

local function getRoot()
    local character = player.Character
    return character and character:FindFirstChild("HumanoidRootPart")
end

local function getHeldItemName(character)
    -- Só considera uma Tool equipada de verdade no NPC.
    -- Não tenta deduzir itens por juntas: isso pode classificar o torso ou
    -- outras partes do próprio rig como se fossem objetos segurados.
    for _, child in ipairs(character:GetChildren()) do
        if child:IsA("Tool") then
            return child.Name
        end
    end
    return nil
end

local function updateESP()
    local root = getRoot()
    updateRegisterSafeESP(root)
    updateATMESP(root)
    updateShopNPCs(root)
    updateTrashESP(root)

    for targetPlayer, entry in pairs(playerHighlights) do
        if targetPlayer.Parent ~= Players then
            if entry then entry:Destroy() end
            playerHighlights[targetPlayer] = nil
            if playerBillboards[targetPlayer] then playerBillboards[targetPlayer]:Destroy() end
            playerBillboards[targetPlayer] = nil
        end
    end

    if not root then
        for _, glow in pairs(playerHighlights) do glow.Enabled = false end
        for _, bb in pairs(playerBillboards) do bb.Enabled = false end
        return
    end

    for _, targetPlayer in ipairs(Players:GetPlayers()) do
        if targetPlayer ~= player then
            local character = targetPlayer.Character
            local targetRoot = character and character:FindFirstChild("HumanoidRootPart")
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            local head = character and character:FindFirstChild("Head")
            local distance = targetRoot and (targetRoot.Position - root.Position).Magnitude or math.huge
            local active = playersEnabled and targetRoot ~= nil and distance <= getJoaoDistance() and isPlayerAllowed(targetPlayer)
            if character then
                if not playerHighlights[targetPlayer] then
                    local glow = Instance.new("Highlight")
                    glow.Name = "PlayerESP_" .. targetPlayer.UserId
                    glow.Adornee = character
                    glow.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    glow.FillTransparency = 1
                    glow.OutlineTransparency = 0
                    glow.OutlineColor = Color3.fromRGB(255, 255, 255)
                    glow.Enabled = false
                    glow.Parent = gui
                    playerHighlights[targetPlayer] = glow
                end
                local glow = playerHighlights[targetPlayer]
                glow.Adornee = character
                glow.Enabled = active

                if head then
                    local bb = playerBillboards[targetPlayer]
                    if not bb or not bb.Parent then
                        bb = Instance.new("BillboardGui")
                        bb.Name = "PlayerESP_Info"
                        bb.Size = UDim2.fromOffset(380, 34)
                        bb.StudsOffset = Vector3.new(0, 2.15, 0)
                        bb.AlwaysOnTop = true
                        bb.LightInfluence = 0
                        bb.Parent = gui
                        local txt = Instance.new("TextLabel")
                        txt.Name = "InfoText"
                        txt.Size = UDim2.fromScale(1, 1)
                        txt.BackgroundTransparency = 1
                        txt.TextColor3 = Color3.fromRGB(255, 255, 255)
                        txt.TextStrokeColor3 = Color3.fromRGB(15, 15, 15)
                        txt.TextStrokeTransparency = 0.15
                        txt.Font = Enum.Font.GothamBold
                        txt.TextSize = 16
                        txt.Parent = bb
                        playerBillboards[targetPlayer] = bb
                    end
                    bb.Adornee = head
                    bb.Enabled = active
                    local info = {}
                    if showJoaoName then table.insert(info, targetPlayer.DisplayName) end
                    if showJoaoHP and humanoid then table.insert(info, tostring(math.ceil(math.max(0, humanoid.Health))) .. " HP") end
                    if showJoaoItem then table.insert(info, getHeldItemName(character) or "Sem Arma") end
                    if showJoaoDistance then table.insert(info, tostring(math.floor(distance + 0.5)) .. "s") end
                    bb.InfoText.Text = table.concat(info, " | ")
                end
            elseif playerHighlights[targetPlayer] then
                playerHighlights[targetPlayer].Enabled = false
                if playerBillboards[targetPlayer] then playerBillboards[targetPlayer].Enabled = false end
            end
        end
    end
end

while true do
    updateESP()
    task.wait(UPDATE_INTERVAL)
end
