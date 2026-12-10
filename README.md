--[[
  xX_Xx hub 99 noites — Loader
  Crédito: tubers93
]]

-- coloque aqui o ID do seu logo, ex: "rbxassetid://123456789" (nil = logo padrão do loader)
local ICONE = nil

local NOME = "xX_Xx hub 99 noites"

-- MODO DEBUG: defina como true para ativar a saída detalhada de depuração
local DEBUG_MODE = shared.VoidwareLoadingDebug or false

-- Função auxiliar de debug
local function debugLog(...)
	if DEBUG_MODE then
		local args = { ... }
		local msg = table.concat(args, " ")
		warn("[DEBUG] " .. msg)
		pcall(function()
			if not isfolder("xx_debug") then
				makefolder("xx_debug")
			end
			local debugFile = "xx_debug/debug_log.txt"
			local current = isfile(debugFile) and readfile(debugFile) or ""
			local timestamp = os.date("%Y-%m-%d %H:%M:%S")
			writefile(debugFile, current .. string.format("[%s] %s\n", timestamp, msg))
		end)
	end
end

repeat
	task.wait()
until game:IsLoaded()

debugLog("Script iniciado. ID do jogo: " .. tostring(game.GameId))

----------------------------------------------------------------------------
-- LIMPEZA DE MARCA + TEMA PRETO (varre a interface do loader e do script)
----------------------------------------------------------------------------
local CoreGui = game:GetService("CoreGui")
local StarterGui = game:GetService("StarterGui")

local function ci(palavra: string): string
	return (palavra:gsub("%a", function(c)
		return "[" .. c:upper() .. c:lower() .. "]"
	end))
end

local DICIONARIO = {
	combat = "Combate", blatant = "Descarado", render = "Visual", visuals = "Visuais",
	visual = "Visual", utility = "Utilidades", utilities = "Utilidades", world = "Mundo",
	inventory = "Inventário", minigames = "Minijogos", minigame = "Minijogo",
	legit = "Legítimo", misc = "Diversos", miscellaneous = "Diversos", main = "Principal",
	player = "Jogador", players = "Jogadores", movement = "Movimento",
	settings = "Configurações", setting = "Configuração", config = "Configuração",
	configs = "Configurações", profiles = "Perfis", profile = "Perfil", friends = "Amigos",
	targets = "Alvos", teleport = "Teleporte", teleports = "Teleportes", credits = "Créditos",
	home = "Início", general = "Geral", scripts = "Scripts", game = "Jogo", server = "Servidor",
	search = "Pesquisar", enabled = "Ativado", disabled = "Desativado", toggle = "Alternar",
	keybind = "Tecla", reset = "Redefinir", save = "Salvar", load = "Carregar",
	close = "Fechar", back = "Voltar", extra = "Extras", extras = "Extras", other = "Outros",
	items = "Itens", tools = "Ferramentas", exploits = "Exploits", exploit = "Exploit",
}

local function traduzir(s: string): string
	local limpo = s:match("^%s*(.-)%s*$") or s
	return DICIONARIO[limpo:lower()] or s
end

local P_VAPE_VOID = ci("vape") .. "%s*" .. ci("voidware")
local P_VOID = ci("voidware")
local P_VW = "%f[%a][Vv][Ww]%f[%A]"

local function limparTexto(s)
	if type(s) ~= "string" then
		return s
	end
	local r = s
	r = (r:gsub(P_VAPE_VOID, NOME))
	r = (r:gsub(P_VOID, NOME))
	r = (r:gsub(P_VW, "xX"))
	r = traduzir(r)
	return r
end

local BRANCO = Color3.fromRGB(235, 235, 235)
local CINZA = Color3.fromRGB(60, 60, 60)
local VERMELHO = Color3.fromRGB(220, 30, 30)

local NOMES_INFO = { information = true, info = true, ["informação"] = true, ["informacao"] = true }

local ocultos = {}
local function ocultar(g: Instance)
	if not g:IsA("GuiObject") then
		return
	end
	if g.Visible then
		g.Visible = false
	end
	if not ocultos[g] then
		ocultos[g] = true
		g:GetPropertyChangedSignal("Visible"):Connect(function()
			if g.Visible then
				g.Visible = false
			end
		end)
	end
end

