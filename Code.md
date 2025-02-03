```mermaid
graph TD;
    Start["ESP32 startet"] --> InitWiFi["WiFi initialisieren"];
    InitWiFi --> LoadWebPage["Webseite aus html.h laden"];
    LoadWebPage --> WaitForClient["Auf Client-Anfragen warten"];
    
    WaitForClient -->|Start-Button gedrückt| StartGame["Spiel starten"];
    StartGame --> GameLoop["Spiel-Loop"];
    
    GameLoop -->|Bewegungseingabe erhalten| UpdatePosition["Position des Steins aktualisieren"];
    UpdatePosition --> GameLoop;
    
    GameLoop -->|Rotationseingabe erhalten| RotatePiece["Stein rotieren"];
    RotatePiece --> GameLoop;
    
    GameLoop -->|Stein fällt| CheckCollision["Kollision prüfen"];
    CheckCollision -->|Kollision erkannt| PlacePiece["Stein platzieren"];
    PlacePiece --> CheckLines["Vollständige Linien prüfen"];
    CheckLines -->|Linien gefunden| RemoveLines["Linien entfernen"];
    RemoveLines --> UpdateScore["Punkte aktualisieren"];
    UpdateScore --> GameLoop;
    
    CheckLines -->|Keine Linie| GameLoop;
    
    GameLoop -->|Spiel vorbei| GameOver["Game Over"];
    GameOver --> WaitForClient;
```