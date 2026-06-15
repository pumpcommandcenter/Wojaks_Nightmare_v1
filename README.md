# Wojaks_Nightmare_v1
Full restructure build 
Wojaks_Nightmares/
├── project.godot
├── export_presets.cfg
├── .gitignore
├── README.md
│
├── assets/
│   ├── sprites/
│   │   ├── player/
│   │   ├── enemies/
│   │   ├── bosses/
│   │   └── ui/
│   ├── textures/
│   │   ├── posters/               # Church of the Pump poster
│   │   └── backgrounds/
│   ├── audio/
│   │   ├── music/
│   │   └── sfx/
│   └── particles/
│
├── scenes/
│   ├── player/
│   │   └── Player.tscn
│   ├── enemies/
│   │   ├── MadChadler.tscn
│   │   ├── MadChadler_Gunner.tscn
│   │   ├── MadChadler_Heavy.tscn
│   │   └── MadChadler_Elite.tscn
│   ├── bosses/
│   │   ├── REKT.tscn
│   │   ├── FalseMoonAttack.tscn
│   │   ├── RUGPULL_Overlord.tscn
│   │   └── LegionOfLiquidation.tscn
│   ├── levels/
│   │   ├── Level1.tscn
│   │   ├── Level2_GothicCathedral.tscn
│   │   ├── Level3_AcidicVoid.tscn
│   │   └── Level4_FinalCathedral.tscn
│   ├── ui/
│   │   ├── MainMenu.tscn
│   │   ├── OptionsMenu.tscn
│   │   ├── SpellUI.tscn
│   │   ├── FaithMeter.tscn
│   │   ├── BossHealthBar.tscn
│   │   ├── GameOver.tscn
│   │   └── VictoryScreen.tscn
│   ├── cinematics/
│   │   └── EndingCinematic.tscn
│   └── checkpoints/
│       └── Checkpoint.tscn
│
├── scripts/
│   ├── player/
│   │   └── Player.gd
│   ├── enemies/
│   ├── bosses/
│   │   ├── REKT.gd
│   │   ├── FalseMoonAttack.gd
│   │   ├── RUGPULL_Overlord.gd
│   │   └── LegionOfLiquidation.gd
│   ├── platforms/
│   │   └── DissolvingPlatform.gd
│   ├── ui/
│   ├── systems/
│   │   ├── SaveSystem.gd          # Autoload
│   │   ├── AudioManager.gd        # Autoload
│   │   ├── DifficultyManager.gd   # Autoload
│   │   └── ObjectPool.gd          # Autoload
│   └── cinematics/
│       └── EndingCinematic.gd
│
├── shaders/
│   ├── acid_particle.gdshader
│   ├── chromatic_aberration.gdshader
│   ├── acid_screen_effect.gdshader
│   └── gothic_lighting.gdshader
│
├── autoloads/                       # Optional but recommended for clarity
│
├── addons/
│
└── build/                           # Export output (add to .gitignore)
# Godot 4
.godot/
export_presets.cfg
build/
*.import
*.tmp

# OS
.DS_Store
Thumbs.db