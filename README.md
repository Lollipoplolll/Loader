local GameScripts = {
    [103854444055060] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/Lollipoplolll/SilentAssasins/refs/heads/main/README.md"))()
    end,

    [101272402522756] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/Lollipoplolll/BBQBATTLES/refs/heads/main/README.md", true))()
    end,

    [133609054222738] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/Lollipoplolll/SniperVSRunners/refs/heads/main/README.md"))()
    end,

    [120851538706364] = function()
        loadstring(game:HttpGet("https://raw.githubusercontent.com/Lollipoplolll/Murder-Duels/refs/heads/main/README.md", true))()
    end,
}

local CurrentGame = game.PlaceId

if GameScripts[CurrentGame] then
    GameScripts[CurrentGame]()
else
    warn("Unsupported Game My G:", CurrentGame)
end
