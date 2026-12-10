--[[
  xX_Xx hub 99 noites — Painel
  Crédito: tubers93
]]

local NOME = "xX_Xx hub 99 noites"
local LINK_ZAP = "https://chat.whatsapp.com/DZunKk5EcLA0N8y2EMYaEt?s=cl&p=a&iam=2"

local function svc(nome: string)
	local ok, s = pcall(game.GetService, game, nome)
	if not ok then
		return nil
	end
	if cloneref then
		local ok2, c = pcall(cloneref, s)
		if ok2 and c then
			return c
		end
	end
	return s
end

local Players = svc("Players")
local RunService = svc("RunService")
local UserInputService = svc("UserInputService")
local TweenService = svc("TweenService")
local StarterGui = svc("StarterGui")
local HttpService = svc("HttpService")
local TeleportService = svc("TeleportService")
local VirtualUser = svc("VirtualUser")
local CoreGui = svc("CoreGui")
local Workspace = svc("Workspace")

local LocalPlayer = Players.LocalPlayer

-- limpa execução anterior
local genv = (getgenv and getgenv()) or _G
if genv.xXHubLimpar then
	pcall(genv.xXHubLimpar)
end

----------------------------------------------------------------------------
-- ESTADO
----------------------------------------------------------------------------
local estado = {
	velocidade = 16,
	pulo = 50,
	hitbox = 2,
	velVoo = 60,
	noclip = false,
	voar = false,
	antiAfk = false,
	esp = false,
	puloInfinito = false,
	girar = false,
	gravidadeBaixa = false,
	mexeuVel = false,
	mexeuPulo = false,
}

local rodando = true
local conexoes = {}
local function conectar(sinal, fn)
	local c = sinal:Connect(fn)
	table.insert(conexoes, c)
	return c
end

local gravidadeOriginal = Workspace.Gravity
local partesNoclip = setmetatable({}, { __mode = "k" })
local hitboxOriginal = setmetatable({}, { __mode = "k" })
local voo = { bv = nil, bg = nil }

local function personagem()
	return LocalPlayer.Character
end
local function humanoide()
	local c = personagem()
	return c and c:FindFirstChildOfClass("Humanoid")
end
local function raiz()
	local c = personagem()
	return c and c:FindFirstChild("HumanoidRootPart")
end

local function notificar(texto: string)
	pcall(function()
		StarterGui:SetCore("SendNotification", { Title = NOME, Text = texto, Duration = 4 })
	end)
end

----------------------------------------------------------------------------
-- DESIGN (igual ao print)
----------------------------------------------------------------------------
local COR_FUNDO = Color3.fromRGB(0, 0, 0)
local COR_BOTAO = Color3.fromRGB(27, 27, 27)
local COR_TEXTO = Color3.fromRGB(235, 205, 205)
local COR_TEXTO_ABA = Color3.fromRGB(190, 152, 152)
local COR_ATIVO = Color3.fromRGB(170, 0, 0)
local BRANCO = Color3.fromRGB(255, 255, 255)
local FONTE = Enum.Font.Code
local ALTURA = 42
local ALTURA_ABA = 44

local function canto(obj: Instance, raio: number)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, raio)
	c.Parent = obj
	return c
end

local gui = Instance.new("ScreenGui")
gui.Name = "xx_painel"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.DisplayOrder = 50
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local okPai = pcall(function()
	gui.Parent = (gethui and gethui()) or CoreGui
end)
if not okPai or not gui.Parent then
	gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local janela = Instance.new("Frame")
janela.Name = "janela"
janela.AnchorPoint = Vector2.new(0.5, 0.5)
janela.Position = UDim2.fromScale(0.5, 0.5)
janela.Size = UDim2.fromScale(0.62, 0.8)
janela.BackgroundColor3 = COR_FUNDO
janela.BorderSizePixel = 0
janela.Parent = gui
canto(janela, 18)
do
	local borda = Instance.new("UIStroke")
	borda.Color = Color3.fromRGB(38, 38, 38)
	borda.Thickness = 1
	borda.Parent = janela
	local limite = Instance.new("UISizeConstraint")
	limite.MaxSize = Vector2.new(780, 440)
	limite.Parent = janela
end

