# Cryptarium — standalone prototype
Open index.html alongside game.js on a desktop browser, or upload both files to any static web host for mobile browser play. No dependencies, accounts or paid APIs. Local browser storage saves progress where supported. This is a new save, not a migration of the chat preview.

The prototype includes 28 species, six region encounter lists, tactical hex placement, automatic combat, capture choices, seals, training, manifestations, daily quests, habitats and relics. Artwork uses emoji placeholders. Combat is discrete-step rather than animated real-time; several abilities share implementations. Balance is provisional. No multiplayer or native app packaging. The v0.5 ideas are not implemented.

Source: index.html (layout and styles), game.js (data, combat and progression). For local development, run `python -m http.server 8000` in this folder and open http://localhost:8000.
