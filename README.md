# Group 1 AIML – Engineering Exploration Mini Projects

Two hands-on projects from our Engineering Exploration course:

1. **Electric Diya** – a flameless, hand-decorated diya lit by an LED.
2. **AI Paper & Plastic Sorter** – a camera and AI model that recognises paper and plastic, and a servo that tilts a tray so each piece slides into the right bin.

| | |
|---|---|
| **Mentor** | Mrs. M. S. Patil |
| **Team** | Himanshu Durge, Suhrud Bhave, Aditya Rahirkar, Indrayani Sawant |

---

## Contents
- [Project 1: Electric Diya](#project-1-electric-diya)
- [Project 2: AI Paper & Plastic Sorter](#project-2-ai-paper--plastic-sorter)
- [Videos](#videos)
- [Repository structure](#repository-structure)
- [Team](#team)

---

# Project 1: Electric Diya

<p align="center">
  <img src="images/electric-diya.jpg" alt="Our electric diya with painted frogs, mushrooms and a snail around a glowing LED" width="320">
</p>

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

Example (replace with your own values): with a 9 V battery, an LED that drops about 2 V and a safe current of 20 mA,
R = (9 − 2) / 0.02 = 350 Ω, so we choose the nearest standard value, **330 Ω**.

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

<p align="center">
  <img src="images/sorter-final-concept.png" alt="Final concept sketch of the sorter" width="560">
</p>

## Why we built it
Mixed waste is hard to recycle, and manual separation is slow. We wanted a simple, low-cost model that shows how a camera and a small AI model can do the first sorting step.

## How it works

```mermaid
flowchart LR
    A[Phone camera<br/>Iriun Webcam] -->|video| B[Laptop<br/>Teachable Machine model<br/>in Chrome]
    B -->|letter P or L<br/>USB serial, 9600 baud| C[Arduino Uno]
    C -->|PWM on pin 9| D[SG90 servo]
    D --> E[Tilting tray]
    E --> F[Paper bin]
    E --> G[Plastic bin]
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

<p align="center">
  <img src="images/sorter-block-diagram.png" alt="Block diagram of the sorter" width="700">
</p>

## The AI model
We trained an image model with **[Teachable Machine](https://teachablemachine.withgoogle.com/)** using three classes: **Paper**, **Plastic** and **Empty** (the empty tray, so nothing moves when there is no piece).

Teachable Machine uses *transfer learning*:
1. Training images are recorded with the phone camera in the final setup, using many different pieces, positions and angles.
2. Each image is resized and passed through a **pre-trained MobileNet** network, which is used as a feature extractor.
3. A small classification layer on top is trained in the browser (TensorFlow.js). Its last layer uses **softmax**, so the class probabilities add up to 1.
4. The model is exported as a TensorFlow.js model and loaded by the web page through a shareable link.

## Mechanical design (CAD)
We designed the model in **Onshape**: a hooded cardboard box with a flat tray that rocks about its centre line, a servo behind the tray, and two bins on the sides. The tray tilts about ±50° so pieces slide off.

<p align="center">
  <img src="images/sorter-assembly-views.png" alt="Isometric, front and top views of the assembly" width="640">
</p>

The part files are in [`cad/`](cad/) as STL files in millimetres (see [`cad/README.txt`](cad/README.txt) for sizes and positions).

## Software
- **Arduino sketch:** [`code/arduino/sorter.ino`](code/arduino/sorter.ino)
- **Web page that runs the model and talks to the Arduino:** [`code/web/sorter.html`](code/web/sorter.html)

The Arduino sketch listens for one letter over serial:

```cpp
void loop() {
  if (Serial.available() > 0) {
    char command = Serial.read();

    if (command == 'P') {
      tiltTo(PAPER_ANGLE);      // 40 degrees
    } else if (command == 'L') {
      tiltTo(PLASTIC_ANGLE);    // 140 degrees
    }
  }
}
```

## How to run it
1. **Wire** the servo as shown above and plug the Arduino into the laptop.
2. In the **Arduino IDE**, choose *Board → Arduino Uno* and the correct port, open `code/arduino/sorter.ino` and upload it.
3. Install the **Iriun Webcam** app on the phone and the desktop app on the laptop (same Wi-Fi). In Chrome, set *Iriun Webcam* as the camera (`chrome://settings/content/camera`).
4. Train your own model in Teachable Machine (classes `Paper`, `Plastic`, `Empty`) and export it: *Export Model → TensorFlow.js → Upload → copy the link*.
5. Open `code/web/sorter.html` in a text editor and replace `PASTE_YOUR_MODEL_LINK_HERE/` with your link (keep the final `/`).
6. Make sure the Arduino **Serial Monitor is closed**, then open `sorter.html` in **Chrome or Edge**.
7. Click **Connect Arduino**, pick the Uno, then click **Start camera and AI**.
8. Place a dry piece of paper or plastic on the tray.

## Results
> **TODO:** write your test result, for example: "Tested with 20 pieces (10 paper, 10 plastic): **X out of 20** sorted correctly."

## Limitations
- Works on small, clean, dry pieces similar to the training images.
- Needs the laptop and steady lighting; the phone and lights must not move after training.
- Transparent or very thin plastic can be hard for the camera to recognise.
- One piece at a time, with a short pause between pieces.

## Future improvements
- An automatic feeder so pieces arrive one by one.
- A third bin for other waste.
- More training images and more material classes.
- Running the model on a small board so the laptop is not needed.

---

# Videos

> **TODO:** add your video links or files here.

| Video | Link |
|---|---|
| AI Paper & Plastic Sorter – project explanation | [`videos/sorter-explanation.mp4`](videos/sorter-explanation.mp4) |
| Electric Diya – project explanation (optional) | [`videos/diya-explanation.mp4`](videos/diya-explanation.mp4) |

---

# Repository structure

```
.
├── README.md
├── images/                    # photos and diagrams used in this README
├── code/
│   ├── arduino/sorter.ino     # servo control sketch
│   └── web/sorter.html        # runs the Teachable Machine model, talks to the Arduino
├── cad/                       # STL parts of the sorter (millimetres) + README.txt
└── videos/                    # project explanation videos
```

---

# Team

| Name | Role |
|---|---|
| Himanshu Durge | Team lead, planning, mentor communication, final report |
| Suhrud Bhave | Concept design and CAD |
| Aditya Rahirkar | Materials, bill of materials, embodied energy and sustainability |
| Indrayani Sawant | Model building, servo and electronics setup, testing |

**Mentor:** Mrs. M. S. Patil

Thank you to our mentor and our college lab for the Arduino and servo.