-- alça de arrastar (a pílula cinza no canto superior)
local alca = Instance.new("TextButton")
alca.Text = ""
alca.AutoButtonColor = false
alca.BackgroundTransparency = 1
alca.AnchorPoint = Vector2.new(1, 0)
alca.Position = UDim2.new(1, -14, 0, 0)
alca.Size = UDim2.fromOffset(70, 18)
alca.Parent = janela
do
	local pilula = Instance.new("Frame")
	pilula.AnchorPoint = Vector2.new(0.5, 0)
	pilula.Position = UDim2.new(0.5, 0, 0, 3)
	pilula.Size = UDim2.fromOffset(36, 5)
	pilula.BackgroundColor3 = Color3.fromRGB(95, 95, 95)
	pilula.BorderSizePixel = 0
	pilula.Parent = alca
	canto(pilula, 3)
end

local arrastando, inicioToque, inicioPos = false, nil, nil
conectar(alca.InputBegan, function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		arrastando = true
		inicioToque = i.Position
		inicioPos = janela.Position
		i.Changed:Connect(function()
			if i.UserInputState == Enum.UserInputState.End then
				arrastando = false
			end
		end)
	end
end)
conectar(UserInputService.InputChanged, function(i)
	if arrastando and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
		local d = i.Position - inicioToque
		janela.Position = UDim2.new(inicioPos.X.Scale, inicioPos.X.Offset + d.X, inicioPos.Y.Scale, inicioPos.Y.Offset + d.Y)
	end
end)

-- áreas: conteúdo à esquerda, abas à direita
local areaConteudo = Instance.new("Frame")
areaConteudo.BackgroundTransparency = 1
areaConteudo.Position = UDim2.new(0, 8, 0, 20)
areaConteudo.Size = UDim2.new(0.76, -8, 1, -28)
areaConteudo.ClipsDescendants = true
areaConteudo.Parent = janela

local barraAbas = Instance.new("ScrollingFrame")
barraAbas.BackgroundTransparency = 1
barraAbas.BorderSizePixel = 0
barraAbas.Position = UDim2.new(0.78, 0, 0, 20)
barraAbas.Size = UDim2.new(0.22, -8, 1, -28)
barraAbas.ScrollBarThickness = 0
barraAbas.AutomaticCanvasSize = Enum.AutomaticSize.Y
barraAbas.CanvasSize = UDim2.new()
barraAbas.Parent = janela
do
	local l = Instance.new("UIListLayout")
	l.Padding = UDim.new(0, 8)
	l.SortOrder = Enum.SortOrder.LayoutOrder
	l.Parent = barraAbas
end

----------------------------------------------------------------------------
-- COMPONENTES
----------------------------------------------------------------------------
local function efeitoToque(b: GuiButton)
	conectar(b.MouseButton1Down, function()
		b.TextTransparency = 0.35
	end)
	local function soltar()
		b.TextTransparency = 0
	end
	conectar(b.MouseButton1Up, soltar)
	conectar(b.MouseLeave, soltar)
end

local function botao(pai: Instance, texto: string)
	local b = Instance.new("TextButton")
	b.AutoButtonColor = false
	b.BackgroundColor3 = COR_BOTAO
	b.BorderSizePixel = 0
	b.Font = FONTE
	b.TextSize = 17
	b.TextColor3 = COR_TEXTO
	b.Text = texto
	b.Size = UDim2.new(1, 0, 0, ALTURA)
	b.Parent = pai
	canto(b, 10)
	efeitoToque(b)
	return b
end

local function rotulo(pai: Instance, texto: string)
	local t = Instance.new("TextLabel")
	t.BackgroundColor3 = COR_BOTAO
	t.BorderSizePixel = 0
	t.Font = FONTE
	t.TextSize = 17
	t.TextColor3 = COR_TEXTO
	t.Text = texto
	t.Size = UDim2.new(1, 0, 0, ALTURA)
	t.Parent = pai
	canto(t, 10)
	return t
end

local paginas = {}
local botoesAba = {}
local atualizadores = {}

