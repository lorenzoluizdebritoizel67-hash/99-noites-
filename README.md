-- xX_Xx hub 99 noites

local cr = cloneref or function(x) return x end
local function S(n) return cr(game:GetService(n)) end

local Players = S("Players")
local RunService = S("RunService")
local UIS = S("UserInputService")
local TweenService = S("TweenService")
local StarterGui = S("StarterGui")
local Lighting = S("Lighting")
local TeleportService = S("TeleportService")
local Workspace = S("Workspace")
local HttpService = S("HttpService")
local VirtualUser = S("VirtualUser")

local lp = Players.LocalPlayer
local NAME = "xX_Xx hub 99 noites"
local WHATSAPP = "https://chat.whatsapp.com/DZunKk5EcLA0N8y2EMYaEt?s=cl&p=a&iam=2"

if getgenv and getgenv().XxXxCleanup then
    pcall(getgenv().XxXxCleanup)
end

local alive = true
local conns = {}
local guis = {}

local function track(c)
    conns[#conns + 1] = c
    return c
end

local function mount(gui)
    local ok = pcall(function()
        gui.Parent = (gethui and gethui()) or S("CoreGui")
    end)
    if not ok or not gui.Parent then
        gui.Parent = lp:WaitForChild("PlayerGui")
    end
    guis[#guis + 1] = gui
end

local function mk(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

local function corner(o, r)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, r or 8)
    c.Parent = o
end

local function notify(text)
    pcall(function()
        StarterGui:SetCore("SendNotification", { Title = NAME, Text = text, Duration = 5 })
    end)
end

local function copyLink()
    local ok = pcall(function()
        if setclipboard then
            setclipboard(WHATSAPP)
        elseif toclipboard then
            toclipboard(WHATSAPP)
        else
            error("no clipboard")
        end
    end)
    notify(ok and "link do grupo copiado. cola no navegador." or "seu executor não copia links.")
end

-- helpers de personagem
local function hum()
    local c = lp.Character
    return c and c:FindFirstChildOfClass("Humanoid")
end

local function root()
    local c = lp.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end

-- estado
local State = {
    speed = false, speedVal = 50,
    fly = false, flyVal = 60,
    noclip = false,
    ijump = false,
    espPlayers = false,
    espMobs = false,
    collect = false, range = 25,
    fullbright = false,
    antiafk = true,
}

-- fly
local function setFly(on)
    State.fly = on
    local h, r = hum(), root()
    if h then h.PlatformStand = on end
    if not on and r then r.AssemblyLinearVelocity = Vector3.zero end
end

track(RunService.Heartbeat:Connect(function()
    local h, r = hum(), root()
    if not h or not r then return end

    if State.speed and not State.fly then
        h.WalkSpeed = State.speedVal
    end

    if State.fly then
        local cam = Workspace.CurrentCamera
        local md = h.MoveDirection
        local vel = Vector3.zero
        if md.Magnitude > 0 then
            local look = cam.CFrame.LookVector
            local flat = Vector3.new(look.X, 0, look.Z)
            local rightFlat = Vector3.new(cam.CFrame.RightVector.X, 0, cam.CFrame.RightVector.Z)
            local f = flat.Magnitude > 0 and md:Dot(flat.Unit) or 0
            local rt = rightFlat.Magnitude > 0 and md:Dot(rightFlat.Unit) or 0
            vel = look * f + cam.CFrame.RightVector * rt
        end
        local up = 0
        if UIS:IsKeyDown(Enum.KeyCode.E) or UIS:IsKeyDown(Enum.KeyCode.Space) then up += 1 end
        if UIS:IsKeyDown(Enum.KeyCode.Q) or UIS:IsKeyDown(Enum.KeyCode.LeftControl) then up -= 1 end
        r.AssemblyLinearVelocity = (vel + Vector3.new(0, up, 0)) * State.flyVal
    end
end))

track(lp.CharacterAdded:Connect(function()
    task.wait(1)
    if State.fly then setFly(true) end
end))

-- noclip
track(RunService.Stepped:Connect(function()
    if not State.noclip then return end
    local c = lp.Character
    if not c then return end
    for _, p in ipairs(c:GetDescendants()) do
        if p:IsA("BasePart") and p.CanCollide then
            p.CanCollide = false
        end
    end
end))

-- pulo infinito
track(UIS.JumpRequest:Connect(function()
    if not State.ijump then return end
    local h = hum()
    if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
end))

-- anti afk
track(lp.Idled:Connect(function()
    if not State.antiafk then return end
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

-- fullbright
local origLight = {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    FogEnd = Lighting.FogEnd,
    GlobalShadows = Lighting.GlobalShadows,
    Ambient = Lighting.Ambient,
}

local function applyLight(on)
    State.fullbright = on
    if on then
        Lighting.Brightness = 2
        Lighting.ClockTime = 14
        Lighting.FogEnd = 1e6
        Lighting.GlobalShadows = false
        Lighting.Ambient = Color3.new(1, 1, 1)
    else
        for k, v in pairs(origLight) do
            pcall(function() Lighting[k] = v end)
        end
    end
end

track(RunService.RenderStepped:Connect(function()
    if State.fullbright then
        Lighting.ClockTime = 14
        Lighting.FogEnd = 1e6
    end
end))

-- esp
local espHolder = Instance.new("ScreenGui")
espHolder.Name = "XxXxEsp"
espHolder.ResetOnSpawn = false
mount(espHolder)

local espObjs = {}
local espConn

local function removeEsp(m)
    local o = espObjs[m]
    if not o then return end
    pcall(function() o.gui:Destroy() end)
    if o.hl then pcall(function() o.hl:Destroy() end) end
    espObjs[m] = nil
end

local function clearEsp()
    for m in pairs(espObjs) do removeEsp(m) end
end

local function addEsp(m, retry)
    if espObjs[m] or m == lp.Character then return end
    local isPlayer = Players:GetPlayerFromCharacter(m) ~= nil
    if isPlayer and not State.espPlayers then return end
    if not isPlayer and not State.espMobs then return end

    local part = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart or m:FindFirstChildWhichIsA("BasePart")
    if not part then
        if not retry then
            task.delay(0.5, function()
                if alive and m.Parent then addEsp(m, true) end
            end)
        end
        return
    end

    local color = isPlayer and Color3.fromRGB(80, 170, 255) or Color3.fromRGB(255, 80, 80)

    local gui = mk("BillboardGui", {
        Name = "XxXxTag", Adornee = part, AlwaysOnTop = true,
        Size = UDim2.fromOffset(140, 34), StudsOffset = Vector3.new(0, 3, 0),
    }, espHolder)

    local label = mk("TextLabel", {
        Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
        Text = m.Name, TextColor3 = color, TextStrokeTransparency = 0.3,
        Font = Enum.Font.GothamBold, TextSize = 12,
    }, gui)

    local hl
    if isPlayer then
        hl = mk("Highlight", {
            Adornee = m, FillTransparency = 0.7, OutlineColor = color, FillColor = color,
        }, espHolder)
    end

    espObjs[m] = { gui = gui, label = label, part = part, hl = hl }
end

local function considerInst(d)
    if d:IsA("Humanoid") and d.Parent and d.Parent:IsA("Model") then
        addEsp(d.Parent)
    end
end

local function refreshEsp()
    clearEsp()
    if espConn then
        pcall(function() espConn:Disconnect() end)
        espConn = nil
    end
    if State.espPlayers or State.espMobs then
        for _, d in ipairs(Workspace:GetDescendants()) do
            considerInst(d)
        end
        espConn = Workspace.DescendantAdded:Connect(function(d)
            task.defer(considerInst, d)
        end)
        track(espConn)
    end
end

task.spawn(function()
    while alive do
        task.wait(0.25)
        local r = root()
        for m, o in pairs(espObjs) do
            if not m:IsDescendantOf(Workspace) or not o.part:IsDescendantOf(Workspace) then
                removeEsp(m)
            elseif r then
                local h = m:FindFirstChildOfClass("Humanoid")
                local hp = h and (" [" .. math.floor(h.Health) .. "]") or ""
                o.label.Text = m.Name .. hp .. "\n" .. math.floor((o.part.Position - r.Position).Magnitude) .. "m"
            end
        end
    end
end)

-- itens (proximity prompts)
local prompts = {}

for _, d in ipairs(Workspace:GetDescendants()) do
    if d:IsA("ProximityPrompt") then prompts[d] = true end
end
track(Workspace.DescendantAdded:Connect(function(d)
    if d:IsA("ProximityPrompt") then prompts[d] = true end
end))
track(Workspace.DescendantRemoving:Connect(function(d)
    if prompts[d] then prompts[d] = nil end
end))

local function promptPos(p)
    local par = p.Parent
    if not par then return nil end
    if par:IsA("BasePart") then return par.Position end
    if par:IsA("Attachment") then return par.WorldPosition end
    if par:IsA("Model") then return par:GetPivot().Position end
    return nil
end

local warnedPrompt = false
task.spawn(function()
    while alive do
        task.wait(0.3)
        if State.collect then
            local r = root()
            if r then
                if not fireproximityprompt then
                    if not warnedPrompt then
                        warnedPrompt = true
                        notify("seu executor não tem fireproximityprompt.")
                    end
                else
                    for p in pairs(prompts) do
                        if p.Enabled then
                            local pos = promptPos(p)
                            if pos and (pos - r.Position).Magnitude <= State.range then
                                pcall(fireproximityprompt, p)
                            end
                        end
                    end
                end
            end
        end
    end
end)

local function tpNearestItem()
    local r = root()
    if not r then return end
    local best, bestD
    for p in pairs(prompts) do
        if p.Enabled then
            local pos = promptPos(p)
            if pos then
                local d = (pos - r.Position).Magnitude
                if d > 5 and (not bestD or d < bestD) then
                    best, bestD = pos, d
                end
            end
        end
    end
    if best then
        r.CFrame = CFrame.new(best + Vector3.new(0, 3, 0))
    else
        notify("nenhum item achado.")
    end
end

-- servidor
local function rejoin()
    pcall(function() TeleportService:Teleport(game.PlaceId, lp) end)
end

local function serverHop()
    local req = request or http_request or (syn and syn.request)
    if not req then notify("executor sem request.") return end
    local ok, body = pcall(function()
        return req({
            Url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100",
            Method = "GET",
        }).Body
    end)
    if not ok then notify("falhou ao buscar servidores.") return end
    local ok2, data = pcall(function() return HttpService:JSONDecode(body) end)
    if not ok2 or not data or not data.data then notify("falhou ao ler servidores.") return end
    for _, s in ipairs(data.data) do
        if s.id ~= game.JobId and s.playing < s.maxPlayers then
            pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, s.id, lp) end)
            return
        end
    end
    notify("nenhum servidor livre.")
end

-- limpeza
local function cleanup()
    alive = false
    pcall(function() setFly(false) end)
    local h = hum()
    if h then pcall(function() h.WalkSpeed = 16 end) end
    pcall(function() applyLight(false) end)
    clearEsp()
    for _, c in ipairs(conns) do
        pcall(function() c:Disconnect() end)
    end
    conns = {}
    for _, g in ipairs(guis) do
        pcall(function() g:Destroy() end)
    end
    guis = {}
end

if getgenv then getgenv().XxXxCleanup = cleanup end

-- intro
local function playIntro()
    local gui = mk("ScreenGui", {
        Name = "XxXxIntro", IgnoreGuiInset = true, ResetOnSpawn = false, DisplayOrder = 999999,
    })
    mount(gui)

    local bg = mk("Frame", {
        Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0,
    }, gui)

    local title = mk("TextLabel", {
        AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromScale(0.9, 0.3), BackgroundTransparency = 1,
        Text = "xX_Xx hub 99 noites", TextColor3 = Color3.new(1, 1, 1),
        TextScaled = true, Font = Enum.Font.GothamBlack, TextTransparency = 1,
    }, bg)

    local fadeIn = TweenService:Create(title, TweenInfo.new(1), { TextTransparency = 0 })
    fadeIn:Play()
    fadeIn.Completed:Wait()
    task.wait(2.5)

    local fadeText = TweenService:Create(title, TweenInfo.new(0.8), { TextTransparency = 1 })
    local fadeBg = TweenService:Create(bg, TweenInfo.new(0.8), { BackgroundTransparency = 1 })
    fadeText:Play()
    fadeBg:Play()
    fadeBg.Completed:Wait()
    gui:Destroy()
end

-- menu
local WHITE = Color3.new(1, 1, 1)
local GREEN = Color3.fromRGB(37, 211, 102)
local GREY = Color3.fromRGB(60, 60, 60)
local ROW = Color3.fromRGB(32, 32, 32)

local function buildMenu()
    local gui = mk("ScreenGui", { Name = "XxXxMenu", ResetOnSpawn = false, DisplayOrder = 100 })
    mount(gui)

    local main = mk("Frame", {
        AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
        Size = UDim2.fromOffset(330, 360), BackgroundColor3 = Color3.fromRGB(18, 18, 18),
        BorderSizePixel = 0,
    }, gui)
    corner(main, 10)

    local top = mk("Frame", {
        Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = Color3.fromRGB(28, 28, 28),
        BorderSizePixel = 0,
    }, main)
    corner(top, 10)

    mk("TextLabel", {
        Size = UDim2.new(1, -50, 1, 0), Position = UDim2.fromOffset(10, 0),
        BackgroundTransparency = 1, Text = NAME, TextColor3 = WHITE,
        Font = Enum.Font.GothamBold, TextSize = 15, TextXAlignment = Enum.TextXAlignment.Left,
    }, top)

    local closeBtn = mk("TextButton", {
        AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -6, 0.5, 0),
        Size = UDim2.fromOffset(26, 24), BackgroundColor3 = Color3.fromRGB(200, 60, 60),
        Text = "X", TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 14,
        BorderSizePixel = 0,
    }, top)
    corner(closeBtn, 6)
    closeBtn.MouseButton1Click:Connect(cleanup)

    -- arrastar
    local dragging, dragStart, startPos
    top.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = i.Position
            startPos = main.Position
        end
    end)
    track(UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            local d = i.Position - dragStart
            main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
        end
    end))
    track(UIS.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end))

    -- botão flutuante pra esconder/mostrar
    local float = mk("TextButton", {
        Position = UDim2.fromOffset(10, 100), Size = UDim2.fromOffset(44, 44),
        BackgroundColor3 = Color3.fromRGB(18, 18, 18), Text = "xX", TextColor3 = WHITE,
        Font = Enum.Font.GothamBlack, TextSize = 16, BorderSizePixel = 0,
    }, gui)
    corner(float, 22)
    float.MouseButton1Click:Connect(function() main.Visible = not main.Visible end)

    -- abas
    local tabBar = mk("Frame", {
        Position = UDim2.fromOffset(6, 40), Size = UDim2.new(1, -12, 0, 28), BackgroundTransparency = 1,
    }, main)
    local tl = Instance.new("UIListLayout")
    tl.FillDirection = Enum.FillDirection.Horizontal
    tl.Padding = UDim.new(0, 4)
    tl.Parent = tabBar

    local pageHolder = mk("Frame", {
        Position = UDim2.fromOffset(6, 74), Size = UDim2.new(1, -12, 1, -80), BackgroundTransparency = 1,
    }, main)

    local pages, tabs = {}, {}
    local function newPage(name)
        local btn = mk("TextButton", {
            Size = UDim2.new(0.25, -3, 1, 0), BackgroundColor3 = GREY, Text = name,
            TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 12, BorderSizePixel = 0,
        }, tabBar)
        corner(btn, 6)

        local page = mk("ScrollingFrame", {
            Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0,
            ScrollBarThickness = 3, AutomaticCanvasSize = Enum.AutomaticSize.Y,
            CanvasSize = UDim2.new(), Visible = false,
        }, pageHolder)
        local ll = Instance.new("UIListLayout")
        ll.Padding = UDim.new(0, 6)
        ll.Parent = page

        pages[name], tabs[name] = page, btn
        btn.MouseButton1Click:Connect(function()
            for n, p in pairs(pages) do
                p.Visible = (n == name)
                tabs[n].BackgroundColor3 = (n == name) and GREEN or GREY
                tabs[n].TextColor3 = (n == name) and Color3.new(0, 0, 0) or WHITE
            end
        end)
        return page
    end

    local function addToggle(page, text, default, cb)
        local b = mk("TextButton", {
            Size = UDim2.new(1, -6, 0, 34), BackgroundColor3 = ROW, Text = "",
            AutoButtonColor = false, BorderSizePixel = 0,
        }, page)
        corner(b, 8)
        mk("TextLabel", {
            Size = UDim2.new(1, -60, 1, 0), Position = UDim2.fromOffset(10, 0),
            BackgroundTransparency = 1, Text = text, TextColor3 = WHITE,
            Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left,
        }, b)
        local track_ = mk("Frame", {
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
            Size = UDim2.fromOffset(34, 18), BackgroundColor3 = GREY, BorderSizePixel = 0,
        }, b)
        corner(track_, 9)
        local knob = mk("Frame", {
            Size = UDim2.fromOffset(14, 14), Position = UDim2.fromOffset(2, 2),
            BackgroundColor3 = WHITE, BorderSizePixel = 0,
        }, track_)
        corner(knob, 7)

        local on = default
        local function render()
            track_.BackgroundColor3 = on and GREEN or GREY
            knob.Position = on and UDim2.fromOffset(18, 2) or UDim2.fromOffset(2, 2)
        end
        render()
        b.MouseButton1Click:Connect(function()
            on = not on
            render()
            cb(on)
        end)
    end

    local function addInput(page, text, default, cb)
        local row = mk("Frame", {
            Size = UDim2.new(1, -6, 0, 34), BackgroundColor3 = ROW, BorderSizePixel = 0,
        }, page)
        corner(row, 8)
        mk("TextLabel", {
            Size = UDim2.new(1, -90, 1, 0), Position = UDim2.fromOffset(10, 0),
            BackgroundTransparency = 1, Text = text, TextColor3 = WHITE,
            Font = Enum.Font.Gotham, TextSize = 13, TextXAlignment = Enum.TextXAlignment.Left,
        }, row)
        local box = mk("TextBox", {
            AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0),
            Size = UDim2.fromOffset(70, 24), BackgroundColor3 = GREY, Text = tostring(default),
            TextColor3 = WHITE, Font = Enum.Font.Gotham, TextSize = 13, ClearTextOnFocus = false,
            BorderSizePixel = 0,
        }, row)
        corner(box, 6)
        box.FocusLost:Connect(function()
            local n = tonumber(box.Text)
            if n then
                cb(n)
            else
                box.Text = tostring(default)
            end
        end)
    end

    local function addButton(page, text, cb, color)
        local b = mk("TextButton", {
            Size = UDim2.new(1, -6, 0, 34), BackgroundColor3 = color or ROW, Text = text,
            TextColor3 = (color == GREEN) and Color3.new(0, 0, 0) or WHITE,
            Font = Enum.Font.GothamBold, TextSize = 13, BorderSizePixel = 0,
        }, page)
        corner(b, 8)
        b.MouseButton1Click:Connect(cb)
    end

    -- aba: player
    local pPlayer = newPage("player")
    addToggle(pPlayer, "velocidade", false, function(v)
        State.speed = v
        if not v then
            local h = hum()
            if h then h.WalkSpeed = 16 end
        end
    end)
    addInput(pPlayer, "valor da velocidade", State.speedVal, function(n) State.speedVal = math.clamp(n, 1, 300) end)
    addToggle(pPlayer, "voar (E sobe, Q desce)", false, setFly)
    addInput(pPlayer, "velocidade do voo", State.flyVal, function(n) State.flyVal = math.clamp(n, 1, 300) end)
    addToggle(pPlayer, "noclip", false, function(v) State.noclip = v end)
    addToggle(pPlayer, "pulo infinito", false, function(v) State.ijump = v end)

    -- aba: visual
    local pVisual = newPage("visual")
    addToggle(pVisual, "esp jogadores", false, function(v)
        State.espPlayers = v
        refreshEsp()
    end)
    addToggle(pVisual, "esp mobs / npcs", false, function(v)
        State.espMobs = v
        refreshEsp()
    end)
    addToggle(pVisual, "fullbright (sem escuro)", false, applyLight)

    -- aba: farm
    local pFarm = newPage("farm")
    addToggle(pFarm, "auto coletar perto", false, function(v) State.collect = v end)
    addInput(pFarm, "alcance (studs)", State.range, function(n) State.range = math.clamp(n, 5, 200) end)
    addButton(pFarm, "ir pro item mais perto", tpNearestItem)

    -- aba: misc
    local pMisc = newPage("misc")
    addButton(pMisc, "entrar no grupo do zap", copyLink, GREEN)
    addToggle(pMisc, "anti afk", true, function(v) State.antiafk = v end)
    addButton(pMisc, "rejoin", rejoin)
    addButton(pMisc, "trocar de servidor", serverHop)

    -- abre na primeira aba
    pages["player"].Visible = true
    tabs["player"].BackgroundColor3 = GREEN
    tabs["player"].TextColor3 = Color3.new(0, 0, 0)
end

playIntro()
buildMenu()
