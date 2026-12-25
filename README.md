# Group 1 AIML – Engineering Exploration Mini Projects

Two hands-on projects from our Engineering Exploration course:

1. **Electric Diya** – a flameless, hand-decorated diya lit by an LED.
2. **AI Paper & Plastic Sorter** – a camera and an AI model that recognise paper and plastic, and a servo that tilts a tray so each piece slides into the right bin.

**Mentor:** Mrs. M. S. Patil
**Team:** Himanshu Durge, Suhrud Bhave, Aditya Rahirkar, Indrayani Sawant

---

## Contents
- [Project 1: Electric Diya](#project-1-electric-diya)
- [Project 2: AI Paper & Plastic Sorter](#project-2-ai-paper--plastic-sorter)
- [Videos](#videos)
- [Team](#team)

---

# Project 1: Electric Diya

## What it is
A safe, flameless diya. A small LED sits in the orange diya cup and glows like a flame, so it can be used indoors without oil, fire or smoke. The base is shaped like a green leaf and decorated by hand with two frogs, a big red mushroom "umbrella", a small mushroom, a snail and a flower.

## Components

| Component | Quantity | Purpose |
|---|---|---|
| LED | 1 | The "flame" |
| Resistor | 1 | Limits the current so the LED does not burn out |
| Connecting wires | as needed | Join the parts |
| 9 V battery (with clip) | 1 | Power supply |

> **TODO:** add your resistor value (for example 330 Ω).

## Circuit
The LED, resistor and battery are connected in a single loop (a series circuit):

```
 Battery (+) ──── Resistor ──── LED (long leg, +)
                                 LED (short leg, −) ──── Battery (−)
```

- The **long leg** of the LED (anode) goes toward the battery's **positive** side.
- The **short leg** (cathode) goes toward the battery's **negative** side.
- The LED is always connected **through the resistor**, never straight to the battery.

### Why the resistor?
A 9 V battery gives much more voltage than an LED can take, so too much current would flow and destroy it. The resistor value comes from Ohm's law:

```
R = (V_battery − V_LED) / I_LED
```

Example (replace with your own values): with a 9 V battery, an LED that drops about 2 V and a safe current of 20 mA, R = (9 − 2) / 0.02 = 350 Ω, so we choose the nearest standard value, **330 Ω**.

## How it works
1. Connect the battery clip and current flows: battery → resistor → LED → battery.
2. The LED lights up and glows inside the diya cup.
3. Disconnect the battery to turn it off.

## Safety
- Never connect the LED directly to the 9 V battery without the resistor.
- Do not let the two battery terminals touch each other or bare wires.
- Cover the joints with tape and disconnect the battery when it is not in use.

---

# Project 2: AI Paper & Plastic Sorter

A tabletop model that separates small, dry pieces of paper and plastic. A phone camera looks at a tray, an AI image model decides **Paper**, **Plastic** or **Empty**, and an Arduino turns a servo that tilts the tray toward the correct bin.

## Why we built it
Mixed waste is hard to recycle, and manual separation is slow. We wanted a simple, low-cost model that shows how a camera and a small AI model can do the first sorting step.

## How it works

```
Phone camera  →  Laptop (AI model)  →  Arduino Uno  →  Servo  →  Tilting tray  →  Paper bin / Plastic bin
```

1. A piece is placed on the cardboard tray inside a hood that keeps the light steady.
2. The phone camera (used as a webcam) looks down at the tray.
3. The model on the laptop gives a probability for each class: *Paper*, *Plastic*, *Empty*.
4. When one class is at least **90 %** sure for **10 frames in a row**, the page sends `P` (paper) or `L` (plastic) to the Arduino. *Empty* does nothing.
5. The Arduino tilts the servo to **40°** (paper) or **140°** (plastic), waits for the piece to slide off, and returns to **90°** (level).
6. The page waits a few seconds before accepting the next result.

## Hardware

| Part | Notes |
|---|---|
| Arduino Uno | Provided by our college lab |
| SG90 micro servo | Provided by our college lab |
| Jumper wires (3, male-to-male) and USB cable | |
| Phone (camera) | Used as a webcam with the Iriun Webcam app |
| Laptop | Runs the AI model in Chrome or Edge |
| Structure | Cardboard, glue, chart paper and colored paper |

### Wiring (servo to Arduino)

| Servo wire | Arduino pin |
|---|---|
| Brown (ground) | GND |
| Red (power) | 5V |
| Yellow (signal) | Digital pin 9 (~9) |

The Arduino is powered from the laptop through the USB cable (5 V). No separate battery is needed.

## The AI model
We trained an image model with **Teachable Machine** (https://teachablemachine.withgoogle.com/) using three classes: **Paper**, **Plastic** and **Empty** (the empty tray, so nothing moves when there is no piece).

Teachable Machine uses *transfer learning*:
1. Training images are recorded with the phone camera in the final setup, using many different pieces, positions and angles.
2. Each image is resized and passed through a **pre-trained MobileNet** network, which is used as a feature extractor.
3. A small classification layer on top is trained in the browser (TensorFlow.js). Its last layer uses **softmax**, so the class probabilities add up to 1.
4. The model is exported as a TensorFlow.js model and loaded by the web page through a shareable link.

## Mechanical design (CAD)
We designed the model in **Onshape**: a hooded cardboard box with a flat tray that rocks about its centre line, a servo behind the tray, and two bins on the sides. The tray tilts about ±50° so pieces slide off.

## Software
The Arduino sketch listens for one letter over serial:

```cpp
#include <Servo.h>

Servo sorter;

const int SERVO_PIN = 9;
const int CENTER_ANGLE  = 90;
const int PAPER_ANGLE   = 40;    // tilts one way
const int PLASTIC_ANGLE = 140;   // tilts the other way

void setup() {
  Serial.begin(9600);
  sorter.attach(SERVO_PIN);
  sorter.write(CENTER_ANGLE);
}

void loop() {
  if (Serial.available() > 0) {
    char command = Serial.read();

    if (command == 'P') {
      tiltTo(PAPER_ANGLE);
    } else if (command == 'L') {
      tiltTo(PLASTIC_ANGLE);
    }
  }
}

void tiltTo(int angle) {
  sorter.write(angle);
  delay(1000);                         // time for the item to slide off
  sorter.write(CENTER_ANGLE);
  delay(500);
  while (Serial.available() > 0) {     // throw away extra letters that arrived meanwhile
    Serial.read();
  }
}
```

A web page (`sorter.html`) runs the Teachable Machine model in Chrome or Edge, reads the camera, and sends `P` or `L` to the Arduino over USB (Web Serial).

## How to run it
1. **Wire** the servo as shown above and plug the Arduino into the laptop.
2. In the **Arduino IDE**, choose *Board → Arduino Uno* and the correct port, then upload the sketch above.
3. Install the **Iriun Webcam** app on the phone and the desktop app on the laptop (same Wi-Fi). In Chrome, set *Iriun Webcam* as the camera (`chrome://settings/content/camera`).
4. Train your own model in Teachable Machine (classes `Paper`, `Plastic`, `Empty`) and export it: *Export Model → TensorFlow.js → Upload → copy the link*.
5. Put your model link in `sorter.html` (keep the final `/`).
6. Make sure the Arduino **Serial Monitor is closed**, then open `sorter.html` in **Chrome or Edge**.
7. Click **Connect Arduino**, pick the Uno, then click **Start camera and AI**.
8. Place a dry piece of paper or plastic on the tray.

## Results
