# ⚙️ Customizing the Game

### Changing Player Settings
- Navigate to the `PlayerSettingsModel` in the Inspector.
- Adjust values like movement speed, jump height, and sensitivity.

### Adjusting Weapons
- Open `WeaponSettingsModel` to tweak sway, aiming time, and animation speeds.

### Adding New Levels
1. Create a new scene.
2. Add the player prefab and environment.
3. Create a level end trigger using `scr_EndOfLevel.cs`.

### Adding New Enemies
1. Create a new enemy prefab.
2. Attach `scr_Enemy.cs` and set `enemyHealth`.
