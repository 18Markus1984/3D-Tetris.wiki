### Materials Required  
- 3D-printed components (CAD files provided in NX12 format)  
- [Brass inserts with M3 threads](https://de.aliexpress.com/item/1005004629314742.html?algo_pvid=8ee39699-1423-4261-904e-4da7285cd123&algo_exp_id=8ee39699-1423-4261-904e-4da7285cd123-1&pdp_npi=4%40dis%21EUR%214.99%214.99%21%21%215.02%215.02%21%40211b612817370416284807391ea36c%2112000029896431128%21sea%21DE%212686912019%21X&curPageLogUid=ccQduaoCzpAZ&utparam-url=scene%3Asearch%7Cquery_from%3A) (16 in total)  
- [M3 screws](https://de.aliexpress.com/item/32810872544.html?spm=a2g0o.productlist.main.1.7164SyJ3SyJ3Wx&algo_pvid=8219d488-5688-4af5-b3bd-1bea7f0208a7&algo_exp_id=8219d488-5688-4af5-b3bd-1bea7f0208a7-0&pdp_npi=4%40dis%21EUR%211.24%211.24%21%21%211.25%211.25%21%40210384cc17370416536987013ee473%2112000037536050540%21sea%21DE%212686912019%21X&curPageLogUid=96ZRf31Rjaia&utparam-url=scene%3Asearch%7Cquery_from%3A) for assembly  
- [Plexiglas sheet](https://www.amazon.de/-/en/dp/B09C3WL92Z?ref=ppx_yo2ov_dt_b_fed_asin_title) for the outer cover  
- Self-tapping screws for the USB-C port
- Counterweight (optional, for added stability)  

---

### Design Overview  
The case was designed in NX12 to be compact and easy to 3D print, with minimal contact on the print bed. It includes:  
1. **Matrix Holder**: Positioned to support the LED matrix during soldering and assembly. Pre-aligned holes ensure proper orientation of the matrix wires.  
2. **Main Body**: Contains slots for the ESPduino mount, USB-C port, and toggle switch.  
3. **Plexiglas Cover**: Attaches securely to the base with M3 screws.  
4. **Counterweight Mount**: Located at the bottom of the case to prevent tipping.  

---

### Step-by-Step Assembly Guide  

#### 1. Preparing the Case  
- Print the case components using PLA or a similar material. Ensure all dimensions are accurate for proper alignment.  
- Insert brass M3-threaded inserts into the designated holes using a soldering iron.  
  - **12 inserts** are used for securing internal components (e.g., ESPduino mount, Plexiglas cover).  
  - **4 additional inserts** at the bottom allow for attaching a counterweight.  

#### 2. Attaching the Matrix  
- Secure the LED matrix to its holder using M3 screws. Ensure the wires are aligned through the designated holes in the holder for clean routing.  

#### 3. Mounting the ESPduino  
- Attach the ESPduino to its 3D-printed mount and fasten it inside the case.  
- Align the ESPduino’s USB and GPIO ports with the case openings for easy access.  

#### 4. Installing the USB-C Port  
- Mount the USB-C port into its designated slot using self-tapping screws.  
- Place heat-resistant washers on the screws to prevent damage to the case.  

#### 5. Adding the Toggle Switch  
- Secure the toggle switch in its allocated opening.  
- Connect the switch to the power lines using terminal connectors or soldering.
![8](https://github.com/user-attachments/assets/315eff36-b63f-430c-bb36-aa144edf822b)

#### 6. Making the Plexiglas cover
- Adjust the values on the box making side [MakerCase](https://de.makercase.com/#/basicbox). You can see the values in the picture. Modify the thickness for the kind of plexiglas you are using. Or use the manufacturing files we provided for 4mm thick plexiglas.
- Use some clamps and the holder to secure the cover while gluing.    
![7](https://github.com/user-attachments/assets/f704365a-c5ae-46d5-9724-27db9ee50874)

#### 7. Finalizing the Case  
- Attach the Plexiglas cover to the main body using M3 screws.  
- Optionally, screw a counterweight into the bottom mounts to enhance stability.  

---

### Assembly Order Notes  
1. Insert brass inserts before assembling any components.  
2. Mount the matrix first, followed by the ESPduino.  
3. Install the USB-C port and toggle switch after mounting the main components.  
4. Ensure all wires are routed neatly to avoid interference with the case or other parts.  

---

### Additional Tips  
- Use thread-locking adhesive on screws to prevent loosening during operation.  
- Test the electrical connections before sealing the case with the Plexiglas cover.  
- For improved aesthetics, sand and paint the 3D-printed parts before assembly.  
