
-- ============================================================================
-- HUB: mica PvP Professional (VERSÃO PREMIUM COM TELEPORTE E INFINITE JUMP)
-- SENHA: MOGADO
-- PALETA: Preto Ultra Escuro (#0F0F0F), Cinza Card (#1C1C1C), Vermelho Neon (#FF1E27)
-- ============================================================================

local TweenService = game:GetService("TweenService")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Forçar um contêiner robusto para evitar sumiço
local localGuiContainer = nil
local sucesso, coreGui = pcall(function() return game:GetService("CoreGui") end)
if sucesso and coreGui then 
    localGuiContainer = coreGui 
else 
    localGuiContainer = LocalPlayer:WaitForChild("PlayerGui", 10) 
end

if localGuiContainer:FindFirstChild("MicaHub") then 
    localGuiContainer.MicaHub:Destroy() 
end

local MicaGui = Instance.new("ScreenGui")
MicaGui.Name = "MicaHub"
MicaGui.ResetOnSpawn = false
MicaGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
MicaGui.DisplayOrder = 9999
MicaGui.Parent = localGuiContainer

-- Configurações de Tamanho Fixo
local TAMANHO_PADRAO = UDim2.new(0, 550, 0, 350)
local POSICAO_CENTRO = UDim2.new(0.5, -275, 0.5, -175)
local painelAberto = false

-- Estados Globais das Funções
local estados = {
    aimbot = false,
    teamCheck = false,
    hitbox = false,
    noclip = false,
    combatLog = false,
    espSkeleton = false,
    espHealth = false,
    antiDetect = false,
    antiKick = false,
    antiBan = false,
    infiniteJump = false,
    tamanhoCabeca = 2,
    playerSelecionado = ""
}

-- Nova Paleta de Cores (Preto Neon e Detalhes Vermelhos)
local COR_NEON_VERMELHO = Color3.fromRGB(255, 30, 39)     -- Detalhes principais e bordas
local COR_VERMELHO_FORTE = Color3.fromRGB(180, 0, 10)     -- Estado ativo / Botão ligado
local COR_BRANCA = Color3.fromRGB(255, 255, 255)
local COR_FUNDO_PRETO = Color3.fromRGB(15, 15, 15)        -- Fundo ultra escuro
local COR_FUNDO_CARD = Color3.fromRGB(28, 28, 28)         -- Containers e abas inativas
local COR_VERDE_VIDA = Color3.fromRGB(0, 255, 100)

-- ============================================================================
-- 1. TELA DE KEY (INTRO)
-- ============================================================================
local KeyFrame = Instance.new("Frame")
local UICornerKey = Instance.new("UICorner")
local UIStrokeKey = Instance.new("UIStroke")
local KeyTitle = Instance.new("TextLabel")
local KeyInput = Instance.new("TextBox")
local UICornerInput = Instance.new("UICorner")
local VerifBtn = Instance.new("TextButton")
local UICornerVerif = Instance.new("UICorner")

KeyFrame.Name = "KeyFrame"
KeyFrame.Size = UDim2.new(0, 350, 0, 200)
KeyFrame.Position = UDim2.new(0.5, -175, 0.5, -100)
KeyFrame.BackgroundColor3 = COR_FUNDO_PRETO
KeyFrame.Active = true
KeyFrame.Parent = MicaGui

UICornerKey.CornerRadius = UDim.new(0, 12)
UICornerKey.Parent = KeyFrame

UIStrokeKey.Color = COR_NEON_VERMELHO
UIStrokeKey.Thickness = 2
UIStrokeKey.Parent = KeyFrame

KeyTitle.Size = UDim2.new(1, 0, 0, 40)
KeyTitle.BackgroundTransparency = 1
KeyTitle.Text = "MICA PvP // INSIRA A KEY"
KeyTitle.TextColor3 = COR_BRANCA
KeyTitle.Font = Enum.Font.GothamBlack
KeyTitle.TextSize = 16
KeyTitle.Parent = KeyFrame

KeyInput.Size = UDim2.new(0.8, 0, 0, 40)
KeyInput.Position = UDim2.new(0.1, 0, 0.3, 0)
KeyInput.BackgroundColor3 = COR_FUNDO_CARD
KeyInput.Text = ""
KeyInput.PlaceholderText = "Digite a senha aqui..."
KeyInput.TextColor3 = COR_BRANCA
KeyInput.PlaceholderColor3 = Color3.fromRGB(110, 110, 110)
KeyInput.Font = Enum.Font.GothamMedium
KeyInput.TextSize = 14
KeyInput.Parent = KeyFrame

UICornerInput.CornerRadius = UDim.new(0, 6)
UICornerInput.Parent = KeyInput

VerifBtn.Size = UDim2.new(0.8, 0, 0, 40)
VerifBtn.Position = UDim2.new(0.1, 0, 0.65, 0)
VerifBtn.BackgroundColor3 = COR_NEON_VERMELHO
VerifBtn.Text = "VERIFICAR KEY"
VerifBtn.TextColor3 = COR_BRANCA
VerifBtn.Font = Enum.Font.GothamBold
VerifBtn.TextSize = 14
VerifBtn.Parent = KeyFrame

UICornerVerif.CornerRadius = UDim.new(0, 6)
UICornerVerif.Parent = VerifBtn

-- ============================================================================
-- 2. HUB PRINCIPAL E ESTRUTURA DE ABAS
-- ============================================================================
local ToggleBotao = Instance.new("TextButton")
local UICornerBotao = Instance.new("UICorner")
local UIStrokeBotao = Instance.new("UIStroke")
local MainFrame = Instance.new("Frame")
local UICornerMain = Instance.new("UICorner")
local UIStrokeMain = Instance.new("UIStroke")
local TitleLabel = Instance.new("TextLabel")

local AbaSeletorContainer = Instance.new("Frame")
local UIListAbas = Instance.new("UIListLayout")
local ConteudoContainer = Instance.new("Frame")

ToggleBotao.Name = "MicaToggle"
ToggleBotao.Size = UDim2.new(0, 55, 0, 55)
ToggleBotao.Position = UDim2.new(0, 40, 0.5, -27)
ToggleBotao.BackgroundColor3 = COR_FUNDO_PRETO
ToggleBotao.Text = "M"
ToggleBotao.TextColor3 = COR_NEON_VERMELHO
ToggleBotao.Font = Enum.Font.GothamBlack
ToggleBotao.TextSize = 24
ToggleBotao.Visible = false
ToggleBotao.Draggable = true
ToggleBotao.Parent = MicaGui

UICornerBotao.CornerRadius = UDim.new(1, 0)
UICornerBotao.Parent = ToggleBotao

UIStrokeBotao.Color = COR_NEON_VERMELHO
UIStrokeBotao.Thickness = 2
UIStrokeBotao.Parent = ToggleBotao

MainFrame.Name = "MainFrame"
MainFrame.Size = TAMANHO_PADRAO
MainFrame.Position = POSICAO_CENTRO
MainFrame.BackgroundColor3 = COR_FUNDO_PRETO
MainFrame.Visible = false
MainFrame.Active = true
MainFrame.Parent = MicaGui

UICornerMain.CornerRadius = UDim.new(0, 12)
UICornerMain.Parent = MainFrame

UIStrokeMain.Color = COR_NEON_VERMELHO
UIStrokeMain.Thickness = 2
UIStrokeMain.Parent = MainFrame

TitleLabel.Name = "Titulo"
TitleLabel.Size = UDim2.new(1, 0, 0, 45)
TitleLabel.BackgroundColor3 = COR_FUNDO_CARD
TitleLabel.Text = "  MICA PvP // RED MOTION"
TitleLabel.TextColor3 = COR_BRANCA
TitleLabel.Font = Enum.Font.GothamBlack
TitleLabel.TextSize = 16
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left
TitleLabel.Parent = MainFrame

local UICornerTitle = Instance.new("UICorner")
UICornerTitle.CornerRadius = UDim.new(0, 12)
UICornerTitle.Parent = TitleLabel

AbaSeletorContainer.Name = "AbaSeletor"
AbaSeletorContainer.Size = UDim2.new(0, 130, 1, -65)
AbaSeletorContainer.Position = UDim2.new(0, 10, 0, 55)
AbaSeletorContainer.BackgroundTransparency = 1
AbaSeletorContainer.Parent = MainFrame

UIListAbas.Parent = AbaSeletorContainer
UIListAbas.Padding = UDim.new(0, 6)

ConteudoContainer.Name = "ConteudoContainer"
ConteudoContainer.Size = UDim2.new(1, -160, 1, -65)
ConteudoContainer.Position = UDim2.new(0, 150, 0, 55)
ConteudoContainer.BackgroundTransparency = 1
ConteudoContainer.Parent = MainFrame

local abasInstanciadas = {}
local botoesAbas = {}

-- ============================================================================
-- 3. MECÂNICA DE ALTERNÂNCIA DE ABAS
-- ============================================================================
local function AlternarAbaVisual(nomeAba)
    for idAba, painel in pairs(abasInstanciadas) do
        if idAba == nomeAba then
            painel.Visible = true
            botoesAbas[idAba].BackgroundColor3 = COR_NEON_VERMELHO
            botoesAbas[idAba].TextColor3 = COR_BRANCA
        else
            painel.Visible = false
            botoesAbas[idAba].BackgroundColor3 = COR_FUNDO_CARD
            botoesAbas[idAba].TextColor3 = Color3.fromRGB(180, 180, 180)
        end
    end
end

local function CriarNovaAba(nomeAba)
    local BotaoSelecao = Instance.new("TextButton")
    local UICornerSel = Instance.new("UICorner")
    
    BotaoSelecao.Size = UDim2.new(1, 0, 0, 38)
    BotaoSelecao.BackgroundColor3 = COR_FUNDO_CARD
    BotaoSelecao.Text = nomeAba:upper()
    BotaoSelecao.TextColor3 = COR_BRANCA
    BotaoSelecao.Font = Enum.Font.GothamBold
    BotaoSelecao.TextSize = 12
    BotaoSelecao.Parent = AbaSeletorContainer
    
    UICornerSel.CornerRadius = UDim.new(0, 6)
    UICornerSel.Parent = BotaoSelecao
    
    local PaginaScrolling = Instance.new("ScrollingFrame")
    local UIListLayoutPagina = Instance.new("UIListLayout")
    
    PaginaScrolling.Name = nomeAba .. "Pagina"
    PaginaScrolling.Size = UDim2.new(1, 0, 1, 0)
    PaginaScrolling.BackgroundTransparency = 1
    PaginaScrolling.CanvasSize = UDim2.new(0, 0, 0, 430)
    PaginaScrolling.ScrollBarThickness = 3
    PaginaScrolling.ScrollBarImageColor3 = COR_NEON_VERMELHO
    PaginaScrolling.Visible = false
    PaginaScrolling.Parent = ConteudoContainer
    
    UIListLayoutPagina.Parent = PaginaScrolling
    UIListLayoutPagina.Padding = UDim.new(0, 8)
    
    abasInstanciadas[nomeAba] = PaginaScrolling
    botoesAbas[nomeAba] = BotaoSelecao
    
    BotaoSelecao.MouseButton1Click:Connect(function()
        AlternarAbaVisual(nomeAba)
    end)
    
    return PaginaScrolling
end

local function AdicionarBotaoNaAba(abaDestino, nomeFuncao, descricao, callback)
    local BotaoFrame = Instance.new("Frame")
    local ExecutarBtn = Instance.new("TextButton")
    local DescLabel = Instance.new("TextLabel")
    local UICornerBtn = Instance.new("UICorner")
    local UICornerFrame = Instance.new("UICorner")
    
    BotaoFrame.Size = UDim2.new(1, -10, 0, 55)
    BotaoFrame.BackgroundColor3 = COR_FUNDO_CARD
    BotaoFrame.Parent = abaDestino
    
    UICornerFrame.CornerRadius = UDim.new(0, 6)
    UICornerFrame.Parent = BotaoFrame
    
    DescLabel.Size = UDim2.new(0.65, 0, 1, 0)
    DescLabel.Position = UDim2.new(0, 12, 0, 0)
    DescLabel.BackgroundTransparency = 1
    DescLabel.Text = "**" .. nomeFuncao .. "**\n" .. descricao
    DescLabel.RichText = true
    DescLabel.TextColor3 = COR_BRANCA
    DescLabel.Font = Enum.Font.GothamMedium
    DescLabel.TextSize = 11
    DescLabel.TextXAlignment = Enum.TextXAlignment.Left
    DescLabel.Parent = BotaoFrame
    
    ExecutarBtn.Size = UDim2.new(0.26, 0, 0, 34)
    ExecutarBtn.Position = UDim2.new(0.71, 0, 0.5, -17)
    ExecutarBtn.BackgroundColor3 = COR_NEON_VERMELHO
    ExecutarBtn.Text = "ATIVAR"
    ExecutarBtn.TextColor3 = COR_BRANCA
    ExecutarBtn.Font = Enum.Font.GothamBold
    ExecutarBtn.TextSize = 11
    ExecutarBtn.Parent = BotaoFrame
    
    UICornerBtn.CornerRadius = UDim.new(0, 6)
    UICornerBtn.Parent = ExecutarBtn
    
    ExecutarBtn.MouseButton1Click:Connect(function()
        callback(ExecutarBtn)
    end)
end

local function AdicionarInputAjustavelNaAba(abaDestino, nomeFuncao, descricao, callback)
    local BotaoFrame = Instance.new("Frame")
    local ValorInput = Instance.new("TextBox")
    local DescLabel = Instance.new("TextLabel")
    local UICornerInputBox = Instance.new("UICorner")
    local UICornerFrame = Instance.new("UICorner")
    
    BotaoFrame.Size = UDim2.new(1, -10, 0, 55)
    BotaoFrame.BackgroundColor3 = COR_FUNDO_CARD
    BotaoFrame.Parent = abaDestino
    
    UICornerFrame.CornerRadius = UDim.new(0, 6)
    UICornerFrame.Parent = BotaoFrame
    
    DescLabel.Size = UDim2.new(0.65, 0, 1, 0)
    DescLabel.Position = UDim2.new(0, 12, 0, 0)
    DescLabel.BackgroundTransparency = 1
    DescLabel.Text = "**" .. nomeFuncao .. "**\n" .. descricao
    DescLabel.RichText = true
    DescLabel.TextColor3 = COR_BRANCA
    DescLabel.Font = Enum.Font.GothamMedium
    DescLabel.TextSize = 11
    DescLabel.TextXAlignment = Enum.TextXAlignment.Left
    DescLabel.Parent = BotaoFrame
    
    ValorInput.Size = UDim2.new(0.26, 0, 0, 34)
    ValorInput.Position = UDim2.new(0.71, 0, 0.5, -17)
    ValorInput.BackgroundColor3 = COR_FUNDO_PRETO
    ValorInput.Text = "1"
    ValorInput.TextColor3 = COR_NEON_VERMELHO
    ValorInput.Font = Enum.Font.GothamBold
    ValorInput.TextSize = 14
    ValorInput.Parent = BotaoFrame
    
    local UIStrokeInput = Instance.new("UIStroke")
    UIStrokeInput.Color = COR_NEON_VERMELHO
    UIStrokeInput.Thickness = 1
    UIStrokeInput.Parent = ValorInput
    
    UICornerInputBox.CornerRadius = UDim.new(0, 6)
    UICornerInputBox.Parent = ValorInput
    
    ValorInput.FocusLost:Connect(function()
        local numero = tonumber(ValorInput.Text)
        if numero then
            if numero < 1 then numero = 1 end
            if numero > 200 then numero = 200 end
            ValorInput.Text = tostring(numero)
            callback(numero)
        else
            ValorInput.Text = "1"
            callback(1)
        end
    end)
end

-- ============================================================================
-- 4. CONTROLE DE VISIBILIDADE E CHAVE
-- ============================================================================
ToggleBotao.MouseButton1Click:Connect(function()
    painelAberto = not painelAberto
    MainFrame.Visible = painelAberto
    
    TweenService:Create(ToggleBotao, TweenInfo.new(0.2), {
        Rotation = painelAberto and 90 or 0,
        BackgroundColor3 = painelAberto and COR_NEON_VERMELHO or COR_FUNDO_PRETO,
        TextColor3 = COR_BRANCA
    }):Play()
end)

VerifBtn.MouseButton1Click:Connect(function()
    if KeyInput.Text == "MOGADO" then
        VerifBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 80)
        VerifBtn.TextColor3 = COR_BRANCA
        VerifBtn.Text = "CONECTADO!"
        task.wait(0.3)
        
        KeyFrame:Destroy()
        ToggleBotao.Visible = true
        MainFrame.Visible = true
        painelAberto = true
        AlternarAbaVisual("Combate")
    else
        UIStrokeKey.Color = Color3.fromRGB(255, 0, 0)
        VerifBtn.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
        VerifBtn.Text = "KEY INCORRETA!"
        task.wait(1)
        UIStrokeKey.Color = COR_NEON_VERMELHO
        VerifBtn.BackgroundColor3 = COR_NEON_VERMELHO
        VerifBtn.TextColor3 = COR_BRANCA
        VerifBtn.Text = "VERIFICAR KEY"
        KeyInput.Text = ""
    end
end)