local function esconderAba(obj: Instance)
	local alvo = obj
	if not obj:IsA("GuiButton") then
		local p = obj.Parent
		for _ = 1, 3 do
			if p and p:IsA("GuiButton") then
				alvo = p
				break
			end
			p = p and p.Parent
		end
		if alvo == obj and obj.Parent and obj.Parent:IsA("GuiObject") and #obj.Parent:GetChildren() <= 4 then
			alvo = obj.Parent
		end
	end
	ocultar(alvo)
	ocultar(obj)
end

local function ehRosa(c: Color3): boolean
	local h, s, v = c:ToHSV()
	if s < 0.12 or v < 0.15 then
		return false
	end
	return h >= 0.70
end

local function escurecer(c: Color3): Color3
	local _, _, v = c:ToHSV()
	return Color3.fromHSV(0, 0, v * 0.12)
end

local function aplicar(obj: Instance)
	pcall(function()
		if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
			local novo = limparTexto(obj.Text)
			if novo ~= obj.Text then
				obj.Text = novo
			end
			if ehRosa(obj.TextColor3) then
				obj.TextColor3 = BRANCO
			end
			local txt = obj.Text
			if NOMES_INFO[txt:match("^%s*(.-)%s*$"):lower()] then
				esconderAba(obj)
			end
			local n = utf8.len(txt)
			if n and n >= 1 and n <= 2 and not txt:find("%w") and obj.TextColor3 ~= VERMELHO then
				obj.TextColor3 = VERMELHO
			end
		end
		if obj:IsA("GuiObject") and ehRosa(obj.BackgroundColor3) then
			obj.BackgroundColor3 = escurecer(obj.BackgroundColor3)
		end
		if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
			if ehRosa(obj.ImageColor3) then
				obj.ImageColor3 = escurecer(obj.ImageColor3)
			end
			local tam = obj.AbsoluteSize
			if obj.Image ~= "" and obj.Image ~= ICONE and tam.X > 0 and tam.X <= 48 and tam.Y <= 48
				and obj.ImageColor3 ~= VERMELHO then
				obj.ImageColor3 = VERMELHO
			end
		end
		if obj:IsA("UIStroke") and ehRosa(obj.Color) then
			obj.Color = CINZA
		end
		if obj:IsA("UIGradient") then
			for _, k in ipairs(obj.Color.Keypoints) do
				if ehRosa(k.Value) then
					obj.Color = ColorSequence.new(Color3.fromRGB(43, 43, 43), Color3.fromRGB(0, 0, 0))
					break
				end
			end
		end
	end)
end

local function observar(obj: Instance)
	aplicar(obj)
	local props = {}
	if obj:IsA("GuiObject") then
		table.insert(props, "BackgroundColor3")
	end
	if obj:IsA("TextLabel") or obj:IsA("TextButton") or obj:IsA("TextBox") then
		table.insert(props, "Text")
		table.insert(props, "TextColor3")
	end
	if obj:IsA("ImageLabel") or obj:IsA("ImageButton") then
		table.insert(props, "ImageColor3")
		table.insert(props, "AbsoluteSize")
	end
	if obj:IsA("UIStroke") or obj:IsA("UIGradient") then
		table.insert(props, "Color")
	end
	for _, p in ipairs(props) do
		pcall(function()
			obj:GetPropertyChangedSignal(p):Connect(function()
				aplicar(obj)
			end)
		end)
	end
end

local function observarArvore(raiz: Instance)
	observar(raiz)
	for _, d in ipairs(raiz:GetDescendants()) do
		observar(d)
	end
	raiz.DescendantAdded:Connect(function(d)
		task.defer(observar, d)
	end)
end

local function iniciarLimpeza()
	local raizes = {}
	pcall(function()
		if gethui then
			table.insert(raizes, gethui())
		end
	end)
	table.insert(raizes, CoreGui)

	local ignorar = {
		RobloxGui = true, TopBarApp = true, PlayerList = true, Chat = true,
		ExperienceChat = true, BubbleChat = true, RobloxPromptGui = true,
		PurchasePromptApp = true, DevConsoleMaster = true, InGameMenu = true,
		ScreenshotHud = true, ThemeProvider = true,
	}

	for _, raiz in ipairs(raizes) do
		local existentes = {}
		for _, c in ipairs(raiz:GetChildren()) do
			existentes[c] = true
		end
		raiz.ChildAdded:Connect(function(gui)
			if existentes[gui] or ignorar[gui.Name] or gui.Name:sub(1, 6) == "Roblox" then
				return
			end
			if gui:IsA("ScreenGui") then
				task.defer(observarArvore, gui)
			end
		end)
	end
