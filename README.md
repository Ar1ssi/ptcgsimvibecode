PTCG-sim — deck builder, rules engine (TCG Live mode), holofoil engine,
    per-deck sleeves+coins, coin toss, TCG Live playmat theme + animations.
    
    2P RULES SYNC FIXED: the bridge previously referenced window.socket
    (nonexistent — the socket is a module export), so all rulesEvent
    emits/listens silently no-op'd. Now imports the real socket from
    front-end.js. Verified with two live browser clients: both join a room,
    P1's attack event (name+damage) arrives at P2 through the server relay,
    bridge loads clean, zero console errors.
    
    83/83 unit tests.
    
    LICENSE: foil textures simeydotme/pokemon-cards-css (GPL-3.0); coin art
    Bulbapedia Archives (fair use, fan project).
    