local function novaPagina(nome: string)
	local p = Instance.new("ScrollingFrame")
	p.Name = nome
	p.BackgroundTransparency = 1
	p.BorderSizePixel = 0
	p.Size = UDim2.fromScale(1, 1)
	p.ScrollBarThickness = 2
	p.ScrollBarImageColor3 = Color3.fromRGB(80, 80, 80)
	p.AutomaticCanvasSize = Enum.AutomaticSize.Y
	p.CanvasSize = UDim2.new()
	p.Visible = false
	p.Parent = areaConteudo
	local l = Instance.new("UIListLayout")
	l.Padding = UDim.new(0, 10)
	l.SortOrder = Enum.SortOrder.LayoutOrder
	l.Parent = p
	local pad = Instance.new("UIPadding")
	pad.PaddingBottom = UDim.new(0, 8)
	pad.PaddingRight = UDim.new(0, 4)
	pad.Parent = p
	paginas[nome] = p
	return p
end

local function abrir(nome: string)
	for n, p in pairs(paginas) do
		p.Visible = (n == nome)
	end
	for n, b in pairs(botoesAba) do
		local ativo = (n == nome)
		b.BackgroundColor3 = ativo and COR_ATIVO or COR_BOTAO
		b.TextColor3 = ativo and BRANCO or COR_TEXTO_ABA
	end
end

local ordemAba = 0
local function novaAba(nome: string)
	ordemAba += 1
	local b = Instance.new("TextButton")
	b.AutoButtonColor = false
	b.BackgroundColor3 = COR_BOTAO
	b.BorderSizePixel = 0
	b.Font = FONTE
	b.TextSize = 15
	b.TextColor3 = COR_TEXTO_ABA
	b.Text = nome
	b.TextWrapped = true
	b.LayoutOrder = ordemAba
	b.Size = UDim2.new(1, 0, 0, ALTURA_ABA)
	b.Parent = barraAbas
	canto(b, 12)
	conectar(b.Activated, function()
		abrir(nome)
	end)
	botoesAba[nome] = b
	return novaPagina(nome)
end

local function criarToggle(pagina: Instance, texto: string, chave: string, aoMudar)
	local b = botao(pagina, "")
	local function atualizar()
		local ligado = estado[chave]
		b.Text = texto .. ": " .. (ligado and "ON" or "OFF")
		b.BackgroundColor3 = ligado and COR_ATIVO or COR_BOTAO
		b.TextColor3 = ligado and BRANCO or COR_TEXTO
	end
	conectar(b.Activated, function()
		estado[chave] = not estado[chave]
		atualizar()
		if aoMudar then
			task.spawn(aoMudar, estado[chave])
		end
	end)
	atualizar()
	return b
end

local pressionado = {}
local function aoSegurar(b: GuiButton, fn)
	conectar(b.MouseButton1Down, function()
		local id = {}
		pressionado[b] = id
		fn()
		task.delay(0.4, function()
			while pressionado[b] == id and rodando do
				fn()
				task.wait(0.08)
			end
		end)
	end)
	local function soltar()
		pressionado[b] = nil
	end
	conectar(b.InputEnded, function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
			soltar()
		end
	end)
	conectar(b.MouseLeave, soltar)
end

local function criarPasso(pagina: Instance, nome: string, chave: string, passo: number, minimo: number, maximo: number, aoMudar)
	local rot = rotulo(pagina, "")
	local function atualizar()
		rot.Text = nome .. ": " .. tostring(estado[chave])
	end
	local linha = Instance.new("Frame")
	linha.BackgroundTransparency = 1
	linha.Size = UDim2.new(1, 0, 0, ALTURA)
	linha.Parent = pagina

	local menos = botao(linha, "-")
	menos.Size = UDim2.new(0.5, -6, 1, 0)
	local mais = botao(linha, "+")
	mais.Size = UDim2.new(0.5, -6, 1, 0)
	mais.Position = UDim2.new(0.5, 6, 0, 0)

	local function mudar(delta: number)
		estado[chave] = math.clamp(estado[chave] + delta, minimo, maximo)
		atualizar()
		if aoMudar then
			aoMudar(estado[chave])
		end
	end
	aoSegurar(menos, function()
		mudar(-passo)
	end)
	aoSegurar(mais, function()
		mudar(passo)
	end)
	atualizar()
	table.insert(atualizadores, atualizar)
end

