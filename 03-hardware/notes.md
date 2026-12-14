# 🖥️ Lesson 3: Hardware, or "What's Inside This Box?"

`CF-03 | computer-fundamentals | 03-hardware`

**Priority:** 🔴 Essential  **Level:** Beginner

---

## 🎬 Getting Started

Think about it for a second: you press the power button, and a few seconds later you're writing code. In between, a whole army of parts is working together. Today we're opening the case and getting friendly with every single one of them.

**Hardware** means anything in the computer you can touch.

### 🗺️ Lesson Map

```mermaid
flowchart TD
    A["Hardware"] --> B["Big picture"]
    B --> C["Input and output"]
    C --> D["Motherboard and power supply"]
    D --> E["Ports and cables"]
    E --> F["Device types"]
    F --> G["Cards, boot, and cooling"]
    G --> H["Specs and assembly"]
    H --> I["Specialized hardware"]
```

---

## 🔴 1. The Big Picture: What's Inside the Case?

The whole computer follows one simple cycle: it **takes something in**, **works on it**, **keeps it**, and **shows the result**.

```mermaid
flowchart LR
    IN["⌨️ Input"] --> CPU["🧠 Processor"]
    CPU <--> RAM["📋 RAM"]
    RAM <--> DISK["🗄️ Storage"]
    CPU --> OUT["🖥️ Output"]
```

Three main players (details come in lessons 7 and 8):

| Part | Job | In the kitchen |
|---|---|---|
| Processor (CPU) | Executes instructions | The chef |
| Temporary memory (RAM) | Holds things in use; wiped on power off | The workbench |
| Storage | Keeps files permanently | The pantry |

🧠 **Memory hook:** "Chef, workbench, pantry."

💻 **In programming:** your program's variables live in RAM at runtime, and your code file lives in storage.

**Small example:** when you open a program, it comes from the pantry to the workbench, and the chef starts working.

❓ **Mid-lesson question:** Why does unsaved text disappear if the power goes out?
✅ **Answer:** because it was only in RAM, and RAM holds nothing without power.

---

## 🔴 2. Input Devices: The Computer's Ears and Eyes

Anything that carries information **from outside to inside** the computer.

### ⌨️ Keyboard

Every key you press sends a numeric code to the computer.

- **Analogy:** an order pad where you write your commands.
- 🧠 **Hook:** "Every key, a code."
- 💻 **In programming:** reading user input usually reads these keystrokes.
- **Example:** in a game, you press an arrow key and the character moves.

### 🖱️ Mouse

Converts your hand movement into pointer movement on screen.

- **Analogy:** your index finger in the digital world.
- 🧠 **Hook:** "Point and click."
- 💻 **In programming:** for every click you can define a reaction called an event.
- **Example:** clicking the "Buy" button on a website.

### 🎤 Microphone

Converts sound waves into an electrical signal and then into digital data.

- **Analogy:** the computer's ear.
- 🧠 **Hook:** "Air vibrates, becomes numbers."
- 💻 **In programming:** voice assistants and speech-to-text.
- **Example:** a video call with the team.

### 📠 Scanner

Captures a digital image from paper.

- **Analogy:** a copier that hands you a file instead of paper.
- 🧠 **Hook:** "Give paper, get a file."
- 💻 **In programming:** software that recognizes text inside images (OCR).
- **Example:** scanning university documents.

### 📷 Webcam

Captures live video.

- **Analogy:** the computer's eye.
- 🧠 **Hook:** "The eye on the monitor."
- 💻 **In programming:** computer vision projects, like face detection.
- **Example:** an online class.

❓ **Mid-lesson question:** Is a touchscreen input or output?
✅ **Answer:** both! It shows an image (output) and senses your finger touch (input).

---

## 🔴 3. Output Devices: The Computer's Mouth and Hands

Anything that delivers results **from inside to outside**.

### 🖥️ Monitor

Builds the image from tiny dots called pixels.

- **Analogy:** a shop window.
- 🧠 **Hook:** "A pixel is a brick of the image."
- 💻 **In programming:** page layouts must fit different sizes and resolutions.
- **Example:** "1920 × 1080" means 1920 pixels wide and 1080 pixels tall.

