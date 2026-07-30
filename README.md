local GameScripts = {
    -- Silent Assassins
    [103854444055060] = "https://raw.githubusercontent.com/Lollipoplolll/SilentAssasins/refs/heads/main/README.md",

    -- BBQ Battles
    [101272402522756] = "https://raw.githubusercontent.com/Lollipoplolll/BBQBATTLES/refs/heads/main/README.md",

    -- Sniper VS Runners
    [133609054222738] = "https://raw.githubusercontent.com/Lollipoplolll/SniperVSRunners/refs/heads/main/README.md",

    -- Murder Duels
    [120851538706364] = "https://raw.githubusercontent.com/Lollipoplolll/Murder-Duels/refs/heads/main/README.md",

    -- One Tap (added your actual PlaceId)
    [90568084448279] = "https://raw.githubusercontent.com/Lollipoplolll/OneTap/refs/heads/main/README.md",
    [85207102870777] = "https://raw.githubusercontent.com/Lollipoplolll/OneTap/refs/heads/main/README.md",

    -- Bottle Flip
    [75626443136851] = "https://raw.githubusercontent.com/Lollipoplolll/-1BottleFlip/refs/heads/main/README.md",
}

local placeId = game.PlaceId
local gameId = game.GameId

local url = GameScripts[placeId] or GameScripts[gameId]

if url then
    print("Loading script for:", placeId)

    local success, err = pcall(function()
        loadstring(game:HttpGet(url))()
    end)

    if not success then
        warn("Failed loading script:")
        warn(err)
    end
else
    warn("Unsupported Game")
    warn("PlaceId:", placeId)
    warn("GameId:", gameId)
end
