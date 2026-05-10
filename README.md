#VitalSync-IC-design-using-kicad
/  — KiCad PCB Design

A hardware design project for a **pulse oximeter (SpO2 monitor)** built around the **MAX30102** sensor, **Arduino UNO**, and **SSD1306 OLED display**. The schematic and PCB layout were designed using **KiCad 9.0**.

---

## 📸 Preview

### Schematic
![Schematic](images/schematic.png)

### PCB Layout
![PCB Layout](images/pcb-layout.png)

### 3D View
![3D Viewer](images/3d-viewer.png)

---

## 🧰 Components

| Component | Description |
|-----------|-------------|
| **Arduino UNO** | Main microcontroller (ATmega328P) |
| **MAX30102** | Heart rate & SpO2 sensor module (I²C) |
| **SSD1306** | 0.96" OLED display module (I²C) |
| **Resistors** | Pull-up and current-limiting resistors |
| **Capacitors** | Decoupling capacitors |
| **LED** | Status indicator |

---

## 📁 Project Structure

```
.
├── project.kicad_pro        # KiCad project file
├── project.kicad_sch        # Schematic
├── project.kicad_sch-bak    # Schematic backup
├── project.kicad_pcb        # PCB layout
├── project.kicad_prl        # PCB local settings
├── spo2_stuff.kicad_sym     # Custom symbol library (MAX30102, SSD1306)
├── sym-lib-table            # Symbol library table
├── fp-lib-table             # Footprint library table
├── images/
│   ├── schematic.png        # Schematic screenshot
│   ├── pcb-layout.png       # PCB layout screenshot
│   └── 3d-viewer.png        # 3D render of the PCB
└── docs/
    └── BOM.md               # Bill of Materials
```

---

## 🔌 Connections

| MAX30102 Pin | Arduino UNO |
|--------------|-------------|
| VIN          | 3.3V        |
| GND          | GND         |
| SDA          | A4 (SDA)    |
| SCL          | A5 (SCL)    |

| SSD1306 Pin  | Arduino UNO |
|--------------|-------------|
| VCC          | 3.3V / 5V   |
| GND          | GND         |
| SDA          | A4 (SDA)    |
| SCL          | A5 (SCL)    |

Both the MAX30102 and SSD1306 share the I²C bus (A4/A5 on Arduino UNO).

---

## 🛠️ Tools Required

- [KiCad 9.0](https://www.kicad.org/) — to open and edit the schematic/PCB files
- Arduino IDE — to program the microcontroller

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/spo2-kicad-project.git
   cd spo2-kicad-project
   ```

2. **Open in KiCad:**
   - Launch KiCad 9.0
   - File → Open Project → select `project.kicad_pro`

3. **View Schematic:**
   - Open `project.kicad_sch` in the KiCad Schematic Editor (Eeschema)

4. **View PCB Layout:**
   - Open `project.kicad_pcb` in the KiCad PCB Editor (Pcbnew)

---

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙋 Author

Created with KiCad 9.0. Contributions and suggestions are welcome — feel free to open an issue or pull request!