### 🖨️ Printer

Brings a file onto paper. The two common types are **inkjet** (cheaper to buy, good for color photos) and **laser** (fast, good for lots of text).

- **Analogy:** the reverse of a scanner.
- 🧠 **Hook:** "Scanner swallows, printer spits out."
- 💻 **In programming:** point-of-sale software that prints receipts.
- **Example:** printing a purchase receipt.

### 🔊 Speaker and Headphone

Convert digital data back into sound.

- **Analogy:** the computer's mouth.
- 🧠 **Hook:** "The microphone in reverse."
- 💻 **In programming:** notification sounds and game effects.
- **Example:** the ding of an incoming message.

```mermaid
flowchart LR
    U["👤 You"] -->|"keyboard, mouse, microphone"| PC["💻 Computer"]
    PC -->|"monitor, speaker, printer"| U
```

---

## 🔴 4. Motherboard: The Main City

The motherboard is a large board that every component connects to and communicates through.

- **Analogy:** a city. Components are buildings and the traces on the board are its streets.
- 🧠 **Hook:** "The mother gathers everyone together."
- 💻 **In programming:** you don't code against it directly, but it decides which parts your system accepts and how far it can be upgraded.
- **Example:** before buying RAM, check which type your motherboard supports.

```mermaid
flowchart TD
    MB["🏙️ Motherboard"] --> S["Socket: the CPU's home"]
    MB --> R["RAM slots"]
    MB --> P["Expansion slot: graphics card"]
    MB --> ST["Storage ports"]
    MB --> CH["Chipset: traffic police"]
    MB --> BAT["Small battery: system clock"]
    MB --> IO["Ports on the back of the case"]
```

English names you'll see on the motherboard box:

```
Socket
RAM Slot
PCIe Slot
SATA
M.2
Chipset
CMOS Battery
```

❓ **Mid-lesson question:** Does every processor fit every motherboard?
✅ **Answer:** No. The socket and chipset must be compatible with the processor.

---

## 🔴 5. Power Supply

The PSU (Power Supply Unit) converts city power (AC) into the low-voltage DC that components need, such as 12, 5, and 3.3 volts.

- **Analogy:** the heart pumping blood everywhere.
- 🧠 **Hook:** "Wild power comes in, tame power goes out."
- 💻 **In programming:** a weak PSU can cause sudden restarts during heavy work, and you'll think it's your code!
- **Example:** its capacity is measured in watts. A strong graphics card needs a stronger PSU.

```mermaid
flowchart LR
    W["🔌 City power"] --> PSU["⚡ Power supply"]
    PSU --> M["Motherboard"]
    PSU --> G["Graphics card"]
    PSU --> D["Disks"]
```

⚠️ **Safety:** never open the PSU itself. Even after unplugging, dangerous charge may remain inside.

---

## 🔴 6. Ports and Cables

A **port** is a connection hole on a device, and a **cable** is the road that plugs into it.

### 🔌 USB

The all-purpose port for mouse, keyboard, flash drive, and phone. It carries both data and power.

- **Analogy:** the universal outlet.
- 🧠 **Hook:** "The neighborhood handyman."
- 💻 **In programming:** to test a mobile app, you connect the phone through this.
- **Example:** copying files to a flash drive.

### 📺 HDMI

Carries video and audio over one cable.

- **Analogy:** a courier delivering the movie and its sound together.
- 🧠 **Hook:** "The TV cable."
- 💻 **In programming:** connecting a second monitor, which programmers love.
- **Example:** laptop to video projector.

### 🎮 DisplayPort

Also carries video and audio, and is seen mostly on graphics cards and computer monitors.

- **Analogy:** HDMI's professional sibling.
- 🧠 **Hook:** "DisplayPort is for the desk."
- 💻 **In programming:** multi-monitor setups.
- **Example:** high refresh-rate monitors.

### 🌐 Ethernet (RJ45)

A wired network cable.

- **Analogy:** a dedicated highway to the modem.
- 🧠 **Hook:** "Wired means stable."
- 💻 **In programming:** servers usually connect to the network through this.
- **Example:** connecting a computer to the modem.

