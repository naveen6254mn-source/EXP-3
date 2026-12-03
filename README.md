## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:NAVEEN M** | | **Reg. No.:212225230197** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/ddeffe13-7699-463b-8419-48325d0ca562" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection


<img width="1600" height="740" alt="image" src="https://github.com/user-attachments/assets/4e0ab048-b527-4f87-8a6e-f88c31d3e8c9" />


## B. CROSS CONNECTION

### Circuit diagram

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/7451478c-0d4b-4765-815e-5f32229c3a29" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1557" height="896" alt="image" src="https://github.com/user-attachments/assets/18eab96f-93ab-4330-9a66-aa7965ee28ab" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1195" height="718" alt="Screenshot 2026-12-03 215220" src="https://github.com/user-attachments/assets/9750e6e4-7ef0-460e-ba95-57103e6e3bfa" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1292" height="737" alt="Screenshot 2026-12-03 215419" src="https://github.com/user-attachments/assets/f7e246ab-3a90-42d0-8ab1-cef485e7e05d" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
