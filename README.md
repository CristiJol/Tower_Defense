# Tower Defense

A tower defense game built in **C# with Windows Forms**, developed as a
university project and improved afterwards.

## Gameplay
- Enemies advance in **3 waves** along a path toward the castle; each wave
  brings more enemies with more health
- The player places three types of towers (different range, cost and damage)
  on a tile grid to stop them
- Towers detect the nearest enemy in range and fire projectiles
- Enemies show a **health bar**; defeating one earns gold for new towers
- Castle health decreases when enemies get through
- Start screen, pause screen (Esc) and victory screen included

## Tech
C# · .NET / Windows Forms · OOP · 2D rendering with System.Drawing

## Code structure
- `Engine.cs` — game loop, waves, movement, shooting and win/lose logic
- `Enemy.cs`, `Tower.cs`, `Projectile.cs` — game entities
- `Tile.cs`, `PathPoint.cs` — map grid and enemy path
- `Form1.cs` and the other forms — UI screens (start, pause, victory)

## How to run
1. Open `Tower_Defense.sln` in Visual Studio.
2. Build and run the `Tower_Defense` project (Windows required).

## What I practised
Object-oriented design, game-loop logic, collision detection, collections
management and event-driven UI programming.
