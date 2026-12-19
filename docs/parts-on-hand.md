# V1-PROOF parts and reuse inventory

**2026-12-19 parts update:** the user reports that all the BOM parts are on hand. A Pololu order of December 8, delivered by UPS on December 12, supplied these parts for $118.48:

| Item | Quantity | Unit price |
| --- | ---: | ---: |
| [Pololu 4752 gearmotor](https://www.pololu.com/product/4752), 30:1, 12 V, encoder | 1 | $60.95 |
| [Pololu 1435 wheel](https://www.pololu.com/product/1435), 90 × 10 mm, black, pair | 1 pair | $9.49 |
| [Pololu 1083 universal hub](https://www.pololu.com/product/1083), 6 mm shaft, 2-pack | 1 pack | $12.95 |
| [Pololu 2595 level shifter](https://www.pololu.com/product/2595), 4 channels, bidirectional | 2 | $3.49 |
| [Pololu 2604 stranded wire](https://www.pololu.com/product/2604), 30 AWG, yellow, 100 ft | 1 | $9.95 |

Two Pololu 4752 gearmotors are now received. The labels, the condition and the tests are not recorded.

The wheels are not the planned Pololu 3278 wheels of 100 × 24 mm. The 1435 wheel is 90 mm in diameter and 10 mm wide. It attaches to the 1083 hub with screws. The model, the simulation, the sizing screen and the R05 CAD still use a wheel of 100 × 25 mm. Measure the wheel, the hub and the mounted offset, then update the geometry or return to the planned wheel. The wheel still hangs on the gearbox shaft.

The order has no DRV8874 driver. The user reports two DRV8874 drivers on hand. No receipt for the second driver, a battery, the kill-chain parts or the JST XH kit is recorded. Record each item, with its source, when the user identifies it. Recorded spend is now **$314.42**, with **$585.58** remaining in the $900 plan.

**2026-10-15 servo arrival:** the user reports that **two ST3215 servos are received**. The labels, the 12 V variant check, the condition and the bus IDs are not recorded. The half-duplex TTL interface is not selected. Start the servo stages of the [single-leg bench plan](one-leg-bench.md) after the [electronics bench](electronics-bench-guide.md) stages. Recorded spend stays $173.70.

**2026-10-16 parts to order:** the user still needs to order the second drive channel, the wheels and possibly a battery. V1-PROOF has no powered hips, so the servo bus interface and the hip drive parts are not necessary for V1-PROOF. Pololu prices checked on 2026-10-16, goods only:

| Item | Quantity | Unit price |
| --- | ---: | ---: |
| [Pololu 4752 gearmotor](https://www.pololu.com/product/4752), 30:1, 12 V, encoder | 1 | $60.95 |
| [Pololu 4035 DRV8874 driver](https://www.pololu.com/product/4035) | 1 | $11.94 |
| [Pololu 3278 scooter wheel](https://www.pololu.com/product/3278), 100 × 24 mm | 2 | $8.86 |
| [Pololu 2674 wheel adapter](https://www.pololu.com/product/2674), 6 mm shaft | 2 | $7.75 |
| 3S LiPo pack, approximately 2.2 Ah, maximum 106 × 35 × 25 mm | 1 | Not checked |

The Pololu items total $106.11 before shipping and tax. Buy the battery only if no compatible 3S pack and charger are on hand. The R05 tray holds a pack of 106 × 35 × 25 mm or less. No order is placed or recorded.

**2026-10-16 R05 printed parts:** plates 1–3 of the [R05 two-leg body](../cad/prints/two-leg-body-r05/README.md) are printed in Bambu PLA Basic. The user reports that the frame is assembled with the two walls, the three decks and the battery tray. Plate 4 is in print, and plate 5 is next. The user reports that the hip-hole measurements agree with the guide. The [print record](../cad/prints/two-leg-body-r05/bambu/README.md) lists each plate.

The R05 hardware is in the [assembly guide](r05-assembly.md#hardware). Confirm the stock of M4 and M3 bolts, nuts and washers before step 5. The R01, R03 and R04 printed parts are superseded. Keep them for spares and comparison only.

**2026-10-13 body fit problem:** the user reports that the walls and horizontal layers do not fit together. The [dated evaluation](checklists/2026-10-13-r04-fit-review.md) records the report and CAD findings. R04 corrected the fit, and R05 replaced R04.

**2026-10-07 R03 prints complete:** the user confirms that all [R03 body kit](../cad/prints/one-leg-body-r03/README.md) parts are printed. The October 6 setup uses default PLA. Start the [fit and assembly checklist](checklists/2026-10-07-r03-assembly.md). Actual dimensions, fits, mass and assembly results remain unrecorded. Recorded spend stays $173.70.

**2026-10-06 leg motion and bench supply:** the user reports satisfactory leg travel and sufficient adjustable bench-supply voltage and current capacity. The [dated observation](checklists/2026-10-06-leg-motion.md) preserves that report. The [R03 body kit](../cad/prints/one-leg-body-r03/README.md) uses this supply for the next supported body stage. The supply model, final setpoints and return-energy behavior remain unrecorded. No purchase or powered-test result changes.

**2026-10-03 controller/IMU arrival:** the user reports that one **Pico 2 with yellow pre-soldered headers and one LSM6DSO IMU are received**. The inspection, USB and sensor tests are not yet done. The October 2 Amazon order of the user has a **$30.58 combined total**. This brings the recorded project spend to **$173.70** and leaves **$726.30** under the $900 plan. This report supersedes the screenshot arrival estimate.

The item prices, the shipping/tax breakdown and the payment date remain unshown. The LSM6DSO IMU replaces the earlier Adafruit LSM6DSOX selection, subject to sensor qualification. Start the [Pico/IMU bring-up](checklists/2026-10-03-pico-bringup.md). [Remaining shopping list](bom.md#remaining-shopping-list).

**2026-10-02 arrival and 3D-print update:** the user reports that the **30:1 metal gearmotor and the DRV8874 DC motor drivers are received**. The user also reports that the **parts are 3D printed** and ready for the start of the mechanical tests. This changes the Pololu 4752 / 4035 bench baseline to received, untested. The receipt documents one motor and one driver. The total received driver count remains to confirm. The printed revision, material, quantities, dimensions and condition are unrecorded.

The ST3215 servo arrival is not reported. Start the [first mechanical fit session](checklists/2026-10-02-mechanical-fit.md). No fit, load or powered test is recorded yet. The recorded paid spend remains **$143.12**. We infer no more cost and no reuse credit.

**2026-10-01 motor inventory:** the user reports **one servo and two steppers**. The photos identify the servo as **Panasonic MSMD042G1A**. One photographed stepper has the label Astrosyn 610-024. The second label is unverified. These are untested bench/future reuse candidates, with no V1-PROOF substitution or reuse credit. [Photo evidence, specifications and fit assessment](#motor-stock-recorded-2026-10-01).

**2026-09-29 receipt reconciliation:** **one Pololu 4752 gearmotor and one DRV8874 driver are shipped**. **Two ST3215 servos are paid, and the latest vendor record says that they wait for shipment.** The recorded V1-PROOF spend is **$143.12**. This total includes shipping/tax.

The user confirmed the servo 12 V variant. Examine the labels on arrival. A bench supply is available, with ratings unconfirmed. [Paid orders and delivery evidence](purchases.md) · [Single-leg bench preparation](one-leg-bench.md).

**RobStride belongs to the future full-size Hux**, not to the current V1-PROOF build. The clarification of the user resolves the earlier ambiguity from the vendor-CAD notes. It does not confirm a RobStride order. The receipt establishes one purchased DRV8874 driver. The planned two-wheel robot still needs a second Pololu 4752 gearmotor. Confirm the received driver count and any more purchases before you decide if another driver is necessary.

Purchased parts count as new cash spend. We infer no reuse credit.

| Part / candidate reuse | Availability / condition | V1-PROOF use | Reuse credit currently counted |
| --- | --- | --- | ---: |
| F765-Wing, F722 boards, Mamba board | Historical mentions; verify exact board | MCU + built-in IMU if pins/timing work | $0 |
| ESP32 | Historical mention; revision/IMU unknown | Alternative controller or manual-link bridge | $0 |
| TBS Nano RX and compatible transmitter | Receiver mentioned historically; full link unconfirmed | Manual input | $0 |
| Pi 5 / existing laptop | Historical Pi mention; availability unconfirmed | Off-robot logging; no onboard Pi required | $0 |
| Pico 2 with yellow pre-soldered headers | 1 received per user and screenshot 2026-10-03; untested; individual price unshown within $30.58 controller/IMU order | USB/LED bring-up, then C/C++ controller qualification | $0 |
| SparkFun LSM6DSO Qwiic IMU | 1 received per user 2026-10-03; untested; individual price unshown within the $30.58 controller/IMU order | Main SPI and data-ready sensing; replaces the earlier LSM6DSOX choice after qualification | $0 |
| Pololu 4752 encoder gearmotors | 2 received, untested. The first by 2026-10-02, part of the $88.34 Pololu order. The second delivered 2026-12-12, part of the $118.48 Pololu order. $60.95 goods each | Dry-fit the received motor, then qualify one restrained wheel channel | $0 |
| ST3215 12 V servos | 2 received per user 2026-10-15; untested; labels unchecked; $42.38 goods + $12.40 shipping = $54.78; 12 V variant confirmed by user at order | Next version: powered hips. V1-PROOF does not use them (2026-10-16) | $0 |
| Pololu 4035 DRV8874 drivers | 2 on hand per user 2026-12-19, untested. The receipt covers 1 at $11.94 goods. The source of the second is not recorded | H-bridge and current limiting for each wheel motor | $0 |
| 3D-printed mechanical parts | R05 plates 1–3 printed, frame assembled per user 2026-10-16, hip holes agree per user; plate 4 in print, plate 5 next. R01, R03 and R04 parts superseded | R05 body with legs locked at 30° | $0 |
| Servo interface / adapter | Waveshare servo board, $13.77 per user 2026-10-16; delivery unconfirmed | Next version only. Half-duplex TTL commands and feedback | $0 |
| DC step-down converters | 5-pack, $8.47 per user 2026-10-16; model, rating and delivery unconfirmed | 5 V logic rail candidate after a rating and load check | $0 |
| Bench supply | Available; sufficient adjustable voltage/current capacity per user 2026-10-06; model, final settings and reverse-energy behavior unrecorded | Supported body and single-actuator tests with the existing power/interface checks | $0 |
| Panasonic MSMD042G1A industrial servo | 1 on hand per the user 2026-10-01; two photo views; untested, drive/harness/supply unknown | Bench/future mechanism candidate; 200 V-class drive and mass conflict with current proof | $0 |
| Stepper motors; one labeled Astrosyn 610-024 | 2 on hand per the user 2026-10-01; only one label verified; ratings and condition unknown | Positioning/fixture candidates after identification; no current axis assigned | $0 |
| Battery and balance charger | Cell count, condition and models unknown | Compatible 3S-class system or deliberate requalification | $0 |
| Wheels, hubs and fasteners | 1 pair of Pololu 1435 wheels, 90 × 10 mm, and 1 pack of 2 Pololu 1083 hubs for the 6 mm shaft, delivered 2026-12-12. Fasteners not inventoried | Wheels on the gearmotor shafts. The geometry still uses 100 × 25 mm wheels | $0 |
| Aluminum, plywood, tube, wire, connectors | Shop stock not inventoried | Frame, fixture and harness | $0 |

For each confirmed item, record the date, exact variant, quantity, condition, electrical limits and measured mass/envelope. Also record if the item is available for Hux. A vendor CAD file is not owned hardware. The presence of a board does not establish spare pins or compatible logic levels. A receiver needs a usable transmitter/link.

The [budget](bom.md) separates the **$314.42 recorded spend** from the **$900 planning ceiling**. Refer to the [order ledger](purchases.md) for the three itemized paid orders and the three orders with an unshown charge breakdown. New ordered components count one time as project spend. They are not zero-cost reuse. The remaining $585.58 includes unpurchased parts and reserves. The unknown breakdowns prevent exact remaining allocations for parts and for freight/tax.

Give credit for equipment on hand only when it displaces a purchase. Do not count the same item two times, and do not spend the savings on new features. Keep the reserve. [Shop capabilities](capabilities.md) describes tools, not component stock.

The control baseline is [Pico 2 + SPI SparkFun LSM6DSO, Pololu 4035 wheel drivers and a compatible ST3215 interface](v1-proof-hardware.md). The Pico 2 and IMU receipt are confirmed. The servo interface and all electrical qualification remain open. The historical reuse candidates above get credit only after qualification.

## Motor stock recorded 2026-10-01

**Availability:** the user reports **one specialty servo and two stepper motors** on hand as reuse candidates. These are three physical motors, not three models. The two Panasonic photographs show opposite sides of the same servo. One stepper label is photographed. The identity of the second stepper is unverified.

No functional test results are recorded for Hux. The purchase prices, service history and storage location are unknown. **The V1-PROOF reuse credit remains $0.**

### Photo evidence

We retrieved the original JPEG bytes from Library and visually inspected them on 2026-10-01. The copies below keep their original filenames. We record the Library identity explicitly, so that you can trace a photo outside Library.

| Original photo | Library ID | What the pixels establish |
| --- | --- | --- |
| [IMG_9982.jpeg](assets/motor-inventory/2026-10-01/IMG_9982.jpeg) | `libfile_1ce799a09ee881918d8e30e7bddfccfa` | Panasonic model and main electrical/speed nameplate |
| [IMG_9981.jpeg](assets/motor-inventory/2026-10-01/IMG_9981.jpeg) | `libfile_c8ba5fc86b088191903ae1f0f1a11db9` | Opposite side of the servo; continuous torque, duty and enclosure label |
| [IMG_9983.jpeg](assets/motor-inventory/2026-10-01/IMG_9983.jpeg) | `libfile_c11fb44b4dbc8191b21fdada1d236742` | One Astrosyn motor marked 610-024, with wire leads |

### Panasonic MSMD042G1A — quantity 1

**Directly legible on the photos:** Panasonic AC servo motor, model **MSMD042G1A**. The input is **3-phase AC 106 V, 2.6 A**. The rated output is **0.4 kW**, the rated frequency is **200 Hz** and the rated speed is **3000 r/min**. The continuous torque is **1.3 N·m**, the duty is **S1** and the enclosure is **IP65**.

Cable sections are visible, but their ends, completeness, pinout and condition are not established. Exterior marks and shaft residue are visible. These do not establish the mechanical or electrical health. The availability of a drive for this motor, a complete power/encoder harness, a supply and a gearbox is unknown.

**Manufacturer specifications, checked for this exact suffix on 2026-10-01:** Panasonic identifies this motor as a discontinued MINAS A5, low-inertia motor. It has a nominal mass of **1.2 kg**, a **60 mm square flange**, a round shaft, no oil seal and **no holding brake**. The encoder is **20-bit incremental** (1,048,576 positions/revolution). The rated torque/speed are 1.3 N·m / 3000 rpm. The momentary peak torque is **3.8 N·m**, and the maximum speed is **5000 rpm**.

These maxima are separate limits, not a continuous operation point. The IP65 rating does not include the shaft portion that turns and the lead-wire ends. The actual mass, shaft dimensions, mount fit and condition remain unmeasured. [Panasonic MSMD042G1A specification and applicable-drive table](https://industry.panasonic.com/global/en/products/motor/fa-motor/ac-servo/number/msmd042g1a).

**Drive and voltage constraint:** the 106 V motor rating on the nameplate is not a supply-selection instruction. Panasonic lists 200 V-class compatible drives. One listed example, **MBDHT2510**, takes **200–240 VAC** main/control input and uses analog/pulse commands. It supports the 20-bit **5-wire serial** feedback of the motor. That drive is nominally **1.0 kg** and has no built-in regenerative resistor.

It is an example to identify equipment on hand, not a purchase recommendation. Other listed drive variants have different command interfaces, and RTEX is one of them. The motor model alone does not establish the installed control protocol. The USB on this example drive is for parameter settings and status readout. [Panasonic MBDHT2510 specifications](https://industry.panasonic.com/global/en/products/motor/fa-motor/ac-servo_driver/number/mbdht2510).

**Hux assessment — engineering inference:** keep this motor as bench/future-project stock. A geared position axis, a transmission experiment or a restrained actuator test fixture is possible after drive qualification. It is a poor fit for the active V1-PROOF. The bare motor is 40% of the 3.0 kg maximum of the robot, before the drive, supply and transmission. Its drive requirements do not match the 3S / 9 V architecture or the ST3215 TTL interface. One motor cannot supply a matched two-wheel pair.

Continuous 1.3 N·m is useful, but a 3000 rpm motor needs an application-specific reduction for slow joints/wheels. Examine the torque against speed, duty, transmission efficiency/backlash, reflected inertia, shaft loads and total mass. Peak torque is not sustained joint torque. The motor has no holding brake. Thus a gravity-loaded mechanism needs a qualified restraint or hold device when the power is removed. This motor does not establish a full-size Hux actuator choice, and it does not displace the future RobStride work.

### Stepper stock — quantity 2 total

**Direct photo evidence:** one motor has the marks **ASTROSYN**, **610-024** and `www.astrosyn.com`. Wire leads and surface wear are visible. No current, voltage, step angle or torque rating is legible. This view does not establish the complete lead count, the winding connections or the lead condition. The statement of the user establishes two steppers on hand. **Do not give both the label 610-024 until you examine the other unit.**

**Manufacturer verification:** we found no exact 610-024 datasheet in the [Astrosyn technical-data index](https://www.astrosyn.com/technical-data-sheets) or in exact-model searches on 2026-10-01. Thus the model-specific phase current, voltage, resistance/inductance, winding scheme, step angle, torque-speed curve, frame size, mass and shaft dimensions remain **unknown**. “024” is not evidence of a 24 V rating. A custom/OEM status is possible but unconfirmed. We do not substitute the specifications of a similar model.

**Hux assessment — engineering inference:** the steppers can be useful for a slow position fixture, a small linear stage or a mechanism prototype. First we must identify and measure them. No axis is assigned. Neither stepper is qualified to replace the encoder wheel motors or the feedback leg servos of V1-PROOF. The usable torque in motion, thermal duty, position feedback and response to lost steps are not established.

Make sure of the complete winding arrangement and the rated phase current before you select a compatible current-regulated stepper driver. Its supply voltage and current value must agree with the documented motor/driver configuration.

Winding voltage and driver bus voltage are different constraints. The driver, cables/connectors, power supply, encoder, gearbox and tested condition are all unknown. Measure the mass and the mount/shaft geometry. Compare the torque in motion at the necessary speed and reduction, not only the holding torque. The Astrosyn [drive-selection guide](https://www.astrosyn.com/wp-content/uploads/2015/10/Guide-to-Stepper-Motor-Drive-Selection.pdf) and [motor-selection guide](https://www.astrosyn.com/wp-content/uploads/2015/10/Guide-to-Stepper-Motor-Selection.pdf) give general selection principles, not ratings for 610-024.

### Evidence needed before reuse

1. Record the label of the second stepper and all other rating/wire labels on both steppers, or their original machine documentation. If no other label exists, get the exact-model winding/current specifications from Astrosyn.
2. Make an inventory of each Panasonic drive by its full model label, plus both cable ends/connectors and each external brake/gearbox. Make sure of the exact motor/encoder/drive combination and the command interface in its manual.
3. Record the measured mass, envelope, shaft/mount dimensions and unpowered condition for each unit. Before you plan a restrained powered test, resolve the intended load, reduction, supply, current/thermal limits, fault response and return-energy behavior.

**Disposition:** inventory only. Do not energize unknown wires, and do not buy a driver or a supply until those details are verified. The [locked V1-PROOF hardware](v1-proof-hardware.md), the [mass/power scope](v1-proof.md) and the current purchase totals remain the basis for the current robot.
