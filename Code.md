```mermaid
flowchart LR;
    Start["ESP32 starts"] --> InitWiFi["Initialize WiFi"];
    InitWiFi --> LoadWebPage["Load webpage from html.h"];
    LoadWebPage --> WaitForClient["Wait for client requests"];
    
    WaitForClient -->|Start button pressed| StartGame["Start game"];
    StartGame --> GameLoop["Game loop"];
    
    GameLoop -->|Movement input received| UpdatePosition["Update piece position"];
    UpdatePosition --> GameLoop;
    
    GameLoop -->|Rotation input received| RotatePiece["Rotate piece"];
    RotatePiece --> GameLoop;
    
    GameLoop -->|Piece falls| CheckCollision["Check collision"];
    CheckCollision -->|Collision detected| PlacePiece["Place piece"];
    
    PlacePiece --> CheckLines["Check for complete lines"];
    
    CheckLines -->|Lines found| RemoveLines["Remove lines"] --> UpdateScore["Update score"] --> GameLoop;
    CheckLines -->|No lines| GameLoop;
    
    GameLoop -->|Game over check| Decision{Game Over?};
    
    Decision -->|Yes| GameOver["Game Over"] --> WaitForClient;
    Decision -->|No| GameLoop;
```