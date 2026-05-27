# Automatic Cooling Fan Controller Using BD139 and LM35

## Overview
This project is a simple automatic cooling fan controller built using a BD139 transistor and an LM35 temperature sensor. The system demonstrates how a transistor can be used as an electronic switch to control a DC fan based on voltage and temperature input.

The project was assembled and tested using a breadboard prototype for learning basic electronics, transistor switching, and sensor integration.

---

# Project Objectives

- Understand transistor switching circuits
- Learn how LM35 temperature sensors work
- Control a DC fan using analog electronics
- Practice breadboard prototyping and troubleshooting

---

# Components Used

| Component | Quantity |
|---|---:|
| BD139 Transistor | 1 |
| LM35 Temperature Sensor | 1 |
| DC Fan 12V | 1 |
| Potentiometer 10kΩ | 1 |
| 330Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | Several |
| 12V Adapter | 1 |

---

# Circuit Concept

The BD139 transistor works as an electronic switch.

- The LM35 sensor and potentiometer provide control voltage to the transistor base.
- The resistor limits the base current.
- When the transistor becomes active, current flows from collector to emitter.
- The DC fan turns on automatically.

---

# BD139 Pin Configuration

Front View (Facing the Text)

```text
Emitter   Collector   Base
   |           |        |
  Left       Middle   Right
```

---

# Wiring Connections

## Fan Connections

```text
Fan Positive  -> +12V
Fan Negative  -> Collector (BD139)
```

## Transistor Connections

```text
Emitter -> Ground (-)
Collector -> Fan Negative
Base -> Resistor -> LM35 / Potentiometer
```

## Power Supply

```text
Adapter Positive -> Red Power Rail
Adapter Negative -> Blue Ground Rail
```

---

# Features

- Simple transistor switching circuit
- Automatic fan control concept
- Temperature sensor integration
- Adjustable control using potentiometer
- Breadboard prototype implementation

---

# Project Images

## Breadboard Prototype

![Circuit](images/rangkaian.jpeg)

---

# Project Demonstration

The prototype successfully demonstrated:
- Fan activation using transistor switching
- Voltage-based control using potentiometer
- Basic temperature control concept using LM35

Video demonstration available in:

```text
demo/demo.mp4
```

Presentation slides available in:

```text
docs/presentation.pdf
```

---

# Learning Outcomes

Through this project, the following concepts were learned:

- Basic analog electronics
- Transistor as an electronic switch
- Breadboard prototyping
- Sensor integration
- DC fan control
- Hardware troubleshooting

---

# Future Improvements

Possible future developments:
- Fully automatic temperature control
- PWM fan speed control
- Arduino or ESP32 integration
- LCD temperature monitoring
- Smart cooling automation system

---

# Repository Structure

```text
Automatic-Fan-Controller/
│
├── README.md
│
├── images/
│   └── rangkaian.jpeg
│
├── docs/
│   └── presentation.pdf
│
└── demo/
    └── demo.mp4
```

---

# Author

**Aldy Putra Manurung**  
Electrical Engineering Student  
Institut Teknologi Del

---

# Notes

This project was developed for educational purposes in basic electronics and hardware prototyping.

One incorrect jumper wire on a breadboard can destroy several hours of confidence almost instantly. Electrical engineering remains committed to character development through suffering.