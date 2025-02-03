```mermaid
graph TD;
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
    CheckLines -->|Lines found| RemoveLines["Remove lines"];
    RemoveLines --> UpdateScore["Update score"];
    UpdateScore --> GameLoop;
    
    CheckLines -->|No lines| GameLoop;
    
    GameLoop -->|Game over| GameOver["Game Over"];
    GameOver --> WaitForClient;
```
```mermaid
classDiagram
    class Tetromino {
        +int id
        +string color
        +int[][] blocks
        +Tetromino(int id, string color, int[][] blocks)
        +rotateX()
        +rotateY()
        +rotateZ()
    }

    class GameBoard {
        +int width
        +int height
        +Tetromino currentPiece
        +placePiece(Tetromino piece)
        +checkCollision(Tetromino piece)
        +clearLines()
    }

    class Game {
        +bool isRunning
        +GameBoard board
        +startGame()
        +updateGame()
        +endGame()
    }

    Tetromino <|-- GameBoard : "Uses"
    GameBoard <|-- Game : "Controls"
```