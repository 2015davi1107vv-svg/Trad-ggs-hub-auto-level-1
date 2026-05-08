-- Script de Automação Sea 1 ao 3
local Meta = 1800
local Player = game.Players.LocalPlayer

task.spawn(function()
    while task.wait(1) do
        local Level = Player.Data.Level.Value
        if Level >= Meta then 
            print("Meta batida!")
            return 
        end
        -- A lógica de farm e hit kill que a gente montou fica aqui
    end
end)

-- Execute a função de ataque rápido
print("Script Carregado com Sucesso!")
