-- Supondo que este script esteja dentro do botão "tp base"
local button = script.Parent
local players = game:GetService("Players")
local player = players.LocalPlayer

-- Define a posição da sua base:
local posBase = Vector3.new(0,10,0) -- altere para sua base real

-- Função fictícia para checar se o player tem brainrot roubado
local function temBrainrot()
    -- Você deve MODIFICAR isso para seu sistema real!
    -- Por exemplo, checar em um valor BoolValue, Status, leaderstats, etc.
    return player:FindFirstChild("TemBrainrot") and player.TemBrainrot.Value == true
end

button.MouseButton1Click:Connect(function()
    -- Só teleporta se o player estiver com brainrot roubado
    if temBrainrot() then
        local char = player.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char.HumanoidRootPart.CFrame = CFrame.new(posBase)
        end
    else
        -- Mensagem opcional
        print("Você precisa pegar um brainrot antes de teleportar!")
    end
end)