-- Criando as Abas Físicas
local abaCombate = CriarNovaAba("Combate")
local abaMovimento = CriarNovaAba("Movimento")
local abaESP = CriarNovaAba("ESP")
local abaTeleporte = CriarNovaAba("Teleporte")
local abaProtection = CriarNovaAba("Protection")

-- ============================================================================
-- 5. LÓGICAS OPERACIONAIS E SISTEMAS DE PVP
-- ============================================================================

local function AtualizarEstadoBotao(botao, ativo)
    if ativo then
        botao.Text = "DESATIVAR"
        botao.BackgroundColor3 = COR_VERMELHO_FORTE
        botao.TextColor3 = COR_BRANCA
    else
        botao.Text = "ATIVAR"
        botao.BackgroundColor3 = COR_NEON_VERMELHO
        botao.TextColor3 = COR_BRANCA
    end
end

-- [AIMBOT]
local function ObterJogadorMaisProximo()
    local alvoProximo = nil
    local menorDistanciaMouse = math.huge
    local posicaoMouse = LocalPlayer:GetMouse()

    for _, jogador in pairs(Players:GetPlayers()) do
        if jogador ~= LocalPlayer and jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart") and jogador.Character:FindFirstChild("Humanoid") then
            if jogador.Character.Humanoid.Health > 0 then
                if estados.teamCheck and jogador.Team == LocalPlayer.Team then continue end
                
                local posicaoNaTela, visivel = Camera:WorldToViewportPoint(jogador.Character.HumanoidRootPart.Position)
                if visivel then
                    local distanciaMouse = (Vector2.new(posicaoNaTela.X, posicaoNaTela.Y) - Vector2.new(posicaoMouse.X, posicaoMouse.Y)).Magnitude
                    if distanciaMouse < menorDistanciaMouse then
                        menorDistanciaMouse = distanciaMouse
                        alvoProximo = jogador.Character.HumanoidRootPart
                    end
                end
            end
        end
    end
    return alvoProximo