end

pcall(iniciarLimpeza)

-- limpa o nome também nas notificações do sistema
pcall(function()
	if hookmetamethod and newcclosure and getnamecallmethod then
		local old
		old = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
			local metodo = getnamecallmethod()
			if metodo == "SetCore" then
				local args = table.pack(...)
				if args[1] == "SendNotification" and type(args[2]) == "table" then
					pcall(function()
						local n = {}
						for k, v in pairs(args[2]) do
							n[k] = type(v) == "string" and limparTexto(v) or v
						end
						args[2] = n
					end)
				end
				return old(self, table.unpack(args, 1, args.n))
			end
			return old(self, ...)
		end))
	end
end)

----------------------------------------------------------------------------

local meta = {
	[0] = {
		title = "Universal",
		dev = "vwdev/vwrw.lua",
		script = "https://files.vapevoidware.xyz/VapeVoidware/VWRewrite/" .. (shared.CustomCommit and tostring(
			shared.CustomCommit
		) or "master") .. "/NewMainScript.lua",
	},
	[2619619496] = {
		title = "Bedwars",
		dev = "vwdev/vwrw.lua",
		script = "https://files.vapevoidware.xyz/VapeVoidware/VWRewrite/" .. (shared.CustomCommit and tostring(
			shared.CustomCommit
		) or "main") .. "/NewMainScript.lua",
	},
	[7008097940] = {
		no = true,
		title = "Ink Game",
		dev = "vwdev/inkgame.lua",
		script = "https://files.vapevoidware.xyz/VapeVoidware/VW-Add/" .. (shared.CustomCommit and tostring(
			shared.CustomCommit
		) or "main") .. "/inkgame.lua",
	},
	[6331902150] = {
		title = "Forsaken",
		dev = "vwdev/forsaken.lua",
		script = "https://files.vapevoidware.xyz/VapeVoidware/VW-Add/" .. (shared.CustomCommit and tostring(
			shared.CustomCommit
		) or "main") .. "/forsaken.lua",
	},
	[7326934954] = {
		title = "99 Noites na Floresta",
		dev = "vwdev/nightsintheforest.lua",
		script = "https://files.vapevoidware.xyz/VapeVoidware/VW-Add/" .. (shared.CustomCommit and tostring(
			shared.CustomCommit
		) or "main") .. "/nightsintheforest.lua",
	},
}

debugLog("Buscando dados do jogo. ID: " .. tostring(game.GameId))
local data = meta[game.GameId]
if not data then
	debugLog("Nenhum dado específico do jogo encontrado, usando Universal")
	data = meta[0]
	shared.VAPE_SCRIPTS_DISABLE = true
else
	debugLog("Dados do jogo encontrados: " .. tostring(data.title))
end

pcall(function()
	shared.ACTIVE_LOADER:Destroy()
end)

local timedFunction = function(call, timeout, resFunction, ...)
	local suc, err
	local args = {}
	if call ~= nil and call == true then
		call = timeout
		timeout = 5
		args = { resFunction, ... }
	end
	task.spawn(function()
		suc, err = pcall(function()
			return call(unpack(args))
		end)
	end)
	timeout = timeout or 5
	local start = tick()
	repeat
		task.wait()
	until suc ~= nil or tick() - start >= timeout
	if suc == nil then
		suc = false
		err = "TEMPO_ESGOTADO"
	end
	if not suc then
		warn(debug.traceback(err))
	end
	if resFunction ~= nil and type(resFunction) == "function" then
		return resFunction(suc, err)
	end
	return suc, err
end

local __def_table = setmetatable({}, {
	__index = function(self)
		return self
	end,
	__call = function(self)
		return self
	end,
	__newindex = function(self)
		return self
	end,
})

local loaderFile
if data ~= nil and data.no then
	loaderFile = __def_table
end

