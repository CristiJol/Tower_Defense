# Tower Defense

A tower defense game built in **C# with Windows Forms**, developed as a university project.

## Gameplay
- Enemies advance in waves along a path toward the castle
- The player places towers on a tile grid to stop them
- Towers detect enemies in range and fire projectiles
- Castle health decreases when enemies get through
- Start screen, pause screen and victory screen included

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