### 🔄 USB Type-C

A small, reversible **shape** of connector. Important point: Type-C is only the shape and does not determine speed or capability. Two identically shaped ports may differ — one supports video and heavy charging, the other does not.

- **Analogy:** two identical doors, one opens to a storage room and the other to a hall.
- 🧠 **Hook:** "Same shape, different power."
- 💻 **In programming:** connecting a laptop to a dock and monitor with one cable.
- **Example:** chargers for modern phones.

| Port | Data | Video | Audio | Power |
|---|---|---|---|---|
| Regular USB | ✅ | usually ❌ | ✅ | ✅ |
| HDMI | limited | ✅ | ✅ | very little |
| DisplayPort | limited | ✅ | ✅ | very little |
| Ethernet | ✅ | ❌ | ❌ | only in special gear |
| Type-C | ✅ | depends | ✅ | ✅ |

---

## 🔴 7. Desktop, Laptop, and Mobile

The same ideas, in three sizes.

- **Analogy:** desktop is a detached house (roomy, changeable), laptop is a compact apartment, and mobile is a travel backpack.
- 🧠 **Hook:** "The smaller it is, the more glued together it is."
- 💻 **In programming:** an app that runs smoothly on desktop may be slow on a weak phone.
- **Example:** in many laptops, RAM is soldered to the board and cannot be upgraded.

| Feature | Desktop | Laptop | Mobile |
|---|---|---|---|
| Upgradability | Easy | Limited | Almost none |
| Power | Permanent | Battery and charger | Battery |
| Cooling | Strong | Limited | Usually fanless |
| Parts | Separate | Compact | Mostly on one chip |

In mobile, the processor, graphics, and several other parts are combined on one chip:

`SoC (System on a Chip)`

---

## 🟠 8. Graphics Card, Sound Card, and Network Card

### 🎨 Graphics Card (GPU)

Specializes in images and parallel computation. It is either inside the processor (**integrated**) or a separate card (**discrete**).

- **Analogy:** the CPU is one math professor; the GPU is a thousand students doing simple addition and multiplication at the same time.
- 🧠 **Hook:** "Many similar tasks belong to the GPU."
- 💻 **In programming:** game development and artificial intelligence.
- **Example:** training a deep learning model.

### 🎵 Sound Card

Translates between the digital world and real sound. Usually on the motherboard itself.

- **Analogy:** a simultaneous interpreter.
- 🧠 **Hook:** "Zeros and ones into music."
- 💻 **In programming:** recording and playback apps.
- **Example:** studios use separate, high-quality sound cards.

### 📡 Network Card (NIC)

Connects the computer to a network, wired or wireless.

- **Analogy:** the house's mailbox.
- 🧠 **Hook:** "The door out to the network."
- 💻 **In programming:** every program that connects to the internet passes through this.
- **Example:** a laptop's Wi-Fi card.

---

## 🟠 9. BIOS, UEFI, and POST: You Pressed Power — Now What?

- **BIOS / UEFI:** a small piece of software on a motherboard chip that runs first. UEFI is the newer generation of BIOS.
- **POST:** the initial check of components at power-on.
- **Analogy:** a pilot reviewing the checklist before takeoff.
- 🧠 **Hook:** "Check first, wake up second."
- 💻 **In programming:** to run a virtual machine, you usually enable virtualization from here.
- **Example:** the beeps or error lights at power-on are POST results.

```mermaid
flowchart TD
    A["🔘 Power button"] --> B["Power supply delivers power"]
    B --> C["BIOS or UEFI runs"]
    C --> D{"POST: is everything healthy?"}
    D -->|"No"| E["🚨 Beep, light, or error message"]
    D -->|"Yes"| F["Find the boot disk"]
    F --> G["Load the operating system into RAM"]
    G --> H["✅ Login screen"]
```

The key to enter settings varies by vendor. Common ones:

```
Delete
F2
```

---

## 🟠 10. Cooling and Heat

Components get hot while working. If they get too hot, they slow down to protect themselves.

`Thermal Throttling`

