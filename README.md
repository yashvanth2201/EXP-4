# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name:YASHVANTH B** | | **Reg. No.:26012368** | |
|---|---|---|---|
| **Date:03/12/2026** | | **Batch / Section:26ODJ121** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="568" height="388" alt="WhatsApp Image 2026-12-03 at 6 18 41 PM" src="https://github.com/user-attachments/assets/f14b5d88-64ce-4759-bedd-85ccdcb09d4b" />


**Figure 1:** Half wave rectifier without filter

### Half wave rectifier with filter

<img width="592" height="232" alt="WhatsApp Image 2026-12-03 at 6 20 14 PM" src="https://github.com/user-attachments/assets/695262f7-7747-4af8-a23a-71ef6e6cc9b8" />

### TABULATION:

<img width="764" height="284" alt="WhatsApp Image 2026-12-03 at 6 20 14 PM (1)" src="https://github.com/user-attachments/assets/0a4e1afb-c676-4aad-a12d-423dfd443cb4" />


**Figure 2:** Half wave rectifier with filter

### Full wave bridge rectifier without filter

<img width="1600" height="1097" alt="WhatsApp Image 2026-12-03 at 7 19 29 PM" src="https://github.com/user-attachments/assets/f281ecd0-5c90-4bc5-bd27-90d55eff833e" />


**Figure 3:** Full wave bridge rectifier without filter

### Full wave bridge rectifier with filter

<img width="1599" height="644" alt="WhatsApp Image 2026-12-03 at 7 19 29 PM (1)" src="https://github.com/user-attachments/assets/8bd6d9cf-460e-4072-a303-30f724bdcc7e" />

### TABULATION:

<img width="552" height="280" alt="WhatsApp Image 2026-12-03 at 6 20 16 PM" src="https://github.com/user-attachments/assets/bd0a3a6a-2143-40a1-bf7c-e73ad8037825" />



**Figure 4:** Full wave bridge rectifier with filter

## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1057" height="512" alt="721090340-eb0d40aa-8cfa-4ca6-a47f-31603eccbd9d" src="https://github.com/user-attachments/assets/c2ceedbf-d699-4b3d-947d-515ef499ea4a" />
<img width="1600" height="781" alt="721090833-daabf212-8816-484d-b8ed-d74c79219833" src="https://github.com/user-attachments/assets/8dda7cef-5a9a-40db-aca5-13ce5f8304dc" />



**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="868" height="488" alt="721091551-157b2a6f-c3a8-43f9-af1c-9695546c2ea4" src="https://github.com/user-attachments/assets/551740f0-4b8f-4c00-956d-2389ff978e34" />
<img width="1592" height="760" alt="721092286-c603906b-1864-438f-b0a4-b2da71cbe697" src="https://github.com/user-attachments/assets/c663b9a9-baa9-4c29-afe1-261ca97408c0" />
<img width="656" height="312" alt="WhatsApp Image 2026-12-03 at 6 20 14 PM (2)" src="https://github.com/user-attachments/assets/5f322b50-ae3d-466e-ac21-40c2fbc58eda" />




**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="906" height="498" alt="721092724-fcc38a8b-d134-477c-a76b-07925a40028d" src="https://github.com/user-attachments/assets/8d4eafc7-d494-4132-ba78-ec92a3c4df9f" />
<img width="750" height="396" alt="721093574-8e956d79-e265-48dd-ba97-cb3b13491a04" src="https://github.com/user-attachments/assets/9058924b-7ca8-49a3-af9d-2f78102032f6" />



**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="905" height="530" alt="721093952-52184a35-8e1d-4b02-93fa-eda153ddefb7" src="https://github.com/user-attachments/assets/ec78b7fc-5d92-476c-83c0-a132f9e205c4" />
<img width="757" height="406" alt="721094193-c66aeba7-a6d9-4f61-908a-820ec4d86e38" src="https://github.com/user-attachments/assets/33b95370-37a8-4b44-91a4-e1fbc7274514" />
<img width="596" height="396" alt="WhatsApp Image 2026-12-03 at 6 20 16 PM (1)" src="https://github.com/user-attachments/assets/6d8596bd-db15-43cb-a002-71fb649fcb62" />




**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