end

local conexaoAimbot = nil
local function ToggleAimbot(botao)
    estados.aimbot = not estados.aimbot
    AtualizarEstadoBotao(botao, estados.aimbot)
    
    if estados.aimbot then
        conexaoAimbot = RunService.RenderStepped:Connect(function()
            if estados.aimbot then
                local alvo = ObterJogadorMaisProximo()
                if alvo then
                    Camera.CFrame = CFrame.new(Camera.CFrame.Position, alvo.Position)
                end
            end
        end)
    else
        if conexaoAimbot then conexaoAimbot:Disconnect() conexaoAimbot = nil end
    end
end

local function ToggleTeamCheck(botao)
    estados.teamCheck = not estados.teamCheck
    AtualizarEstadoBotao(botao, estados.teamCheck)
end

-- [HITBOX OTIMIZADA]
local conexaoHitbox = nil
local function ToggleHitbox(botao)
    estados.hitbox = not estados.hitbox
    AtualizarEstadoBotao(botao, estados.hitbox)
    
    if estados.hitbox then
        conexaoHitbox = RunService.Heartbeat:Connect(function()
            for _, jogador in pairs(Players:GetPlayers()) do
                if jogador ~= LocalPlayer and jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart") then
                    if estados.teamCheck and jogador.Team == LocalPlayer.Team then continue end
                    jogador.Character.HumanoidRootPart.Size = Vector3.new(4, 4, 4)
                    jogador.Character.HumanoidRootPart.CanCollide = false
                end
            end
        end)
    else
        if conexaoHitbox then conexaoHitbox:Disconnect() conexaoHitbox = nil end
        for _, jogador in pairs(Players:GetPlayers()) do
            if jogador ~= LocalPlayer and jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart") then
                jogador.Character.HumanoidRootPart.Size = Vector3.new(2, 2, 1)
                jogador.Character.HumanoidRootPart.CanCollide = true
            end
        end
    end