- **Analogy:** a runner who slows down when overheating.
- 🧠 **Hook:** "Hot means slow."
- 💻 **In programming:** running a heavy program for a long time on a laptop may slow down midway.
- **Example:** putting a laptop on a blanket blocks airflow.

```mermaid
flowchart LR
    C["🔥 Processor"] --> T["Thermal paste"]
    T --> H["Metal heatsink"]
    H --> F["🌀 Fan"]
    F --> A["Outside air"]
```

Some systems use liquid cooling instead of just a heatsink and fan.

---

## 🟠 11. Reading a Spec Sheet

`Spec Sheet`

A list of a device's parts and capabilities.

- **Analogy:** the nutrition label on food.
- 🧠 **Hook:** "Read the label before buying."
- 💻 **In programming:** every programming tool has "minimum system requirements."
- **Example:**

| Text | Simple meaning |
|---|---|
| 8-core processor | Eight execution units in one processor |
| 16 GB RAM | A fairly large workbench |
| 512 GB SSD | Fast storage |
| 15.6-inch screen | Screen diagonal size |

### 🔍 Check Your Own System Specs (Windows)

Press these two keys together:

```
Windows + R
```

Then type this and press Enter:

```
msinfo32
```

```mermaid
flowchart LR
    A["Windows and the R key"] --> B["Type the command"]
    B --> C["Enter"]
    C --> D["System Information window"]
```

Roughly what you'll see:

```
+--------------- System Information ----------------+
| System Summary    | OS Name        ...            |
|   Hardware ...    | System Type    ...            |
|   Components      | Processor      ...            |
|                   | Installed RAM  ...            |
+---------------------------------------------------+
```

To see graphics:

```
dxdiag
```

And to see live component activity, press these keys and then the named tab:

```
Ctrl + Shift + Esc
Performance
```

---

## 🟡 12. Assembly Steps (Conceptual)

`Assembly`

- **Analogy:** arranging furniture in a new home, in the right order.
- 🧠 **Hook:** "Onto the board first, into the case second."
- 💻 **In programming:** you don't need to master it, but it helps you understand system problems better.

```mermaid
flowchart TD
    A["1. Unplug power and discharge static electricity"] --> B["2. Install the processor on the motherboard"]
    B --> C["3. Thermal paste and cooler"]
    C --> D["4. Install RAM and storage"]
    D --> E["5. Mount the motherboard in the case"]
    E --> F["6. Install the power supply and cables"]
    F --> G["7. Install the graphics card if present"]
    G --> H["8. Power on and check POST"]
```

- **Example:** RAM has a notch that only fits one way. Don't force it!

---

## ⚪ 13. Specialized Hardware

| Type | Job | Analogy | 🧠 Hook |
|---|---|---|---|
| Server | Serves others around the clock | Restaurant kitchen | "Always awake" |
| Workstation | Heavy professional work like 3D design | Professional workshop bench | "Powerful and reliable" |
| Miner | Repetitive computation for cryptocurrency mining | Mine worker | "One job, nonstop" |

- 💻 **In programming:** the code you write often ends up running on a server.
- **Example:** when you open a website, a server answers you.

---

## 🔗 Putting the Pieces Together

Scenario: in your code editor, you press the Run button.

```mermaid
sequenceDiagram
    participant U as You
    participant I as Mouse
    participant S as Storage
    participant R as RAM
    participant C as Processor
    participant M as Monitor
    U->>I: Click Run
    I->>C: Click notification
    C->>S: Fetch the code
    S->>R: Load it
    R->>C: Instructions
    C->>M: Show the result
    M->>U: Program output
```

All of this is connected through the **motherboard**, powered by the **power supply**, and kept cool by the **cooling system**. (This is a simplified picture; the operating system coordinates in between.)

---

## 🃏 Summary Card

| Topic | One sentence |
|---|---|
| Hardware | Anything touchable |
| Input | From outside to inside |
| Output | From inside to outside |
| Motherboard | The city everything connects to |
| Power supply | Converts and distributes power |
| Type-C | Only a connector shape |
| Graphics card | Parallel computation and images |
| BIOS / UEFI | The first software that runs |
| POST | The power-on check |
| Cooling | Hot means slow |