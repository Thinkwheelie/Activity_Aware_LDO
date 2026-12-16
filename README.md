# Activity-Aware Chiplet LDO (`LDO_v1.1`) — `gpdk045`

An output-dominant, folded current-mode Low-Dropout Regulator (LDO) designed and verified in **Cadence Virtuoso / Spectre** using the **`gpdk045`** (45 nm, `tt`, `27 °C`) process.

---

## 1. Key Specifications & Operating Corners

| Parameter | Target / Value | Notes |
| :--- | :--- | :--- |
| **Input Supply (`VIN`)** | `1.4 V – 2.5 V` | Uses 2 V thick-oxide devices (`nmos2v`/`pmos2v`) with SOA cascodes |
| **Regulated Output (`VOUT`)** | `1.10 V` (`1.0 – 1.2 V` band) | Set via `VREF = 0.85 V` and `R1 = 7.35 kΩ`, `R2 = 25 kΩ` (`β = 0.773`) |
| **Load Current (`ILOAD`)** | `30 mA – 290 mA` | Tested across 4 corners (`A`, `B`, `C`, `D`) |
| **Output Decap (`CL` / `ESR`)** | `20 nF` / `0.1 Ω` | Dominant pole at `vout`; stress-tested at `10 nF` and `0 Ω` ESR |
| **Load Transient Step** | `200 mA` (`30 → 230 mA`) | `150 ns` nominal edge & `10 ns` stress edge; `≤ ±80 mV` droop, `≤ 300 ns` settling |
| **Loop Gain & Stability** | `T_DC ≥ 50 dB`, `PM > 60°` | Achieved `59 – 78 dB` DC loop gain and `75.8° – 94.6°` nominal PM |

### The 4 Operating Corners
* **Corner A (Idle):** `VIN = 2.5 V`, `ILOAD = 30 mA`
* **Corner B (Full Load):** `VIN = 2.5 V`, `ILOAD = 290 mA`
* **Corner C (Worst Headroom):** `VIN = 1.4 V`, `ILOAD = 290 mA` (`0.3 V` dropout)
* **Corner D (Low Supply Idle):** `VIN = 1.4 V`, `ILOAD = 30 mA`

---

## 2. Architecture & Design Progression (`v0` → `v1` → `v1.1`)

1. **`v0` (Baseline Miller LDO):** Internally compensated 2-stage LDO; trapped near `4–5 MHz` UGB by the `20 nF` load cap at light load (`~28°` PM, `~180 mV` droop).
2. **`v1` (Output-Dominant Folded Current-Mode):** Moved the dominant pole to `vout` (`20 nF`), added an `Rz`–`Cz` lag network at node `A`, and introduced a folded current-mode driver (`Mq` → `Mqc` → `1:4` `Mnd`/`Mn` → `Mnc` → diode `Md` forming a `1:50` mirror with the `22 mm` PMOS pass FET `M0`), pushing the gate pole above `80 MHz` and achieving `~20 MHz` idle UGB.
3. **`v1.1` (Final — Custom PMOS-Cascoded EA):** Added PMOS cascodes `M1c`/`M2c` (with supply-tracking bias `Vbp = VIN - 0.87 V` and source-tied bulks), widened `M1`/`M2` (`17.6 µm`) and `Mq` (`80 µm`), and scaled the divider 4× lower (`7.35 kΩ / 25 kΩ`)—raising DC loop gain to `59–78 dB` and reducing systematic input offset to `< 0.5 mV`.

---

## 3. Verified Simulation Results (`v1.1`)

| Corner / Test | Condition | UGB (MHz) | Phase Margin | Gain Margin |
| :--- | :--- | :---: | :---: | :---: |
| **Corner A (`stbA`)** | `2.5 V`, `30 mA`, `20 nF`, `0.1 Ω` | `15.80` | `75.8°` | `29.65 dB` |
| **Corner B (`stbB`)** | `2.5 V`, `290 mA`, `20 nF`, `0.1 Ω` | `78.83` | `90.1°` | `16.83 dB` |
| **Corner C (`stbC`)** | `1.4 V`, `290 mA`, `20 nF`, `0.1 Ω` | `32.52` | `94.6°` | `22.98 dB` |
| **Corner D (`stbD`)** | `1.4 V`, `30 mA`, `20 nF`, `0.1 Ω` | `14.47` | `80.5°` | `29.77 dB` |
| **Stress (`stbA_cl10`)** | `2.5 V`, `30 mA`, `CL = 10 nF` | `28.91` | `61.9°` | `24.35 dB` |
| **Stress (`stbA_esr0`)** | `2.5 V`, `30 mA`, `ESR = 0 Ω` | `15.54` | `64.9°` | `20.54 dB` |

* **Corner A DC Operating Point (`dcA`):** `V(fb) = 850.47 mV` (`0.47 mV` offset vs. `VREF = 850 mV`), `V(a) = 2.016 V`, `V(g) = 2.003 V`, `V(nd) = 0.502 V`, `I(V0) = 30.70 mA` (`IQ ≈ 0.70 mA`).

---

## 4. Repository Contents

```text
├── sims/
│   ├── v11_circuit.scs            # Complete 16-transistor LDO v1.1 Spectre netlist
│   ├── v11_dc.scs                 # 4-corner DC operating point & line/load sweep deck
│   ├── v11_stb.scs                # 4-corner & decap/ESR stress stability (loop-gain) deck
│   ├── v11_tran.scs               # Load transient step deck (nominal & fast edges)
│   ├── v11_psrr.scs               # 4-corner AC PSRR deck
│   ├── run_all.sh                 # Batch Spectre runner script
│   └── v11_ade_dcop_A.txt         # Exported Virtuoso ADE L Corner A transistor DCOP
├── virtuoso/
│   └── LDO/                       # Cadence Virtuoso library (LDO_v11 schematic & states)
├── docs/
│   ├── LDO_v11_Viva_Study_Guide.pdf
│   └── LDO_v11_3Sheet_Summary.pdf
└── README.md
```

---

## 5. How to Run Batch Simulations

Update the PDK model path (`__KIT__`) to point to your local `gpdk045` installation and run Spectre:

```bash
cd sims
sed "s#__KIT__#/path/to/gpdk045#" v11_stb.scs > run_v11_stb.scs
spectre run_v11_stb.scs +log v11_stb.log -format psfascii -raw psf_v11_stb
```

*(Note: Proprietary PDK model files from `gpdk045` are excluded from this repository.)*

## 6. Credits 


Yash Sultania


Abel B Aliyas