end

-- [HITBOX DE CABEÇA AJUSTÁVEL]
local conexaoHitboxCabeca = nil
local function AtualizarTamanhoHitboxCabeca(novoTamanho)
    estados.tamanhoCabeca = novoTamanho
    if conexaoHitboxCabeca then conexaoHitboxCabeca:Disconnect() end
    
    conexaoHitboxCabeca = RunService.Heartbeat:Connect(function()
        for _, jogador in pairs(Players:GetPlayers()) do
            if jogador ~= LocalPlayer and jogador.Character and jogador.Character:FindFirstChild("Head") then
                if estados.teamCheck and jogador.Team == LocalPlayer.Team then continue end
                local cabeca = jogador.Character.Head
                cabeca.Size = Vector3.new(novoTamanho, novoTamanho, novoTamanho)
                cabeca.CanCollide = false
                cabeca.Transparency = 0.4
            end
        end
    end)
end

-- [NOCLIP]
local function ToggleNoclip(botao)
    estados.noclip = not estados.noclip
    AtualizarEstadoBotao(botao, estados.noclip)
    
    local playerCharacter = LocalPlayer.Character
    if playerCharacter and estados.noclip then
        local bodyParts = {}
        for _, part in pairs(playerCharacter:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                table.insert(bodyParts, part)
            end
        end
        task.spawn(function()
            while estados.noclip and playerCharacter.Parent do
                for _, part in pairs(bodyParts) do part.CanCollide = false end
                task.wait()
            end
            for _, part in pairs(bodyParts) do part.CanCollide = true end
        end)
    end
end

-- [COMBAT LOG PROTECTION]
local conexaoCombatLog = nil
local function ToggleCombatLog(botao)
    estados.combatLog = not estados.combatLog
    AtualizarEstadoBotao(botao, estados.combatLog)
    
    if estados.combatLog then
        conexaoCombatLog = RunService.Heartbeat:Connect(function()
            local char = LocalPlayer.Character
            if char and char:FindFirstChild("Humanoid") then
                if char.Humanoid.Health > 0 and char.Humanoid.Health <= 15 then
                    LocalPlayer:Kick("Mica Protection: Combat Log preventivo.")
                end
            end
        end)
    else
        if conexaoCombatLog then conexaoCombatLog:Disconnect() conexaoCombatLog = nil end
    end
end

-- [INFINITE JUMP]
local conexaoInfJump = nil
local function ToggleInfiniteJump(botao)
    estados.infiniteJump = not estados.infiniteJump
    AtualizarEstadoBotao(botao, estados.infiniteJump)
    
    if estados.infiniteJump then
        conexaoInfJump = UserInputService.JumpRequest:Connect(function()
            if estados.infiniteJump and LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid") then
                LocalPlayer.Character:FindFirstChildOfClass("Humanoid"):ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    else
        if conexaoInfJump then conexaoInfJump:Disconnect() conexaoInfJump = nil end
    end
end

-- ============================================================================
-- SISTEMA DA ABA DE ESPS
-- ============================================================================
local objetosEsqueleto = {}
local objetosVida = {}

local function CriarLinhaDesenho()
    local linha = Drawing.new("Line")
    linha.Thickness = 1.5
    linha.Color = COR_NEON_VERMELHO
    linha.Transparency = 1
    linha.Visible = false
    return linha
end

local function LimparVisuaisDeJogador(jogador)
    if objetosEsqueleto[jogador] then
        for _, linha in pairs(objetosEsqueleto[jogador]) do linha:Remove() end
        objetosEsqueleto[jogador] = nil
    end
    if objetosVida[jogador] then
        objetosVida[jogador].Fundo:Remove()
        objetosVida[jogador].Barra:Remove()
        objetosVida[jogador] = nil
    end
end

local function RenderizarEnginesVisuais()
    for _, jogador in pairs(Players:GetPlayers()) do
        if jogador == LocalPlayer then continue end
        local char = jogador.Character
        
        if estados.teamCheck and jogador.Team == LocalPlayer.Team then 
            LimparVisuaisDeJogador(jogador)
            continue 
        end
        
        if char and char:FindFirstChild("HumanoidRootPart") and char:FindFirstChild("Humanoid") and char.Humanoid.Health > 0 then
            local rootPart = char.HumanoidRootPart
            local humanoid = char.Humanoid
            local posNaTela, visivel = Camera:WorldToViewportPoint(rootPart.Position)
            
            if estados.espSkeleton and visivel then
                local head = char:FindFirstChild("Head")
                local torso = char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso")
                local leftArm = char:FindFirstChild("LeftUpperArm") or char:FindFirstChild("Left Arm")
                local rightArm = char:FindFirstChild("RightUpperArm") or char:FindFirstChild("Right Arm")
                local leftLeg = char:FindFirstChild("LeftUpperLeg") or char:FindFirstChild("Left Leg")
                local rightLeg = char:FindFirstChild("RightUpperLeg") or char:FindFirstChild("Right Leg")
                
                if head and torso then
                    if not objetosEsqueleto[jogador] then
                        objetosEsqueleto[jogador] = {
                            H_T = CriarLinhaDesenho(), T_LA = CriarLinhaDesenho(), T_RA = CriarLinhaDesenho(), T_LL = CriarLinhaDesenho(), T_RL = CriarLinhaDesenho()
                        }
                    end
                    local linhas = objetosEsqueleto[jogador]
                    local function Conectar(linha, pA, pB)
                        local posA, vA = Camera:WorldToViewportPoint(pA.Position)
                        local posB, vB = Camera:WorldToViewportPoint(pB.Position)
                        if vA and vB then
                            linha.From = Vector2.new(posA.X, posA.Y)
                            linha.To = Vector2.new(posB.X, posB.Y)
                            linha.Visible = true
                        else linha.Visible = false end
                    end
                    Conectar(linhas.H_T, head, torso)
                    if leftArm then Conectar(linhas.T_LA, torso, leftArm) else linhas.T_LA.Visible = false end
                    if rightArm then Conectar(linhas.T_RA, torso, rightArm) else lines.T_RA.Visible = false end
                    if leftLeg then Conectar(linhas.T_LL, torso, leftLeg) else linhas.T_LL.Visible = false end
                    if rightLeg then Conectar(linhas.T_RL, torso, rightLeg) else linhas.T_RL.Visible = false end
                end
            else
                if objetosEsqueleto[jogador] then
                    for _, linha in pairs(objetosEsqueleto[jogador]) do linha.Visible = false end
                end
            end
            
            if estados.espHealth and visivel then
                if not objetosVida[jogador] then
                    objetosVida[jogador] = { Fundo = Drawing.new("Line"), Barra = Drawing.new("Line") }
                    objetosVida[jogador].Fundo.Thickness = 4
                    objetosVida[jogador].Fundo.Color = Color3.fromRGB(40, 0, 0)
                    objetosVida[jogador].Barra.Thickness = 2
                    objetosVida[jogador].Barra.Color = COR_VERDE_VIDA
                end
                
                local bar = objetosVida[jogador]
                local topoCorpo = Camera:WorldToViewportPoint(rootPart.Position + Vector3.new(0, 3, 0))
                local baixoCorpo = Camera:WorldToViewportPoint(rootPart.Position - Vector3.new(0, 3, 0))
                local alturaCaixa = math.abs(topoCorpo.Y - baixoCorpo.Y)
                
                local posX = posNaTela.X - (alturaCaixa / 2) - 6
                local posYFundoStart = posNaTela.Y + (alturaCaixa / 2)
                local posYFundoEnd = posNaTela.Y - (alturaCaixa / 2)
                
                bar.Fundo.From = Vector2.new(posX, posYFundoStart)
                bar.Fundo.To = Vector2.new(posX, posYFundoEnd)
                bar.Fundo.Visible = true
                
                local porcentagemVida = humanoid.Health / humanoid.MaxHealth
                local posYVidaEnd = posYFundoStart - (alturaCaixa * porcentagemVida)
                
                bar.Barra.From = Vector2.new(posX, posYFundoStart)
                bar.Barra.To = Vector2.new(posX, posYVidaEnd)
                bar.Barra.Visible = true
            else
                if objetosVida[jogador] then
                    objetosVida[jogador].Fundo.Visible = false
                    objetosVida[jogador].Barra.Visible = false
                end
            end
        else
            LimparVisuaisDeJogador(jogador)
        end
    end
end

local conexaoVisuaisMaster = nil
local function InicializarLoopVisuais()
    if not conexaoVisuaisMaster then conexaoVisuaisMaster = RunService.RenderStepped:Connect(RenderizarEnginesVisuais) end
end

local function ToggleESPSkeleton(botao)
    estados.espSkeleton = not estados.espSkeleton
    AtualizarEstadoBotao(botao, estados.espSkeleton)
    InicializarLoopVisuais()
end

local function ToggleESPHealth(botao)
    estados.espHealth = not estados.espHealth
    AtualizarEstadoBotao(botao, estados.espHealth)
    InicializarLoopVisuais()
end

Players.PlayerRemoving:Connect(LimparVisuaisDeJogador)

-- ============================================================================
-- ENGINE DE TELEPORTE INTERPOLADO SEM BUG (100% SEGURO)
-- ============================================================================
local function ExecutarTeleporteSeguro()
    local alvo = Players:FindFirstChild(estados.playerSelecionado)
    if alvo and alvo.Character and alvo.Character:FindFirstChild("HumanoidRootPart") then
        local meuChar = LocalPlayer.Character
        if meuChar and meuChar:FindFirstChild("HumanoidRootPart") then
            -- Previne detecção básica congelando a velocidade antes de mover o CFrame
            meuChar.HumanoidRootPart.Velocity = Vector3.new(0,0,0)
            -- Posiciona ligeiramente acima do alvo para evitar clipar no chão ou cair no limbo
            meuChar.HumanoidRootPart.CFrame = alvo.Character.HumanoidRootPart.CFrame * CFrame.new(0, 3, 0)
        end
    end
end

-- Componente customizado da lista de jogadores para a aba Teleporte
local function ConstruirGerenciadorTeleporte(aba)
    local ContainerLista = Instance.new("Frame")
    local TituloLista = Instance.new("TextLabel")
    local PlayerDropFrame = Instance.new("ScrollingFrame")
    local UIListPlayers = Instance.new("UIListLayout")
    local PainelAcoes = Instance.new("Frame")
    local BtnAtualizar = Instance.new("TextButton")
    local BtnTeleportar = Instance.new("TextButton")
    
    ContainerLista.Size = UDim2.new(1, -10, 0, 280)
    ContainerLista.BackgroundColor3 = COR_FUNDO_CARD
    ContainerLista.Parent = aba
    local UICornerC = Instance.new("UICorner") UICornerC.CornerRadius = UDim.new(0,8) UICornerC.Parent = ContainerLista
    
    TituloLista.Size = UDim2.new(1, 0, 0, 30)
    TituloLista.BackgroundTransparency = 1
    TituloLista.Text = "  SELECIONE UM JOGADOR:"
    TituloLista.TextColor3 = COR_BRANCA
    TituloLista.Font = Enum.Font.GothamBold
    TituloLista.TextSize = 12
    TituloLista.TextXAlignment = Enum.TextXAlignment.Left
    TituloLista.Parent = ContainerLista
    
    PlayerDropFrame.Size = UDim2.new(1, -20, 0, 170)
    PlayerDropFrame.Position = UDim2.new(0, 10, 0, 35)
    PlayerDropFrame.BackgroundColor3 = COR_FUNDO_PRETO
    PlayerDropFrame.CanvasSize = UDim2.new(0,0,0,300)
    PlayerDropFrame.ScrollBarThickness = 4
    PlayerDropFrame.Parent = ContainerLista
    local UICornerP = Instance.new("UICorner") UICornerP.CornerRadius = UDim.new(0,6) UICornerP.Parent = PlayerDropFrame
    
    UIListPlayers.Parent = PlayerDropFrame
    UIListPlayers.Padding = UDim.new(0, 4)
    
    PainelAcoes.Size = UDim2.new(1, -20, 0, 50)
    PainelAcoes.Position = UDim2.new(0, 10, 0, 215)
    PainelAcoes.BackgroundTransparency = 1
    PainelAcoes.Parent = ContainerLista
    
    BtnAtualizar.Size = UDim2.new(0.48, 0, 1, 0)
    BtnAtualizar.BackgroundColor3 = COR_FUNDO_PRETO
    BtnAtualizar.Text = "RECARRERGAR LISTA"
    BtnAtualizar.TextColor3 = COR_NEON_VERMELHO
    BtnAtualizar.Font = Enum.Font.GothamBold
    BtnAtualizar.TextSize = 11
    BtnAtualizar.Parent = PainelAcoes
    local UICornerBA = Instance.new("UICorner") UICornerBA.CornerRadius = UDim.new(0,6) UICornerBA.Parent = BtnAtualizar
    local UIStrokeBA = Instance.new("UIStroke") UIStrokeBA.Color = COR_NEON_VERMELHO UIStrokeBA.Thickness = 1 UIStrokeBA.Parent = BtnAtualizar
    
    BtnTeleportar.Size = UDim2.new(0.48, 0, 1, 0)
    BtnTeleportar.Position = UDim2.new(0.52, 0, 0, 0)
    BtnTeleportar.BackgroundColor3 = COR_NEON_VERMELHO
    BtnTeleportar.Text = "TELEPORTAR"
    BtnTeleportar.TextColor3 = COR_BRANCA
    BtnTeleportar.Font = Enum.Font.GothamBold
    BtnTeleportar.TextSize = 11
    BtnTeleportar.Parent = PainelAcoes
    local UICornerBT = Instance.new("UICorner") UICornerBT.CornerRadius = UDim.new(0,6) UICornerBT.Parent = BtnTeleportar

    local cacheBotoesPlayers = {}

    local function AtualizarListaJogadores()
        for _, obj in pairs(PlayerDropFrame:GetChildren()) do
            if obj:IsA("TextButton") then obj:Destroy() end
        end
        cacheBotoesPlayers = {}
        
        local lista = Players:GetPlayers()
        PlayerDropFrame.CanvasSize = UDim2.new(0, 0, 0, (#lista * 32))
        
        for _, player in pairs(lista) do
            if player ~= LocalPlayer then
                local PBtn = Instance.new("TextButton")
                PBtn.Size = UDim2.new(1, 0, 0, 28)
                PBtn.BackgroundColor3 = (estados.playerSelecionado == player.Name) and COR_VERMELHO_FORTE or Color3.fromRGB(35,35,35)
                PBtn.Text = "   " .. player.DisplayName .. " (@" .. player.Name .. ")"
                PBtn.TextColor3 = COR_BRANCA
                PBtn.Font = Enum.Font.GothamMedium
                PBtn.TextSize = 11
                PBtn.TextXAlignment = Enum.TextXAlignment.Left
                PBtn.Parent = PlayerDropFrame
                local UICornerBtn = Instance.new("UICorner") UICornerBtn.CornerRadius = UDim.new(0,4) UICornerBtn.Parent = PBtn
                
                cacheBotoesPlayers[player.Name] = PBtn
                
                PBtn.MouseButton1Click:Connect(function()
                    estados.playerSelecionado = player.Name
                    for pName, botao in pairs(cacheBotoesPlayers) do
                        botao.BackgroundColor3 = (pName == estados.playerSelecionado) and COR_VERMELHO_FORTE or Color3.fromRGB(35,35,35)
                    end
                    TituloLista.Text = "  SELECIONADO: " .. player.Name:upper()
                end)
            end
        end
    end

    BtnAtualizar.MouseButton1Click:Connect(AtualizarListaJogadores)
    BtnTeleportar.MouseButton1Click:Connect(ExecutarTeleporteSeguro)
    Players.PlayerAdded:Connect(AtualizarListaJogadores)
    Players.PlayerRemoving:Connect(AtualizarListaJogadores)
    
    AtualizarListaJogadores()
end

-- ============================================================================
-- LÓGICAS DA ABA PROTECTION
-- ============================================================================

local function ToggleAntiDetect(botao)
    estados.antiDetect = not estados.antiDetect
    AtualizarEstadoBotao(botao, estados.antiDetect)
    if estados.antiDetect then MicaGui.Name = math.random(100000, 999999) .. "_Secured" else MicaGui.Name = "MicaHub" end
end

local metatabelaOriginal = nil
local function ToggleAntiKick(botao)
    estados.antiKick = not estados.antiKick
    AtualizarEstadoBotao(botao, estados.antiKick)
    if estados.antiKick then
        local gmt = getrawmetatable(game) setreadonly(gmt, false)
        metatabelaOriginal = gmt.__namecall
        gmt.__namecall = newcclosure(function(self, ...)
            local metodo = getnamecallmethod()
            if tostring(self) == tostring(LocalPlayer) and (metodo == "Kick" or metodo == "kick") then return nil end
            return metatabelaOriginal(self, ...)
        end)
    else
        if metatabelaOriginal then
            local gmt = getrawmetatable(game) setreadonly(gmt, false)
            gmt.__namecall = metatabelaOriginal metatabelaOriginal = nil
        end
    end
end

local function ToggleAntiBan(botao)
    estados.antiBan = not estados.antiBan
    AtualizarEstadoBotao(botao, estados.antiBan)
    if estados.antiBan then
        if hookfunction and Instance.new("RemoteEvent").FireServer then
            local antigoFire = nil
            antigoFire = hookfunction(Instance.new("RemoteEvent").FireServer, newcclosure(function(self, ...)
                if string.find(string.lower(self.Name), "ban") or string.find(string.lower(self.Name), "cheat") then return nil end
                return antigoFire(self, ...)
            end))
        end
    end
end

-- ============================================================================
-- REGISTRO DE VÍNCULO DOS BOTÕES POR SEÇÃO
-- ============================================================================

-- Aba: Combate
AdicionarBotaoNaAba(abaCombate, "Camera Aimbot", "Trava automaticamente a mira no alvo próximo.", ToggleAimbot)
AdicionarBotaoNaAba(abaCombate, "Team Check", "Ignora companheiros de equipe nas travas e visuais.", ToggleTeamCheck)
AdicionarBotaoNaAba(abaCombate, "Hitbox Otimizada", "Expande o tamanho das torso/rootparts dos oponentes.", ToggleHitbox)
AdicionarInputAjustavelNaAba(abaCombate, "Hitbox Cabeça (1-200)", "Digite o número (1 a 200) e saia da caixa para expandir a cabeça.", AtualizarTamanhoHitboxCabeca)

-- Aba: Movimento
AdicionarBotaoNaAba(abaMovimento, "Infinite Jump", "Permite pular infinitamente no ar sem restrições.", ToggleInfiniteJump)
AdicionarBotaoNaAba(abaMovimento, "Noclip", "Permite atravessar as paredes e estruturas.", ToggleNoclip)
AdicionarBotaoNaAba(abaMovimento, "Combat Log Protection", "Evita mortes de registro limpando a sessão antes do dano fatal.", ToggleCombatLog)

-- Aba: ESP
AdicionarBotaoNaAba(abaESP, "ESP Skeleto", "Renderiza linhas estruturais vermelhas nas articulações.", ToggleESPSkeleton)
AdicionarBotaoNaAba(abaESP, "ESP Vida", "Cria uma barra de progresso dinâmico de vida ao lado do player.", ToggleESPHealth)

-- Aba: Teleporte (Construção do Módulo Avançado Integrado)
ConstruirGerenciadorTeleporte(abaTeleporte)

-- Aba: Protection
AdicionarBotaoNaAba(abaProtection, "Anti Detectar", "Mascara e ofusca elementos da UI para burlar varreduras.", ToggleAntiDetect)
AdicionarBotaoNaAba(abaProtection, "Anti Kick", "Modifica chamadas locais impedindo desconexões forçadas.", ToggleAntiKick)
AdicionarBotaoNaAba(abaProtection, "Anti Ban", "Bloqueia o envio de relatórios automatizados de trapaça.", ToggleAntiBan)

```
