# 10-bit SAR ADC in 90 nm CMOS (Cadence Virtuoso)

Transistor-level, schematic-only (pre-layout) design of a single-ended 10-bit SAR ADC with a 5+5 split capacitive DAC in GPDK 90 nm, plus standalone radiation-hardened (RHBD) flip-flop and comparator blocks.

Full details: [technical report](docs/SAR_ADC_Technical_Report.pdf)

## Specifications

| Parameter | Value |
|---|---|
| Resolution | 10 bits |
| Supply / Vref | 1.2 V (RHBD blocks: 1.0 V) |
| Input | Single-ended, 0 to 1.2 V |
| LSB | 1.1719 mV |
| SAR clock | 10 MHz |
| Conversion time | 1.2 us (12 cycles) |
| Sampling rate | 833.33 kS/s |
| Average power | 2.537 mW |
| CDAC | 5+5 split, Cu = 25 fF, Cbridge = 25.8065 fF, 1.6008 pF total |

## Results

- Dynamic latch comparator: 1020 ps delay, 48.54 uV offset, 283.6 nW
- Split CDAC: 16x less capacitance than an unsplit 10-bit array
- Closed loop at Vin = 700 mV: output code 575 (ideal 597), an uncalibrated offset of -22 LSB

## Limitations and future work

- No layout, DRC/LVS or post-layout simulation yet
- No INL/DNL or ENOB characterisation yet
- RHBD blocks are not yet integrated into the ADC
- Offset calibration and power reduction are pending

## Repository layout

- `docs/` - report and schematic/waveform document
- `images/` - screenshots grouped by circuit block

## References

Based mainly on D. M. Ellaithy, *J. Electr. Syst. Inf. Technol.*, 2024 (ADC architecture) and M. Yan et al., *IEEE TVLSI*, 2025 (RHBD blocks). The full list is in the report.

## Schematics and waveforms

### Top-level 10-bit SAR ADC

**Schematic**

![Top-level 10-bit SAR ADC schematic](images/01-sar-adc-top/schematic.png)

**Testbench**

![Top-level 10-bit SAR ADC testbench](images/01-sar-adc-top/testbench.png)

**Waveform**

![Top-level 10-bit SAR ADC waveform](images/01-sar-adc-top/waveform.png)

### Bootstrapped sampling switch

**Schematic**

![Bootstrapped sampling switch schematic](images/02-bootstrap-switch/schematic.png)

**Waveform**

![Bootstrapped sampling switch waveform](images/02-bootstrap-switch/waveform.png)

### Two-stage dynamic latch comparator

**Schematic**

![Two-stage dynamic latch comparator schematic](images/03-dynamic-comparator/schematic.png)

**Testbench**

![Two-stage dynamic latch comparator testbench](images/03-dynamic-comparator/testbench.png)

**Waveform**

![Two-stage dynamic latch comparator waveform](images/03-dynamic-comparator/waveform.png)

### Transmission-gate DAC switch

**Schematic**

![Transmission-gate DAC switch schematic](images/04-dac-switch/schematic.png)

### 10-bit 5+5 split CDAC

**Schematic**

![10-bit 5+5 split CDAC schematic](images/05-split-cdac/schematic.png)

**Schematic left**

![10-bit 5+5 split CDAC schematic-left](images/05-split-cdac/schematic-left.png)

**Schematic right**

![10-bit 5+5 split CDAC schematic-right](images/05-split-cdac/schematic-right.png)

**Testbench**

![10-bit 5+5 split CDAC testbench](images/05-split-cdac/testbench.png)

**Waveform**

![10-bit 5+5 split CDAC waveform](images/05-split-cdac/waveform.png)

### 10-bit SAR logic

**Schematic**

![10-bit SAR logic schematic](images/06-sar-logic/schematic.png)

**Schematic zoom**

![10-bit SAR logic schematic-zoom](images/06-sar-logic/schematic-zoom.png)

**Testbench**

![10-bit SAR logic testbench](images/06-sar-logic/testbench.png)

**Waveform**

![10-bit SAR logic waveform](images/06-sar-logic/waveform.png)

### Conventional D flip-flop

**Testbench**

![Conventional D flip-flop testbench](images/07-d-flip-flop/testbench.png)

**Waveform**

![Conventional D flip-flop waveform](images/07-d-flip-flop/waveform.png)

### DICE D flip-flop (RHBD, standalone)

**Schematic**

![DICE D flip-flop (RHBD, standalone) schematic](images/08-dice-flip-flop/schematic.png)

**Reset structure**

![DICE D flip-flop (RHBD, standalone) reset-structure](images/08-dice-flip-flop/reset-structure.png)

**Master slave**

![DICE D flip-flop (RHBD, standalone) master-slave](images/08-dice-flip-flop/master-slave.png)

**Testbench**

![DICE D flip-flop (RHBD, standalone) testbench](images/08-dice-flip-flop/testbench.png)

**Waveform**

![DICE D flip-flop (RHBD, standalone) waveform](images/08-dice-flip-flop/waveform.png)

### Strong-arm Quatro-latch comparator (RHBD, standalone)

**Schematic**

![Strong-arm Quatro-latch comparator (RHBD, standalone) schematic](images/09-quatro-comparator/schematic.png)

**Testbench**

![Strong-arm Quatro-latch comparator (RHBD, standalone) testbench](images/09-quatro-comparator/testbench.png)

**Waveform**

![Strong-arm Quatro-latch comparator (RHBD, standalone) waveform](images/09-quatro-comparator/waveform.png)