----------------------------------------------------------------------------
-- FUNÇÕES
----------------------------------------------------------------------------
-- voar
local function pararVoo()
	if voo.bv then
		pcall(function()
			voo.bv:Destroy()
		end)
	end
	if voo.bg then
		pcall(function()
			voo.bg:Destroy()
		end)
	end
	voo.bv, voo.bg = nil, nil
	local h = humanoide()
	if h then
		h.PlatformStand = false
	end
end

local function iniciarVoo()
	local r, h = raiz(), humanoide()
	if not r or not h then
		return
	end
	local bv = Instance.new("BodyVelocity")
	bv.MaxForce = Vector3.new(1e9, 1e9, 1e9)
	bv.Velocity = Vector3.zero
	bv.Parent = r
	local bg = Instance.new("BodyGyro")
	bg.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
	bg.P = 9e4
	bg.CFrame = r.CFrame
	bg.Parent = r
	voo.bv, voo.bg = bv, bg
	h.PlatformStand = true
end

local function atualizarVoo()
	local r, h, cam = raiz(), humanoide(), Workspace.CurrentCamera
	if not (r and h and cam) then
		return
	end
	if not (voo.bv and voo.bv.Parent) then
		pararVoo()
		iniciarVoo()
		if not voo.bv then
			return
		end
	end
	local rel = cam.CFrame:VectorToObjectSpace(h.MoveDirection)
	voo.bv.Velocity = (cam.CFrame.RightVector * rel.X + cam.CFrame.LookVector * -rel.Z) * estado.velVoo
	voo.bg.CFrame = cam.CFrame
end

-- noclip
local function restaurarNoclip()
	for p in pairs(partesNoclip) do
		pcall(function()
			p.CanCollide = true
		end)
	end
	table.clear(partesNoclip)
end

conectar(RunService.Stepped, function()
	if not estado.noclip then
		return
	end
	local c = personagem()
	if not c then
		return
	end
	for _, p in ipairs(c:GetDescendants()) do
		if p:IsA("BasePart") and p.CanCollide then
			p.CanCollide = false
			partesNoclip[p] = true
		end
	end
end)

-- hitbox
local function restaurarHitbox()
	for r, tam in pairs(hitboxOriginal) do
		pcall(function()
			r.Size = tam
			r.Transparency = 1
		end)
	end
	table.clear(hitboxOriginal)
end

local function aplicarHitbox()
	for _, jog in ipairs(Players:GetPlayers()) do
		if jog ~= LocalPlayer and jog.Character then
			local r = jog.Character:FindFirstChild("HumanoidRootPart")
			if r then
				if estado.hitbox > 2 then
					local t = estado.hitbox
					if r.Size.X ~= t then
						if not hitboxOriginal[r] then
							hitboxOriginal[r] = r.Size
						end
						r.Size = Vector3.new(t, t, t)
						r.Transparency = 0.7
						r.CanCollide = false
					end
				elseif hitboxOriginal[r] then
					r.Size = hitboxOriginal[r]
					r.Transparency = 1
					hitboxOriginal[r] = nil
				end
			end
		end
	end
end

-- murder mystery: papéis
local rotuloAssassino, rotuloXerife
local function papel(jog)
	local c = jog.Character
	local mochila = jog:FindFirstChildOfClass("Backpack")
	local function tem(n)
		return (c and c:FindFirstChild(n)) or (mochila and mochila:FindFirstChild(n))
	end
	if tem("Knife") then
		return "assassino", Color3.fromRGB(255, 40, 40)
	end
	if tem("Gun") then
		return "xerife", Color3.fromRGB(60, 120, 255)
	end
	return "inocente", Color3.fromRGB(60, 220, 100)
end

local function removerEsp()
	for _, jog in ipairs(Players:GetPlayers()) do
		local c = jog.Character
		local h = c and c:FindFirstChild("xxESP")
		if h then
			h:Destroy()
		end
	end
end

