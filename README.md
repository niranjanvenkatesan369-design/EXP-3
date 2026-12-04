## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | NIRANJAN V| **Reg. No.:** |26018155 |
|---|---|---|---|
| **Date:** |12/10/2026 | **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram


<img width="781" height="1280" alt="WhatsApp Image 2026-12-02 at 9 49 15 PM" src="https://github.com/user-attachments/assets/6faf429a-28d9-47c1-b494-45215e590a23" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="741" height="1280" alt="WhatsApp Image 2026-12-02 at 9 49 38 PM" src="https://github.com/user-attachments/assets/2272e0f3-d7cf-463c-87dd-0eeb7b0e1a15" />


## B. CROSS CONNECTION

### Circuit diagram

<img width="520" height="1280" alt="WhatsApp Image 2026-12-02 at 9 50 26 PM" src="https://github.com/user-attachments/assets/54852443-28c5-4405-8a6f-778eeb92fd8b" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1074" height="1280" alt="WhatsApp Image 2026-12-02 at 9 50 56 PM" src="https://github.com/user-attachments/assets/c4ede5b5-1242-4bbb-a69b-5a050a011dbf" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="941" height="641" alt="703707118-ddc68f96-f619-4361-ba3f-c4014e6a7b1a" src="https://github.com/user-attachments/assets/274a885b-2308-4601-a3bf-02594ccb3cf0" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation
<img width="951" height="697" alt="703708800-548cd040-2956-48cc-8f64-40f3b3667737" src="https://github.com/user-attachments/assets/e26c4393-7de7-48bc-b996-f9b10a8e305d" />

**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
