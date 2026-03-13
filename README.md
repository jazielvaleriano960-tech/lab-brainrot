-- Brainrot Laboratory Function Panel

-- Importar módulos necessários
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

-- Configurações do painel
local panel = Instance.new("ScreenGui")
panel.Name = "FunctionPanel"
panel.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Função para criar botões
function createButton(text, position, callback)
    local button = Instance.new("TextButton")
    button.Text = text
    button.Size = UDim2.new(0, 100, 0, 40)
    button.Position = position
    button.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.TextSize = 14
    button.Parent = panel
    
    button.MouseButton1Click:Connect(callback)
    return button
end

-- Função para correr rápido
function enableFastRun()
    local player = Players.LocalPlayer
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    
    -- Configurar velocidade de movimento
    local originalSpeed = humanoid.WalkSpeed
    humanoid.WalkSpeed = 100
    
    -- Conectar evento para resetar velocidade
    RunService.Heartbeat:Connect(function()
        if not player:FindFirstChild("FastRunEnabled") then
            humanoid.WalkSpeed = originalSpeed
        end
    end)
    
    player:SetAttribute("FastRunEnabled", true)
end

-- Função para pular infinito
function enableInfiniteJump()
    local player = Players.LocalPlayer
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    
    -- Conectar evento para permitir pulo infinito
    local canJump = true
    humanoid:GetPropertyChangedSignal("Jump"):Connect(function()
        if canJump then
            humanoid.Jump = true
        end
    end)
    
    -- Conectar evento para resetar pulo
    RunService.Heartbeat:Connect(function()
        if not player:FindFirstChild("InfiniteJumpEnabled") then
            canJump = true
        end
    end)
    
    player:SetAttribute("InfiniteJumpEnabled", true)
end

-- Criar painel de funções
createButton("Correr Rápido", UDim2.new(0, 10, 0, 10), enableFastRun)
createButton("Pulo Infinito", UDim2.new(0, 10, 0, 60), enableInfiniteJump)
createButton("Resetar", UDim2.new(0, 10, 0, 110), function()
    local player = Players.LocalPlayer
    player:SetAttribute("FastRunEnabled", nil)
    player:SetAttribute("InfiniteJumpEnabled", nil)
end)