debugLog("Tentando carregar o arquivo do loader...")
loaderFile = loaderFile
	or timedFunction(
		function()
			debugLog("Baixando o loader pela URL...")
			local url =
				"https://files.vapevoidware.xyz/VapeVoidware/VWExtra/3ec1c4abde539b3587265577e5c3dfe94d2f1b30/libraries/loader.lua"
			debugLog("URL do loader: " .. url)

			local success, data = pcall(function()
				return game:HttpGet(url, true)
			end)

			if not success then
				debugLog("HTTP GET FALHOU: " .. tostring(data))
				return nil
			end

			debugLog("HTTP GET OK! Tamanho dos dados: " .. tostring(string.len(data)))
			debugLog("Prévia dos dados: " .. string.sub(data, 1, 200) .. "...")

			if data ~= nil and data ~= "nil" then
				debugLog("Dados válidos, gravando no arquivo...")
				timedFunction(function()
					if not isfolder("voidware_libraries") then
						makefolder("voidware_libraries")
						debugLog("Pasta de bibliotecas criada")
					end
					writefile("voidware_libraries/loader.lua", data)
					debugLog("Arquivo loader.lua gravado")
				end, 1)
				debugLog("Carregando a string do loader...")
				local loaded = loadstring(data)
				if loaded then
					debugLog("String do loader carregada com sucesso")
					return loaded()
				else
					debugLog("FALHA no loadstring: os dados podem ser inválidos")
					return nil
				end
			else
				debugLog("AVISO: os dados são nil ou a string 'nil'!")
				return nil
			end
		end,
		5,
		function(suc, err)
			debugLog("Resultado da primeira tentativa do loader: sucesso=" .. tostring(suc) .. ", erro=" .. tostring(err))
			return suc and err
				or timedFunction(
					function()
						debugLog("Tentando alternativa: carregar do arquivo...")
						if not isfolder("voidware_libraries") then
							debugLog("A pasta de bibliotecas não existe, criando...")
							makefolder("voidware_libraries")
						end
						if not isfile("voidware_libraries/loader.lua") then
							debugLog("ERRO: arquivo do loader ausente!")
							error("arquivo do loader ausente!")
							return
						end
						debugLog("Lendo loader.lua do arquivo...")
						local fileContent = readfile("voidware_libraries/loader.lua")
						debugLog("Arquivo carregado, tamanho: " .. tostring(string.len(fileContent)))
						local loaded = loadstring(fileContent)
						if loaded then
							debugLog("Arquivo carregado com sucesso")
							return loaded()
						else
							debugLog("FALHA no loadstring a partir do arquivo")
							return nil
						end
					end,
					5,
					function(suc, err)
						debugLog("Resultado da tentativa alternativa: sucesso=" .. tostring(suc) .. ", erro=" .. tostring(err))
						return suc and err or __def_table
					end
				)
		end
	)

debugLog("Verificando se o loaderFile é válido...")
if loaderFile and type(loaderFile) == "table" and loaderFile.Colors then
	debugLog("loaderFile é uma tabela válida com a propriedade Colors")
else
	debugLog("AVISO: o loaderFile pode ser inválido! Tipo: " .. type(loaderFile))
end

-- Tema preto
loaderFile.Colors.Gradient = {
	ColorSequenceKeypoint.new(0, Color3.fromHex("#2b2b2b")),
	ColorSequenceKeypoint.new(0.5, Color3.fromHex("#141414")),
	ColorSequenceKeypoint.new(1, Color3.fromHex("#000000")),
}

local stitle = NOME

debugLog("Criando a instância do loader...")
local loader = loaderFile:Loader(ICONE)
shared.ACTIVE_LOADER = loader

loader:Connect(function(res)
	debugLog("Resultado do loader: " .. tostring(res))
	if shared.VoidDev then
		warn(`RESULTADO DO LOADER: {tostring(res)}`)
	end
	shared.ACTIVE_LOADER = nil
end)

loader:Update("Iniciando...", 0)
loader:Update("Buscando dados do jogo...", 10)

if data and data.staging and not shared.VoidDev then
	debugLog("Dados de staging encontrados fora do modo dev, limpando...")
	data = nil
end

