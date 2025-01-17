### Materials Required
- [ESPduino (ESP32-based)](https://de.aliexpress.com/item/1005005658268195.html?spm=a2g0o.order_list.order_list_main.145.55055c5fdmeaAl&gatewayAdapt=glo2deu)  
- [Toggle switch](https://de.aliexpress.com/item/4000043104176.html?spm=a2g0o.productlist.main.23.53bddseCdseC7q&algo_pvid=ff710640-5e97-4609-be5c-ae1f6aacec07&aem_p4p_detail=20250116073755909449983627140001024805&algo_exp_id=ff710640-5e97-4609-be5c-ae1f6aacec07-11&pdp_npi=4%40dis%21EUR%215.59%215.59%21%21%2141.26%2141.26%21%40211b815c17370418749732924e2606%2110000000096384802%21sea%21DE%212686912019%21X&curPageLogUid=4bqRemofoRqN&utparam-url=scene%3Asearch%7Cquery_from%3A&search_p4p_id=20250116073755909449983627140001024805_3)  
- [USB-C power supply](https://de.aliexpress.com/item/1005007593502706.html?spm=a2g0o.order_list.order_list_main.23.55055c5fdmeaAl&gatewayAdapt=glo2deu)  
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