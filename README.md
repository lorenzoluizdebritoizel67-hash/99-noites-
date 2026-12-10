--[[
  xX_Xx hub 99 noites — Loader
  Crédito: tubers93
----------------------------------------------------------------------------
  IMPORTANTE:
  Você deve copiar e usar o script COMPLETO abaixo. NÃO clique no link.:

  loadstring(game:HttpGet("https://files.vapevoidware.xyz/VapeVoidware/VW-Add/main/loader.lua", true))()

----------------------------------------------------------------------------
  Para suporte, acesse discord.gg/voidware
----------------------------------------------------------------------------
]]

-- MODO DEBUG: defina como true para ativar a saída detalhada de depuração
local DEBUG_MODE = shared.VoidwareLoadingDebug or false

-- Função auxiliar de debug
local function debugLog(...)
	if DEBUG_MODE then
		local args = { ... }
		local msg = table.concat(args, " ")
		warn("[DEBUG] " .. msg)
		-- Também salva em arquivo, se possível
		pcall(function()
			if not isfolder("voidware_debug") then
				makefolder("voidware_debug")
			end
			local debugFile = "voidware_debug/debug_log.txt"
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
				debugLog("Erro: " .. tostring(data))
				return nil
			end

			debugLog("HTTP GET OK! Tamanho dos dados: " .. tostring(string.len(data)))
			debugLog("Prévia dos dados: " .. string.sub(data, 1, 200) .. "...")

			if data ~= nil and data ~= "nil" then
				debugLog("Dados válidos, gravando no arquivo...")
				timedFunction(function()
					if not isfolder("voidware_libraries") then
						makefolder("voidware_libraries")
						debugLog("Pasta voidware_libraries criada")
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
							debugLog("A pasta voidware_libraries não existe, criando...")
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
						debugLog("Prévia do arquivo: " .. string.sub(fileContent, 1, 200) .. "...")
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

local stitle = "xX_Xx hub 99 noites"
local sicon = nil
pcall(function()
	if tostring(shared.VOIDWARE_SCRIPT_TYPE) == "99_NIGHTS_7Z" then
		-- Tema preto também para 99 Noites
		loaderFile.Colors.Gradient = {
			ColorSequenceKeypoint.new(0, Color3.fromHex("#2b2b2b")),
			ColorSequenceKeypoint.new(0.5, Color3.fromHex("#141414")),
			ColorSequenceKeypoint.new(1, Color3.fromHex("#000000")),
		}
		stitle = "xX_Xx hub 99 noites"
		sicon = "rbxassetid://112092059649589"
	end
end)

debugLog("Criando a instância do loader...")
local loader = loaderFile:Loader(sicon)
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
			debugLog("Erro: " .. tostring(scriptContent))
		elseif scriptContent == nil or scriptContent == "nil" then
			debugLog("AVISO: o conteúdo do script é nil ou a string 'nil'!")
			debugLog("Tipo do conteúdo: " .. type(scriptContent))
			debugLog("Valor do conteúdo: " .. tostring(scriptContent))
		else
			debugLog("Script baixado com sucesso! Tamanho: " .. tostring(string.len(scriptContent)))
			debugLog("Prévia do script: " .. string.sub(scriptContent, 1, 500) .. "...")
		end

		if scriptContent == nil or scriptContent == "nil" then
			loader:Abort("xX_Xx hub 99 noites indisponível na sua região! \n Use uma VPN e execute novamente!")
			game:GetService("StarterGui"):SetCore("SendNotification", {
				Title = "xX_Xx hub 99 noites indisponível na sua região",
				Text = "Use uma VPN e execute o xX_Xx hub 99 noites novamente!",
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
				Text = "Reporte este problema para erchodev#0 \n ou em discord.gg/voidware",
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
					Text = "Reporte este problema para erchodev#0 \n ou em discord.gg/voidware",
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
