# Overview
A World provides the following features for a game client:
- Information about the global world state:
  - World map (static)
  - Zone wide announcements (dynamic)
- Player state information:
  - Health
  - Inventory
  - Money
- Player environment information:
  - Position
  - Observable entities (players, AIs) in range
  - Announcements in range

# Interface
The interface to a world is via three means:
- Queries:
  - Get player health
  - Get world map
- Actions:
  - Update player location
  - Purchase boom-stick
  - Drink health potion "930fbe0a-4571-4604-a01d-c91691c014c5"
  - Attack spider "5e15a9ef-7d2f-4ac3-9716-223ca24d3d52"
- Events:
  - Damaged by poison, health dropped to 24
  - Player position corrected to [2312, -9531, 224]
  - Spider "5e15a9ef-7d2f-4ac3-9716-223ca24d3d52" at [2312, -9214, 223]
