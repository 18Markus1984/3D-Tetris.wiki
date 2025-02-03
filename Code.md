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


---

# **🟢 Flowchart Walkthrough: How the Code Works**
### **(ESP32 Tetris Game Logic)**  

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

---

## **🔵 1. ESP32 Initialization**
**(Steps: `ESP32 starts` → `Initialize WiFi`)**  
- When the ESP32 is powered on, it **initializes the WiFi connection**.  
- The ESP32 can either **connect to an existing network** or **set up an access point (AP mode)**.  
- This allows users to **connect via a web browser** and control the game remotely.

📌 **Code responsible for this step:**
```cpp
WiFi.begin(ssid, password);  // Connect to WiFi network
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request) {
    request->send_P(200, "text/html", index_html); // Send HTML page
});
server.begin();  // Start web server
```

---

## **🟢 2. Loading the Web Interface**
**(Step: `Load webpage from html.h`)**  
- The ESP32 **hosts a local web page** stored in `html.h`.  
- This **web page serves as the UI**, allowing players to interact with the game.  
- The page includes:
  - A **start button** to begin the game.  
  - **Control buttons** for moving and rotating the Tetris pieces.  
  - A **canvas** to display the game board.  

📌 **How the HTML is loaded:**
```cpp
static const char *index_html = R"--espform--(
<!DOCTYPE html>
<html>
<head> <title>3D Tetris</title> </head>
<body>
    <button id="startButton">Start</button>
    <canvas id="gameCanvas"></canvas>
    <script> /* JavaScript to control game */ </script>
</body>
</html>
)--espform--";
```

---

## **🟡 3. Waiting for Player Input**
**(Step: `Wait for client requests`)**  
- The ESP32 is now **waiting for the player to interact** with the web interface.  
- When the **"Start" button is pressed**, the ESP32 receives an HTTP request and starts the game.

📌 **JavaScript sends the start command:**
```js
document.getElementById('startButton').addEventListener('click', function() {
    fetch('/startGame');  // Sends request to ESP32 to start the game
});
```

📌 **ESP32 processes the start request:**
```cpp
server.on("/startGame", HTTP_GET, [](AsyncWebServerRequest *request) {
    isGameRunning = true;
    request->send(200, "text/plain", "Game Started");
});
```

---

## **🟠 4. Game Loop Execution**
**(Step: `Game loop`)**  
- The ESP32 runs a **loop** that continuously updates the game state.  
- This includes **handling user inputs**, **moving pieces**, **checking collisions**, and **updating the display**.  

📌 **Core game loop in ESP32:**
```cpp
void loop() {
    if (isGameRunning) {
        checkInputs();  // Process movement/rotation inputs
        updateGame();   // Move the falling piece
        drawGame();     // Send updated game state to the webpage
    }
}
```

---

## **🔵 5. Handling User Inputs**
**(Steps: `Movement input received` → `Update piece position`)**  
- The ESP32 **receives input from the player** (e.g., move left, right, rotate).  
- The piece position is updated accordingly.  

📌 **JavaScript sends move request:**
```js
document.getElementById('moveLeft').addEventListener('click', function() {
    fetch('/move?dir=left');  // Send request to ESP32
});
```

📌 **ESP32 processes movement:**
```cpp
server.on("/move", HTTP_GET, [](AsyncWebServerRequest *request) {
    String direction = request->getParam("dir")->value();
    if (direction == "left") currentPiece.x--;
    else if (direction == "right") currentPiece.x++;
    request->send(200, "text/plain", "Moved");
});
```

---

## **🟢 6. Checking Collision and Placing Pieces**
**(Steps: `Piece falls` → `Check collision` → `Place piece`)**  
- The game **checks if the falling piece has hit the ground or another block**.  
- If a collision is detected, the piece is **placed on the board**, and a new piece is generated.  

📌 **Collision detection:**
```cpp
bool checkCollision(Tetromino piece) {
    for (int i = 0; i < piece.blocks.length; i++) {
        int x = piece.blocks[i][0];
        int y = piece.blocks[i][1];
        if (board[y][x] != EMPTY) return true;  // Collision detected
    }
    return false;
}
```

---

## **🟡 7. Clearing Lines and Updating Score**
**(Steps: `Check for complete lines` → `Remove lines` → `Update score`)**  
- If a **row is completely filled**, it is removed, and the score is increased.  
- The game **sends the updated score to the webpage**.  

📌 **Checking and clearing lines:**
```cpp
void checkLines() {
    for (int y = 0; y < BOARD_HEIGHT; y++) {
        if (isFullRow(y)) {
            removeRow(y);
            score += 10;  // Increase score
        }
    }
}
```

📌 **Updating the score on the webpage:**
```js
fetch('/getScore').then(response => response.text()).then(score => {
    document.getElementById('scoreText').innerText = score;
});
```

---

## **🔴 8. Game Over Check**
**(Steps: `Game Over?` → `Yes` → `Game Over`)**  
- If a new piece **cannot be placed at the top**, the game **ends**.  
- The ESP32 **sends a Game Over message to the webpage**.  

📌 **Checking for Game Over:**
```cpp
bool isGameOver() {
    return checkCollision(newPiece);
}
```

📌 **Displaying Game Over in JavaScript:**
```js
if (gameOver) {
    document.getElementById('gameOverPopup').style.display = 'block';
}
```

---

# **🎮 Summary**
- **ESP32 initializes WiFi** and **serves the game webpage**.  
- **Player interacts with the web page**, and **ESP32 handles requests**.  
- **Game loop runs**, processing **movement, rotation, collisions, and line clearing**.  
- **Score updates dynamically**, and the **game ends when no more moves are possible**.  
