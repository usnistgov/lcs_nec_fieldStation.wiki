Below is a list of both custom and COTS (commercial off-the-shelf) supplies needed to manufacture and assemble the sensor system. Not all supplies/components are necessary depending on the type of deployment, end use-case, etc.

* NOTE: References are made to certain commercially available products, manufacturers, or vendors in this Wiki to adequately specify the experimental procedures involved. Such identification does not imply the recommendation or endorsement by NIST, nor does it imply that these products, manufactures, or vendors are the best for the purpose identified.

## Master Components List
* Here is where a link to the master excel inventory spreadsheet will be for users to purchase supplies*
The components spreadsheet is broken down based where the component lives in the system, and how it might be used. If building your own system, please consider the use case (i.e. desired accuracy, need for real-time calibrations, etc.) before ordering components.

## Electronics Components
Below are the electronic KiCad files used to manufacture electronics for the boards. These boards contain surface mount electronics and can be manufactured by a board house with pick-and-place capabiltiies (such as FlashPCB.

| Board | BOM | Description |
| ----- | --- | ----------- |
| [RPi Motherboard](https://github.com/user-attachments/files/22280770/4_1_rpi_motherboard.zip) | [RPi Motherboard BOM](https://github.com/user-attachments/files/22280738/rpi_motherboard_bom.xlsx) | Motherboard containing the Raspberry Pi, power regulation, and support systems (fan control, etc.) standardly used with the system. This board is designed to be standard. |
| [Sensing Daugtherboard](https://github.com/user-attachments/files/22280790/4_1_sensing_daughter_board.zip) | [Sensing Daugtherboard BOM](https://github.com/user-attachments/files/22280793/sensing_daugtherboard_bom.xlsx) | Daugtherboard that holds all sensors, calibration support circuitry, etc. This is designed to be replaced as sensors/systems evolve. 





## Manufacturing Jigs

A variety of custom 3D-printed jigs are used to streamline the system manufacturing process. These may be printed on any consumer-grade printer using standard print settings/filaments.

| Component | File | Use Case |
| --------- | ---- | -------- |
| Switcher Valve Template | [switcher_valve_template.zip](https://github.com/user-attachments/files/22257673/switcher_valve_template.zip) | *If not ordering the switcher valve plates*, these can be used to generate the hole patterns for the switcher valve mount |
| Valve Manifold Jig | [valve_manifold_jig.zip](https://github.com/user-attachments/files/22257755/valve_manifold_jig.zip) | *If not ordering valve manifolds*, these can be used to generate hole patterns/lengths for the valve manifold |
| Cal. Box Cutout Jigs | [cal_box_cutOut_jigs.zip](https://github.com/user-attachments/files/22257964/cal_box_cutOut_jigs.zip) | These 2 jigs are used to draw the outline for which to cut for the access pattern, and to make the necessary hole pattern to mount the bottom panel to. |
| Stn. Box Cutout Jigs | [stn_box_cutout_jigs.zip](https://github.com/user-attachments/files/22276574/stn_box_cutout_jigs.zip) | Similar to the cal. box cutouts, these 2 jigs are used to draw the outline for which to cut for the access pattern, and to make the necessary hole pattern to mount the bottom panel to. |
| Needle Valve Stencil | [needle_valve_stencil.zip](https://github.com/user-attachments/files/22258015/needle_valve_stencil.zip) | This can be used to generate the hole pattern/shape for the needle valve.**NOTE THAT THE SIZES FOR DRILL BITS RECOMMENDED |


## Custom Components

Given the unique needs of these stations, a variety of custom components are used through the manufacturing process. Appropriate files are included, with manufacturing notes, so that these systems can be recreated.<br><br>

### Station Box Components

| Component | Quantity | File | Manufacturing Note |
| --------- | -------- | ---- | ------------------ |
| Valve Manifold | 2 | [valve_manifold.zip](https://github.com/user-attachments/files/22257398/valve_manifold.zip) | We machined these custom from 6061 aluminum stock. These may also be manufactured by a service bureau. |
| Annondized Aluminum Stn. Box Bottom Panel | 1 | [station_bottom_panel.zip](https://github.com/user-attachments/files/22257491/station_bottom_panel.zip) | These were ordered from FrontPanelExpress, 2mm thickness |
| Elastomer Stn. Box Bottom Panel Gasket | 1 | [station_panel_gasket.zip](https://github.com/user-attachments/files/22257544/station_panel_gasket.zip) | These were ordered from Xometry.com, manufactured using 0.0625in Neoprene Smooth Black, Hardness: 30A | 
| Switcher Valve Mount | 1 | [switcher_valve_mount.zip](https://github.com/user-attachments/files/22257589/switcher_valve_mount.zip) | These were ordered from Xometry, using .063" 6061 aluminum | 
| 3D Printed Calibration Cap |
| Cord Grip Covers | TBD | [cord_grip_covers.zip](https://github.com/user-attachments/files/22276630/cord_grip_covers.zip) | These can be used to plug up unused cord grip covers. I recommend printing them with PETG, ABS, or ASA as they handle the elements better than PETG. |
| Stn. Box Mounting Plate | 2 | [stn_box_mounting_plate.zip](https://github.com/user-attachments/files/22276733/stn_box_mounting_plate.zip) | These were ordered from Xometry.com, manufactured using 1/8" 304 stainless steel |

### Calibration Box Components

| Component | Quantity | File | Manufacturing Note |
| --------- | -------- | ---- | ------------------ |
| Annondized Aluminum Cal. Box Panel | 1 | [cal_box_panel.fpd.zip](https://github.com/user-attachments/files/22276893/cal_box_panel.fpd.zip) | These were ordered from FrontPanelExpress, 2mm thickness 
| Elastomer Cal. Box Bottom Panel Gasket | 1 | [cal_box_elastomer_gasket.zip](https://github.com/user-attachments/files/22276839/cal_box_elastomer_gasket.zip) | These were ordered from Xometry.com, manufactured using 0.0625in Neoprene Smooth Black, Hardness: 30A |
| Cal. Box Panel Shroud | 1 |
| Cord Grip Covers | TBD | [cord_grip_covers.zip](https://github.com/user-attachments/files/22276630/cord_grip_covers.zip) | These can be used to plug up unused cord grip covers. I recommend printing them with PETG, ABS, or ASA as they handle the elements better than PETG. |