local function atualizarEsp()
	local assassino, xerife = "?", "?"
	for _, jog in ipairs(Players:GetPlayers()) do
		if jog ~= LocalPlayer then
			local nomePapel, cor = papel(jog)
			if nomePapel == "assassino" then
				assassino = jog.DisplayName
			elseif nomePapel == "xerife" then
				xerife = jog.DisplayName
			end
			local c = jog.Character
			if estado.esp and c then
				local h = c:FindFirstChild("xxESP")
				if not h then
					h = Instance.new("Highlight")
					h.Name = "xxESP"
					h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					h.FillTransparency = 0.5
					h.OutlineTransparency = 0
					h.Parent = c
				end
				h.FillColor = cor
				h.OutlineColor = cor
			end
		end
	end
	if rotuloAssassino then
		rotuloAssassino.Text = "Assassino: " .. assassino
	end
	if rotuloXerife then
		rotuloXerife.Text = "Xerife: " .. xerife
	end
end

-- servidor
local function pedido(args)
	local f = request or http_request or (syn and syn.request)
	if f then
		return f(args)
	end
end

local function trocarServidor()
	notificar("Procurando servidor...")
	local ok = pcall(function()
		local url = ("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100"):format(game.PlaceId)
		local resp = pedido({ Url = url, Method = "GET" })
		local dados = HttpService:JSONDecode(resp.Body)
		local lista = {}
		for _, s in ipairs(dados.data or {}) do
			if s.id ~= game.JobId and s.playing < s.maxPlayers then
				table.insert(lista, s.id)
			end
		end
		if #lista > 0 then
			TeleportService:TeleportToPlaceInstance(game.PlaceId, lista[math.random(#lista)], LocalPlayer)
		else
			notificar("Nenhum servidor livre encontrado")
		end
	end)
	if not ok then
		notificar("Falha ao trocar de servidor")
	end
end

-- laço principal
conectar(RunService.Heartbeat, function()
	local h = humanoide()
	if h then
		if estado.mexeuVel and h.WalkSpeed ~= estado.velocidade then
			h.WalkSpeed = estado.velocidade
		end
		if estado.mexeuPulo then
			if not h.UseJumpPower then
				h.UseJumpPower = true
			end
			if h.JumpPower ~= estado.pulo then
				h.JumpPower = estado.pulo
			end
		end
	end
	if estado.voar then
		atualizarVoo()
	end
	if estado.girar then
		local r = raiz()
		if r then
			r.CFrame = r.CFrame * CFrame.Angles(0, math.rad(25), 0)
		end
	end
end)

conectar(UserInputService.JumpRequest, function()
	if estado.puloInfinito then
		local h = humanoide()
		if h then
			h:ChangeState(Enum.HumanoidStateType.Jumping)
		end
	end
end)

conectar(LocalPlayer.Idled, function()
	if estado.antiAfk then
		pcall(function()
			VirtualUser:CaptureController()
			VirtualUser:ClickButton2(Vector2.new())
		end)
	end
end)

task.spawn(function()
	while rodando do
		pcall(aplicarHitbox)
		pcall(atualizarEsp)
		task.wait(0.4)
	end
end)

----------------------------------------------------------------------------
-- ABAS
----------------------------------------------------------------------------
-- Jogador
local pJogador = novaAba("Jogador")
criarPasso(pJogador, "Velocidade", "velocidade", 2, 0, 200, function()
	estado.mexeuVel = true
end)
criarPasso(pJogador, "Pulo", "pulo", 5, 0, 300, function()
	estado.mexeuPulo = true
end)
criarPasso(pJogador, "Tamanho da Hitbox", "hitbox", 1, 2, 60)
criarToggle(pJogador, "Noclip", "noclip", function(ligado)
	if not ligado then
		restaurarNoclip()
	end
end)
criarToggle(pJogador, "Voar", "voar", function(ligado)
	if ligado then
		iniciarVoo()
	else
		pararVoo()
	end
end)
criarPasso(pJogador, "Velocidade do voo", "velVoo", 10, 10, 300)

-- Pessoas
local pPessoas = novaAba("Pessoas")
local function reconstruirPessoas()
	for _, f in ipairs(pPessoas:GetChildren()) do
		if f:IsA("GuiObject") then
			f:Destroy()
		end
	end
	rotulo(pPessoas, "Toque para teleportar")
	for _, jog in ipairs(Players:GetPlayers()) do
		if jog ~= LocalPlayer then
			local b = botao(pPessoas, jog.DisplayName .. " (@" .. jog.Name .. ")")
			b.TextTruncate = Enum.TextTruncate.AtEnd
			conectar(b.Activated, function()
				local alvo = jog.Character and jog.Character:FindFirstChild("HumanoidRootPart")
				local r = raiz()
				if alvo and r then
					r.CFrame = alvo.CFrame * CFrame.new(0, 0, 3)
				else
					notificar("Jogador sem personagem")
				end
			end)
		end
	end
end
reconstruirPessoas()
conectar(Players.PlayerAdded, function()
	task.wait(0.2)
	reconstruirPessoas()
end)
conectar(Players.PlayerRemoving, function()
	task.defer(reconstruirPessoas)
end)

-- Scripts
local pScripts = novaAba("Scripts")
criarToggle(pScripts, "Anti-AFK", "antiAfk")
conectar(botao(pScripts, "Reentrar no servidor").Activated, function()
	pcall(function()
		TeleportService:Teleport(game.PlaceId, LocalPlayer)
	end)
end)
conectar(botao(pScripts, "Trocar de servidor").Activated, function()
	task.spawn(trocarServidor)
end)
conectar(botao(pScripts, "Copiar link do grupo (WhatsApp)").Activated, function()
	local ok = pcall(function()
		(setclipboard or toclipboard)(LINK_ZAP)
	end)
	notificar(ok and "Link do grupo copiado" or "Seu executor não copia para a área de transferência")
end)

-- Murder Mystery
local pMM = novaAba("Murder Mystery")
criarToggle(pMM, "ESP de jogadores", "esp", function(ligado)
	if not ligado then
		removerEsp()
	end
end)
rotuloAssassino = rotulo(pMM, "Assassino: ?")
rotuloXerife = rotulo(pMM, "Xerife: ?")

-- Coisas legais
local pLegais = novaAba("Coisas legais👍💪")
criarToggle(pLegais, "Pulo infinito", "puloInfinito")
criarToggle(pLegais, "Girar", "girar")
criarToggle(pLegais, "Gravidade baixa", "gravidadeBaixa", function(ligado)
	Workspace.Gravity = ligado and 60 or gravidadeOriginal
end)

-- Configurar
local pConfig = novaAba("Configurar")
local function descarregar()
	rodando = false
	estado.voar, estado.noclip, estado.esp = false, false, false
	pcall(pararVoo)
	pcall(restaurarNoclip)
	pcall(restaurarHitbox)
	pcall(removerEsp)
	pcall(function()
		Workspace.Gravity = gravidadeOriginal
	end)
	for _, c in ipairs(conexoes) do
		pcall(function()
			c:Disconnect()
		end)
	end
	pcall(function()
		gui:Destroy()
	end)
	genv.xXHubLimpar = nil
end
genv.xXHubLimpar = descarregar

conectar(botao(pConfig, "Resetar valores").Activated, function()
	estado.velocidade, estado.pulo, estado.hitbox, estado.velVoo = 16, 50, 2, 60
	estado.mexeuVel, estado.mexeuPulo = false, false
	local h = humanoide()
	if h then
		h.WalkSpeed = 16
		h.JumpPower = 50
	end
	for _, f in ipairs(atualizadores) do
		f()
	end
	notificar("Valores resetados")
end)
conectar(botao(pConfig, "Ocultar painel").Activated, function()
	janela.Visible = false
end)
conectar(botao(pConfig, "Descarregar script").Activated, descarregar)

-- botão flutuante para mostrar/ocultar
local flutuante = Instance.new("TextButton")
flutuante.AutoButtonColor = false
flutuante.AnchorPoint = Vector2.new(0.5, 0)
flutuante.Position = UDim2.new(0.5, 0, 0, 6)
flutuante.Size = UDim2.fromOffset(44, 30)
flutuante.BackgroundColor3 = COR_BOTAO
flutuante.BorderSizePixel = 0
flutuante.Font = FONTE
flutuante.TextSize = 15
flutuante.TextColor3 = COR_ATIVO
flutuante.Text = "xX"
flutuante.Parent = gui
canto(flutuante, 10)
conectar(flutuante.Activated, function()
	janela.Visible = not janela.Visible
end)

abrir("Jogador")
notificar("Painel carregado")
