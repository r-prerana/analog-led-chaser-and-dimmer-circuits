# Analog Electronics Circuits: LED Chaser & LED Dimmer

Two Analog Electronics course open-ended hardware projects combining simulation, breadboard prototyping, PCB realization, and component-level design calculations.

- **Course:** Analog Electronics Circuits (AEC)
- **Institution:** KLE Technological University, Hubballi
- **Documents:** [LED Chaser Circuit Report](./docs/LED_Chaser_Circuit_Report.pdf) · [LED Dimmer Circuit Report](./docs/LED_Dimmer_Circuit_Report.pdf)

---

## Project 1: LED Chaser Circuit (555 Timer + 74HC164 Shift Register)

### Aim
To design and implement a sequential LED chaser ("raindrop" lighting effect) using a **555 Timer IC** in astable mode, a **74HC164** serial-in parallel-out shift register, and a **BC547** NPN transistor operating as a switch.

### Circuit Components
| S.No | Component | Qty | Specification |
| --- | --- | --- | --- |
| 1 | Timer IC | 1 | NE555 (astable mode) |
| 2 | Shift Register IC | 1 | 74HC164 |
| 3 | Transistor | 1 | BC547 (NPN BJT switch) |
| 4 | Resistors | 8 | 100 Ω (0.25 W, LED current limiting) |
| 5 | Resistors | 3 | 10 kΩ (timing & base biasing) |
| 6 | Capacitor | 1 | 4.7 µF, 50 V electrolytic |
| 7 | LEDs | 8 | 1.8 V, 20 mA |
| 8 | Power Supply | 1 | 5 V regulated DC |

### Key Design Calculations
- **555 Timer Frequency (astable mode):**
  $$f = \frac{1.44}{(R_1 + 2R_2)\,C}$$
  With $R_1 = 10\text{ k}\Omega$, $R_2 = 10\text{ k}\Omega + \text{potentiometer } (0\text{–}10\text{ k}\Omega)$, and $C = 4.7\text{ }\mu\text{F}$, the clock frequency is adjustable between **6.1 Hz and 10.2 Hz**.
- **LED Current-Limiting Resistor:**
  $$R_{\text{LED}} = \frac{V_{CC} - V_{\text{LED}}}{I_{\text{LED}}} = \frac{5 - 2}{20\text{ mA}} = 150\text{ }\Omega \quad (\text{100 }\Omega\text{ used, } P \approx 0.135\text{ W} < 0.25\text{ W})$$
- **BC547 Base Biasing (saturation mode):**
  For $I_C = 8\text{ mA}$ and $\beta \approx 200$, minimum $I_B = 40\text{ }\mu\text{A}$. With an overdrive factor of 10 ($I_B = 400\text{ }\mu\text{A}$):
  $$R_B = \frac{V_{BB} - V_{BE}}{I_B} = \frac{5 - 0.7}{400\text{ }\mu\text{A}} = 10.75\text{ k}\Omega \approx 10\text{ k}\Omega$$

### Circuit Simulation & PCB Implementation
| Simulation Schematic | Hardware PCB Implementation |
| --- | --- |
| ![LED Chaser Circuit Simulation](./images/fig_02.jpg) | ![LED Chaser PCB](./images/fig_01.jpg) |

*(See [chaser_page_7.png](./images/chaser_page_7.png) for both breadboard and PCB comparison.)*

---

## Project 2: LED Dimmer Circuit (IRFZ44N MOSFET)

### Aim
To design and implement an analog LED dimmer using an **IRFZ44N** N-channel MOSFET and a **100 kΩ** potentiometer to smoothly vary LED brightness from **OFF to 100%**.

### Specifications
- **Input Voltage:** 9 V DC
- **Current Range:** 10 mA – 20 mA
- **Dimming Range:** 0% (OFF) to 100% brightness

### Circuit Components
| S.No | Component | Specification | Qty |
| --- | --- | --- | --- |
| 1 | Current-limiting resistor ($R_1$) | 220 Ω | 1 |
| 2 | Pull-down resistor ($R_2$) | 47 kΩ | 1 |
| 3 | MOSFET ($Q_1$) | IRFZ44N | 1 |
| 4 | Potentiometer ($RV_1$) | 100 kΩ | 1 |
| 5 | LED | 2 V | 1 |
| 6 | Power Supply | 9 V DC | 1 |

### Key Design Calculations
- **Current-Limiting Resistor:** $R = (9 - 2) / 0.02\text{ A} = 350\text{ }\Omega$ (standard **220 Ω** used for brighter output within safe limits).
- **Gate Voltage Control:** **100 kΩ** potentiometer varies the MOSFET gate voltage from 0 V to 9 V with minimal current draw.
- **Pull-Down Resistor:** **47 kΩ** ensures the gate discharges cleanly to 0 V when turned fully down.

### Schematic, Breadboard & PCB Results
| Proteus Schematic | Breadboard Setup | PCB Implementation |
| --- | --- | --- |
| ![LED Dimmer Schematic](./images/fig_03.png) | ![LED Dimmer Breadboard](./images/fig_04.jpg) | ![LED Dimmer PCB](./images/fig_05.jpg) |

---

## Repository Structure
```text
├── docs/
│   ├── LED_Chaser_Circuit_Report.pdf
│   └── LED_Dimmer_Circuit_Report.pdf
├── images/
│   └── ... (schematics, simulation captures, breadboard & PCB photos)
└── README.md
```

## Applications
Decorative and festival lighting, advertising boards, educational demonstrations of timing/sequential logic and transistor switching, and low-power adjustable lighting.
