## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |  Sweta R | **Reg. No.:** | 26009947 |
|---|---|---|---|
| **Date:** |5.12.2026 | **Batch / Section:** | 26ODJ084|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

*[ <img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 22 12 25" src="https://github.com/user-attachments/assets/193a0586-c44d-406c-90b9-8bf0b3890214" />

 ]*

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

*[ <img width="1075" height="1205" alt="WhatsApp Image 2026-12-05 at 22 13 01" src="https://github.com/user-attachments/assets/12421a17-ae9c-4c49-8909-f4f9b3214aff" />
]*

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

*[<img width="1151" height="702" alt="WhatsApp Image 2026-12-05 at 22 15 39" src="https://github.com/user-attachments/assets/990a4dda-9ed4-4eda-a974-f005821cd107" />
 ]*

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

*[ <img width="1152" height="606" alt="WhatsApp Image 2026-12-05 at 22 15 38" src="https://github.com/user-attachments/assets/f83468d1-f7d9-461d-bfb6-a71b29accb20" />
 ]*

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
<img width="402" height="1280" alt="WhatsApp Image 2026-12-05 at 22 12 43" src="https://github.com/user-attachments/assets/536e69a6-0f61-4159-94ba-df7edd40b32a" />



### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
<img width="403" height="1280" alt="WhatsApp Image 2026-12-05 at 22 13 12" src="https://github.com/user-attachments/assets/d3fdcdd9-3a80-479b-978f-7e16cf4b951e" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 22 14 32" src="https://github.com/user-attachments/assets/be9b861a-5638-4bac-a8d6-94c8013b5f38" />
<img width="404" height="1280" alt="WhatsApp Image 2026-12-05 at 22 14 48" src="https://github.com/user-attachments/assets/53d80fd1-eb97-4e0a-a405-1f625c97f6cd" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="720" height="1280" alt="WhatsApp Image 2026-12-05 at 22 15 03" src="https://github.com/user-attachments/assets/a5097340-af95-4e24-841a-5045d7497ea2" />
<img width="769" height="1280" alt="WhatsApp Image 2026-12-05 at 22 15 20" src="https://github.com/user-attachments/assets/e4179163-daca-47a3-91d8-69c0b47c1936" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
