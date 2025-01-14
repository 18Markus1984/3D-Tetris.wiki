### Materials Required
- ESPduino (ESP32-based).  
- Toggle switch.  
- USB-C power supply.  
- Heat shrink tubing for securing connections.  
- Insulated wires for connections. 


### Wiring Diagram
![wiring_diagram](https://github.com/user-attachments/assets/5437ad95-5c19-4421-8fae-848cdf8f6ef2)

### Step-by-Step Guide  

#### 1. Connecting the ESPduino  
- Solder the **Digital Pin 16** of the ESPduino to the data input of the LED matrix.  
- Connect the **5V** and **GND** lines from the matrix to the ESPduino.  

#### 2. Adding a Power Switch  
- Install a toggle switch between the power source and the circuit.  
- Use heat shrink tubing to insulate all connections.  

#### 3. Testing the Circuit  
- Upload a simple animation program to the ESPduino.  
- Verify that the entire matrix responds as expected.  
- Check for loose or misaligned connections and fix them if necessary.  

---
### Troubleshooting Tips
- Signal continuity: Verify that the cabel for the Digital Pin 16 is connected to the correct pin and doesn't have a loose contact