if not data then
	debugLog("Jogo não suportado detectado!")
	print(`Jogo não suportado :c`)
	loader:Abort(`Jogo não suportado :c`)
	game:GetService("StarterGui"):SetCore("SendNotification", {
		Title = stitle .. " | Loader",
		Text = "Jogo não suportado :c",
		Duration = 15,
	})
	return
else
	game:GetService("StarterGui"):SetCore("SendNotification", {
		Title = stitle .. " | Loader",
		Text = "Carregando para " .. tostring(data.title) .. "...",
		Duration = 15,
	})
	loader:Update(`Preparando {tostring(stitle)} {tostring(data.title)}...`, 40)
	local res, err

	if shared.VoidDev and data.dev ~= nil and ({ pcall(function()
		return isfile(data.dev)
	end) })[2] then
		debugLog("Usando o arquivo dev: " .. tostring(data.dev))
		res, err = loadstring(readfile(data.dev))
	else
		debugLog("Baixando o script pela URL: " .. tostring(data.script))
		local success, scriptContent = pcall(function()
			return game:HttpGet(data.script, true)
		end)

		debugLog("Resultado do HTTP GET: sucesso=" .. tostring(success))
		if not success then
			debugLog("HTTP GET FALHOU: " .. tostring(scriptContent))
		elseif scriptContent == nil or scriptContent == "nil" then
			debugLog("AVISO: o conteúdo do script é nil ou a string 'nil'!")
		else
			debugLog("Script baixado com sucesso! Tamanho: " .. tostring(string.len(scriptContent)))
		end

		if scriptContent == nil or scriptContent == "nil" then
			loader:Abort(NOME .. " indisponível na sua região! \n Use uma VPN e execute novamente!")
			game:GetService("StarterGui"):SetCore("SendNotification", {
				Title = NOME .. " indisponível na sua região",
				Text = "Use uma VPN e execute o " .. NOME .. " novamente!",
				Duration = 15,
			})
			return
		end
		debugLog("Tentando o loadstring...")
		res, err = loadstring(scriptContent)
		if res then
			debugLog("loadstring bem-sucedido! Tipo da função: " .. type(res))
		else
			debugLog("loadstring FALHOU! Erro: " .. tostring(err))
		end
	end

	if type(res) ~= "function" then
		debugLog("Res não é uma função! Tipo: " .. type(res))
		game:GetService("StarterGui"):SetCore("SendNotification", {
			Title = stitle .. " Erro de carregamento",
			Text = tostring(res),
			Duration = 15,
		})
		print(`Falha ao carregar {tostring(err)} :c \n Tente novamente mais tarde\n`)
		loader:Abort(`Falha ao carregar {tostring(err)} :c \n Tente novamente mais tarde\n`)
		task.delay(0.5, function()
			if shared.VoidDev then
				return
			end
			game:GetService("StarterGui"):SetCore("SendNotification", {
				Title = stitle .. " Erro de carregamento",
				Text = "Reporte este problema ao criador do script",
				Duration = 15,
			})
		end)
	else
		debugLog("Executando o script principal...")
		loader:Update(`Carregando {tostring(stitle)}...`, 60)
		local suc, err = pcall(res)
		if not suc then
			debugLog("Falha na execução do script principal: " .. tostring(err))
			print(`Erro ao carregar o script principal {tostring(err)} :c \n Tente novamente mais tarde\n`)
			loader:Abort(`Erro ao carregar o script principal {tostring(err)} :c \n Tente novamente mais tarde\n`)
			game:GetService("StarterGui"):SetCore("SendNotification", {
				Title = stitle .. " Erro no script principal",
				Text = tostring(err),
				Duration = 15,
			})
			task.delay(0.5, function()
				if shared.VoidDev then
					return
				end
				game:GetService("StarterGui"):SetCore("SendNotification", {
					Title = stitle .. " Erro no script principal",
					Text = "Reporte este problema ao criador do script",
					Duration = 15,
				})
			end)
		else
			debugLog("Script principal executado com sucesso!")
			loader:Update(`Finalizando...`, 80)
			shared.ACTIVE_LOADER = nil
			loader:Update(`{tostring(stitle)} {tostring(data.title)} carregado com sucesso :D`, 100)
			task.delay(0.5, function()
				pcall(function()
					loader:Destroy()
				end)
				debugLog("Loader destruído")
			end)
		end
	end
end

debugLog("Script concluído")
