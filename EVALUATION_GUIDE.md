# Apex Legends Data Interpretation Guide

## Ultimate Cooldown Values
- **"ultimate_cooldown": "0"** = Ultimate is NOT ready (0% charged)
- **"ultimate_cooldown": "100"** = Ultimate is ready to use (100% charged)
- **Higher values** = More charged, closer to being usable

## Common Item ID Mappings
- **unknown_167** = Light Ammo
- **unknown_169** = Energy Ammo  
- **unknown_217** = Grenades (Arc Star, Frag, etc.)
- **unknown_219** = Small heals (Syringes, Shield Cells)
- **unknown_253** = Larger heals (Med Kit, Shield Battery)

## Game Phases
- **"phase": "lobby"** = In lobby/menu
- **"phase": "landed"** = Just landed from dropship
- **"phase": "active"** = Active gameplay
- **"phase": "ended"** = Match ended

## Match States  
- **"match_state": "active"** = Match in progress
- **"match_state": "inactive"** = Match ended/lobby

## Notes for AI Analysis
- Always check ultimate_cooldown values carefully
- Cross-reference weapon data with visual HUD elements
- Pay attention to squad counts and ring timers for match progression
- Inventory amounts help identify item types (e.g., 36 ammo vs 4 heals)