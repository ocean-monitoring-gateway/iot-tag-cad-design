# Assembly Instructions - IOT Tag v1.0.0

**Content**
- [Assembly principle](#assembly-principle)
- [Required materials and tools](#required-materials-and-tools)
- [PCB pre-assembly](#pcb-pre-assembly)
  - [Soldering the USB adapter](#soldering-the-usb-adapter)
  - [Installing the BOOT reed switch](#installing-the-boot-reed-switch)
  - [Installing the battery cut-off reed switch](#installing-the-battery-cut-off-reed-switch)
  - [Connecting pins D8 and A3 (patch)](#connecting-pins-d8-and-a3-patch)
- [LoRa antenna](#lora-antenna)
- [Surfacing-detection electrodes](#surfacing-detection-electrodes)
- [External connector](#external-connector)
- [Silicone membrane moulding](#silicone-membrane-moulding)
- [Final mounting and oil filling](#final-mounting-and-oil-filling)
  - [Final assembly](#final-assembly)
  - [Oil filling and degassing](#oil-filling-and-degassing)
  - [Fitting the membrane and closing the tag](#fitting-the-membrane-and-closing-the-tag)
- [Functional checks](#functional-checks)
  - [Check 01 -- Membrane integrity](#check-01----membrane-integrity)
  - [Check 01.1 -- Membrane seal](#check-011----membrane-seal)
  - [Check 01.2 -- Trapped air beneath the membrane](#check-012----trapped-air-beneath-the-membrane)
  - [Check 02 -- Oil filling and degassing](#check-02----oil-filling-and-degassing)
  - [Check 03 -- GPS antenna (legacy hardware)](#check-03----gps-antenna-legacy-hardware)
  - [Check 03.1 -- GPS ground-plane continuity (legacy hardware)](#check-031----gps-ground-plane-continuity-legacy-hardware)
  - [Check 03.2 -- LoRa communication](#check-032----lora-communication)
  - [Check 06.1 -- Electrode continuity](#check-061----electrode-continuity)
- [Storage](#storage)

---

## Assembly principle

Three main modules are prepared independently:

1. **Electronic assembly:** PCB, electrical connections and battery.
2. **Housing, antenna and sensors:** LoRa antenna, GPS antenna and ground plane (legacy), surfacing-detection electrodes and external connector.
3. **Pressure-compensation membrane.**

![fig01_tag_cross_section](figures/fig01_tag_cross_section.png)
***Figure 1a.** Cross-sectional view of the IOT tag.*

![fig01_iot_board](figures/iot_board.png)
***Figure 1b.** The IOT tag electronic board. Dimension: 20.7 x 37.5 mm. Components: (1) On-board ceramic LoRa antenna (2) External LoRa antenna uFl connector (3) MCU (4) 30 bar pressure sensor (5) 1 bar pressure sensor (6) E-compass (7) Ligth sensor (8) 8 MB flash memory (9) GNSS module (10) Battery charger.*

![fig13_assembly_overview](figures/fig13_assembly_overview.png)
***Figure 2.** Assembly of the IOT tag. (a) Exploded view: 1, housing; 2, electronic board; 3, battery; 4, bottom plate; 5, external LoRa antenna (shortened) with its protective spring; 6, M4 nut; 7, surfacing-detection electrodes; 8, four-pin header carrying the USB lines; 9, silicone plug; 10, silicone membrane; 11, screw cap; 12, magnet position for switching the tag on and off; 13, foam block. (b–e) Main assembly steps, shown as simplified sections drawn from the CAD files. Epoxy is shown in orange and oil in pale yellow. Wires, antenna diameters and the vacuum set-up are schematic.*


## Required materials and tools

Materials and tools for one tag. Numbers in brackets refer to Figure 2.

Item | Description | Quantity | Reference
--- | --- | --- | ---
**Mechanical components and consumables** | | | 
RTV silicone | Two-component, addition-cure RTV silicone elastomer | 1 × 2 | [Silicone](https://espritcomposite.com/img/cms/pdf/rtv_ec42_ft.pdf)
Fast-curing epoxy | Transparent, two-component epoxy resin | 1 × 2 | [Epoxy](https://fr.farnell.com/deluxe/ad65/epoxy-glue-speed-epoxy-ii-4min/dp/3377547)
M4 hex nut | Stainless steel A4 / AISI 316 | 1 | [M4 nut](https://docs.rs-online.com/970b/0900766b81369583.pdf)
Countersunk screw | M4 × 10 mm, hex-socket, stainless steel A4 / AISI 316 | 1 | [M4 screw](https://fr.rs-online.com/web/p/vis-a-six-pans/2328388)
Dome-head screw | M4 × 8 mm, hex-socket, stainless steel A4 / AISI 316 | 1 | [M4 screw](https://fr.rs-online.com/web/p/vis-a-six-pans/2328170)
Heat-shrink tubing | Qualtek kit Q2-Z-QK1-01-6IN-180 | 1 | [Tubing kit](https://www.digikey.fr/product-detail/en/qualtek/Q2-Z-QK1-01-6IN-180/Q2Z1-KIT-ND/754916)
Aluminium sheet | Sheet used as the GPS ground plane (legacy configuration) | 1 | [Aluminium](https://fr.rs-online.com/web/p/feuilles-metalliques/0434043/)
Extension spring | Stainless steel 302 AMS, 75 mm length | 75 mm | [Spring](https://shop.hpceurope.com/pdf/frPDFauto/T39%5FT49%2Epdf)
Housing (1) | Tough 1500 resin, `0006.SLDPRT` | 1 | ---
Bottom plate (4) | Tough 1500 resin, `plaque_dessous.SLDPRT` | 1 | ---
Screw cap (11) | Tough 1500 resin, `bouchon.SLDPRT` | 1 | ---
Silicone plug (9) | `bouchon_silicone.SLDPRT` | 1 | ---
Dielectric oil | About 40 mL; reference to be added | --- | ---
Syntactic foam (13) | Small block, about 5 mm thick | 1 | ---
**Electrical components** | | | 
Female connector | Straight, single-row PCB female connector | 1 | [Connector](https://fr.rs-online.com/web/p/connecteurs-femelles-pour-ci/5490026/)
Reed switch (battery) | 1 RT-NO, 400 mA | 1 | [Reed switch](https://fr.rs-online.com/web/p/interrupteurs-reed/9092689)
Reed switch (BOOT) | RI-70GP1015 | 1 | [Reed switch](https://www.digikey.fr/products/fr?keywords=1835-1026-ND)
Micro-USB plug | Male micro-USB Type B, USB 2.0 | 1 | [Micro-USB](https://fr.farnell.com/gct-global-connector-technology/usb3150-30-075-a/micro-usb-2-0-type-b-fiche-th/dp/2537023)
Battery | 3.7 V, 1.8 Ah battery | 1 | [Battery](https://fr.rs-online.com/web/p/batteries-taille-speciale/1449405)
LoRa antenna (5) | 85 mm whip, 25 mm coaxial lead and u.FL plug; reference to be added | 1 | ---
Male header (8) | Four pins, 2.54 mm pitch, single row | 1 | RS 251-8351
**Tools** | | | 
Metal shears | Aviation snips | 1 | [Shears](https://fr.rs-online.com/web/p/cisailles/1829988/)
Soldering iron | --- | 1 | ---
Wire strippers | Suitable for 0.2–0.8 mm solid wire | 1 | [Strippers](https://fr.rs-online.com/web/p/pinces-a-denuder/5401509/)
Rotary tool | Dremel or equivalent hand-held rotary tool | --- | [Rotary tool](https://fr.rs-online.com/web/p/outils-multifonction/6684152/)
Vise | RS PRO drill-press vise | --- | [Vise](https://fr.rs-online.com/web/p/supports-pour-perceuses/1625354)
Multimeter | For the continuity checks | 1 | ---
Heat gun | For the heat-shrink tubing | 1 | ---
Vacuum chamber | With gauge and pump, for degassing | 1 | ---

## PCB pre-assembly

### Soldering the USB adapter

The PCB has a female micro-USB Type-B port. To bring this port to the external connector, prepare a cable between a compact male micro-USB plug and a four-position female header. The female header will later mate with the male header passing through the housing. Choose a low-profile micro-USB plug so that it does not protrude excessively from the PCB.

![fig02_usb_connector_photo](figures/fig02_usb_connector_photo.png) ![fig02_micro_usb_pinout](figures/fig02_micro_usb_pinout.png)
***Figure 3.** Low-profile micro-USB plug inserted into the PCB (left) and micro-USB Type-B pinout (right).*

1. Solder four thin wires to the contacts at the base of the micro-USB plug. Encapsulate the solder joints in a small drop of epoxy resin.
2. For easier soldering, tin the wires and connector contacts before joining them.

![fig03_usb_solder_connections](figures/fig03_usb_solder_connections.png)
***Figure 4.** Thin wires soldered to the micro-USB connector.*

3. After all four wires have been soldered and encapsulated in epoxy, slide approximately 3 cm of heat-shrink tubing over the wires.
4. Solder the four wires to the four-position female header, in the order D+, 5 V, D−, GND, with GND on the side marked GND on the housing. The completed adapter should resemble Figure 5.
5. Glue the female header to the end of the PCB with epoxy, as in Figure 7.

![fig04_usb_adapter_assembly](figures/fig04_usb_adapter_assembly.png)
***Figure 5.** Completed micro-USB-to-female-header adapter.*

### Installing the BOOT reed switch

Two magnetic reed switches are installed on the PCB to provide battery switching and/or reboot functions.

The first reed switch is soldered between the `GND` and `BT` pads of the PCB.

1. Orient the reed switch so that its internal contact blades are perpendicular to the plane of the PCB.
2. Bend its leads, position it and solder it as illustrated in Figure 6. With the PCB lying flat and the GPS module facing you at the bottom, position the reed switch as far as practical towards the upper-right corner. In Figure 7, the switch lies along the left edge of the board.

![fig05_boot_reed_switch](figures/fig05_boot_reed_switch.png)
***Figure 6.** BOOT reed switch soldered between the GND and BT connections.*

### Installing the battery cut-off reed switch

The second reed switch is inserted between the PCB's `VBAT+` connection and the battery, acting as a battery cut-off switch. It is positioned next to the USB connector.

1. Remove the unused (shortest) lead of the reed switch. Slide heat-shrink tubing over the remaining leads.
2. Trim and pre-bend the leads to the required length and shape before soldering so that the switch fits correctly on the PCB.
3. Position the switch as shown in Figure 7, to align it with the magnet holder in the tag housing. The reed switch's internal contact blades must be perpendicular to the PCB.

**Electrical caution:** Exposed leads on the cut-off reed switch can short against the PCB or nearby components. Insulate the leads adequately before assembly.

![fig06_assembled_pcb](figures/fig06_assembled_pcb.png)
***Figure 7.** PCB after the described pre-assembly steps.*

### Connecting pins D8 and A3 (patch)

To correct a PCB routing error associated with the surfacing-detection sensor, a thin wire must connect the `A3` and `D8` pins. For easier integration, route this wire on the PCB face carrying the u-blox GPS module. Solder a thin jumper wire between `D8` and `A3`.

## LoRa antenna

Assemble the spring-protected LoRa antenna as follows (Figure 2b):

1. Cut a **75 mm** length of stainless-steel spring. Slightly stretch approximately **5 mm** of the coils at one end.
2. Place the LoRa antenna in the housing.
3. Cut an **80 mm** length of **1.2 mm diameter** heat-shrink tubing and shrink it onto the LoRa antenna.
4. Cut a **75 mm** length of **4 mm diameter** heat-shrink tubing.
5. Slide the LoRa antenna, already covered in heat-shrink tubing, into the spring. Stop approximately **8 mm** before the protective section at the antenna base. The antenna tip should extend approximately **10 mm** beyond the spring.
6. Screw the stretched 5 mm end of the spring into the housing.
7. Fit an A4 stainless-steel M4 nut at the base of the antenna on the housing. Use a small drop of strong adhesive to fix the nut securely.
8. Slide the larger heat-shrink tube over the spring to the nut.
9. Heat the tubing until it has fully shrunk and adhered to the spring.
10. Seal the base of the antenna with epoxy on the outside, over the nut. The epoxy makes the passage watertight and holds the antenna.

**Important:** Leave approximately 10 mm of the antenna extending beyond the spring to reduce interference from the spring.

![fig07_lora_antenna_assembly](figures/fig07_lora_antenna_assembly.png)
***Figure 8.** LoRa antenna installed on the housing before resin sealing.*

## Surfacing-detection electrodes

The surfacing sensor consists of two stainless-steel A4 M4 screw electrodes, 10 mm long. They are screwed into threaded holes in the housing and clamp stranded wires that must be connected to the `A3` and `GND` connections on the PCB, at its rear end.

![fig08_surface_sensor_wiring](figures/fig08_surface_sensor_wiring.png)
***Figure 9.** Example of the PCB wiring associated with the surfacing sensor.*

1. Prepare a length of stranded wire approximately **10 cm** long and strip **5 mm** of insulation from its end for each electrode connection.
2. Wrap the exposed strands around the head of each screw. Screw each electrode into the threaded hole provided in the housing.
3. Ensure that the wire is firmly clamped between the screw and the housing. Tighten until the head reaches its stop, leaving the screw projecting approximately **1–2 mm** outside the housing.
4. Check electrical continuity between each electrode tip and its wire.
5. Once the screws and wires are in place, pour two-component epoxy over the screw heads to encapsulate them and seal the assembly.
6. Repeat the electrical continuity test after the epoxy has been applied.

![fig09_surface_electrode_detail](figures/fig09_surface_electrode_detail.png) ![fig09_surface_electrode_potted](figures/fig09_surface_electrode_potted.png)
***Figure 10.** Surfacing-detection electrode assembly, showing the screw connection and epoxy-sealed installation.*

## External connector

The four pins of the male header (8) bring the USB lines to the front of the housing (Figure 11).

1. From inside the housing, pass the pins of the male header through the inner rib until its plastic body sits in the notch of the rib. The pin tips then reach the front recess.
2. Push the silicone plug (9) into the recess, over the pin tips.
3. Seal the pins with epoxy. Incomplete sealing causes water ingress (fault 05, Section “Functional checks”).

![fig16_connector_cad](figures/fig16_connector_cad.png)
***Figure 11.** External connector (CAD section through a pin). (a) The male header is passed through the inner rib from inside the housing, and the silicone plug is pushed into the front recess. (b) Parts in place, before sealing with epoxy.*

## Silicone membrane moulding

The membrane that separates the dielectric oil from the seawater is a circular silicone membrane retained by compression around its perimeter.

The membranes are produced in a 3D-printed resin mould, using RTV moulding silicone. The mould has two halves. After the silicone is poured into the lower half, the upper half is fitted and the mould is secured with a clamp.

![fig10_membrane_cad](figures/fig10_membrane_cad.png) ![fig10_membrane_photo](figures/fig10_membrane_photo.png)
***Figure 12.** CAD representation of the pressure-compensation membrane (left) and a moulded silicone membrane (right).*

The RTV silicone is prepared by mixing a base and a catalyst. It cures in about **2 hours** at room temperature; heating shortens this time. Refer to the silicone datasheet for the processing and curing conditions.

1. Mix the two components in **equal proportions** until homogeneous, then place the mixing container in a vacuum degassing chamber.
2. Start the vacuum pump and continue degassing until the mixture stops foaming.
3. Once degassed, take particular care not to introduce new air bubbles. Pour the silicone slowly into the lower mould half, filling each cavity as completely as possible.
4. Place the upper mould half on top and press both halves together using a clamp or vise.
5. After curing, gently separate the mould halves with a screwdriver without scratching the functional mould surfaces.
6. Inspect the result: the silicone should have overflowed between adjacent membrane cavities, leaving a thin film connecting the membranes. This film should be easy to cut or tear away.

**Functional check 01:** Inspect the membrane for residual bubbles, including by gently stretching it before installation (see Section “Functional checks”).

![fig11_silicone_mould_halves](figures/fig11_silicone_mould_halves.png)
***Figure 13.** Photograph of the two membrane-mould halves.*

## Final mounting and oil filling

Before closing the tag, carry out checks 03.2 and 06.1 (Section “Functional checks”).

### Final assembly

The sequence is shown in Figures 2c and 14.

1. Place the housing upside down.
2. Connect the antenna lead to the u.FL connector on the MCU side of the board. The connector on the GNSS side is for a GPS antenna.
3. Solder the two electrode wires to pads `A3` and `GND`, at the rear end of the board.
4. Mate the female header of the USB adapter with the male header (8). Glued to the board, the header holds its front end.
5. Lower the board (2) into its cavity, MCU side towards the dome.
6. Cut a small block of syntactic foam (13) to fill the space between the board and the battery (about 5 mm) and lay it on the board.
7. Connect the battery through the cut-off switch and lay the battery (3) flat over the board and the foam.
8. Bond the bottom plate (4) in its recess with epoxy and seal the joint all around the plate.

![fig14_final_assembly_cad](figures/fig14_final_assembly_cad.png)
***Figure 14.** Final assembly, housing upside down (CAD views). (a) Housing fitted with the electrodes, the header and the antenna lead (epoxy over the screw heads not shown). (b) Electronic board and foam block in place. (c) Battery over the board. (d) Bottom plate in its recess, joint sealed with epoxy.*

### Oil filling and degassing

The set-up is shown in Figure 2d.

1. Stand the tag on its front end, rear port upwards, and pour the oil slowly through the rear port.
2. Place the tag in the vacuum chamber and hold it at low pressure for 5–10 min. Vent and top up the oil.
3. Repeat the cycle several times (check 02).
4. Finish with the oil slightly above the membrane seat.

### Fitting the membrane and closing the tag

1. Slide the membrane (10) to its stop through the excess oil, convex side outwards. No air may remain beneath it (check 01.2, Figure 16).
2. Screw the cap (11) onto the seated membrane; its openings let seawater reach the membrane.
3. Tighten the cap so that it compresses the rim of the membrane. Insufficient tightening causes water ingress.
4. Seal the connector, wash the tag with soapy water, dry it and inspect the membrane for leaks (check 01.1).

![fig15_membrane_fitting_cad](figures/fig15_membrane_fitting_cad.png)
***Figure 15.** Membrane fitting (sections from the CAD). (a) Membrane dimensions. (b) Correct fitting. (c) Air trapped beneath the membrane: remove it, top up the oil and refit.*

## Functional checks

At each assembly stage, test the individual modules to detect failures introduced by manufacturing or integration. A fault in any single module can cause the tag as a whole to fail.

Table 2 summarises the main assembly faults and their potential consequences. It is not an exhaustive test plan.

Ref. | Component | Potential fault | Consequence
--- | --- | --- | ---
01 | Membrane | Inadequate degassing | Membrane rupture
01.1 | Membrane | Closure insufficiently tightened | Water ingress
01.2 | Membrane | Air bubble trapped beneath membrane | Membrane rupture
02 | Oil | Incomplete filling; residual air bubbles | Membrane rupture
03 | GPS | Broken antenna or disconnected u.FL connector | GPS communication/reception failure
03.1 | GPS ground plane | Ground plane electrically disconnected (legacy design) | Longer GPS fix time
03.2 | LoRa | Broken antenna or disconnected u.FL connector | No LoRa communication
04 | Battery | Improper battery preparation/conditioning | Inactive PCB
05 | Connectors | Incomplete epoxy sealing of external connector | Water ingress
06 | General wiring | Poor solder joints | PCB, charging or reboot issues
06.1 | Electrode wiring | Wires not securely wrapped/clamped | Faulty surfacing sensor

### Check 01 -- Membrane integrity

Before fitting a membrane, gently stretch it by hand to check that there are no residual air bubbles.

### Check 01.1 -- Membrane seal

After assembly and tightening, seal the connectors, wash the tag with soapy water, dry it and inspect for any possible leakage around the membrane.

### Check 01.2 -- Trapped air beneath the membrane

When fitting the membrane, slightly overfill the housing with oil so that it is completely filled. Install the membrane with its **convex face pointing outwards**. Push the membrane into place until it reaches the stop, carefully ensuring that no air bubble remains trapped beneath it (Figure 16).

![fig12_membrane_trapped_air_diagram](figures/fig12_membrane_trapped_air_diagram.png)
***Figure 16.** Cross-section illustrating an air bubble trapped beneath the membrane.*

### Check 02 -- Oil filling and degassing

During degassing, repeatedly reduce the pressure and hold it at a low level for **5–10 minutes** each time. If the pressure level continues to fluctuate, an air bubble may still be trapped somewhere inside. Shake or empty the tag, then repeat the degassing procedure.

### Check 03 -- GPS antenna (legacy hardware)

After connecting the separate GPS antenna, verify its operation by uploading `GNSS.ino` to the PCB.

### Check 03.1 -- GPS ground-plane continuity (legacy hardware)

After installing the external GPS antenna and its ground plane, use a multimeter to check electrical continuity between the antenna ground and the ground plane. The antenna ground can be contacted at the outer rim of the u.FL connector.

### Check 03.2 -- LoRa communication

To check the LoRa antenna connection, upload the `ifremerSrc.ino` test firmware to the PCB. Record the device's `DevEUI` from the serial (COM-port) output during initialisation, then register the device on Orange Live Objects. Disconnect and reconnect the tag. If the antenna is correctly installed and the network is configured, LoRa frames should be received.

### Check 06.1 -- Electrode continuity

Once the surfacing-sensor screws are installed, verify that each screw tip protruding outside the housing is electrically connected to its associated wire.

## Storage

Because LiPo batteries may become unstable near the end of their service life, it is recommended to store unused batteries and tags in a bag or box designed for LiPo battery storage (e.g. [LiPo battery storage bag](https://www.conrad.fr/p/extron-modellbau-sac-de-protection-pour-accu-lipo-1-set-1930096)).
