# Custom NFC Business Card

This is a custom NFC business card where you can scan the NFC and it takes you to my website! There also QR codes throughout the card taking you to different links.

This card also comes with a unique LED blinking feature where if you hold the NFC reader on the antenna, the two LEDs (D1 and D2) blink alternatingly!

It combines both advent days 3 and 6! No 555 timer used though. Instead it utilizes a 74AUP1G14 for counting and 74AUP1G74 to alternate the LEDs.
Because of the limits of NFC, I could only get two LEDs on there since the voltage is very low but it is fine. It should still work.

# BOM
Shipping cost not included.
| Qty | Value           | Footprint                                | Cost (USD) |
|-----|-----------------|------------------------------------------|------------|
| 3   | Capacitor 68nF  | Capacitor_SMD:C_0603_1608Metric          | 0.03       |
| 1   | Capacitor 100nF | Capacitor_SMD:C_0603_1608Metric          | 0.01       |
| 2   | LED <2V         | LED_SMD:LED_0603_1608Metric              | 0.06       |
| 2   | Resistor 1k     | Resistor_SMD:R_0603_1608Metric           | 0.02       |
| 2   | Resistor 10k    | Resistor_SMD:R_0603_1608Metric           | 0.02       |
| 1   | Resistor 4.7M   | Resistor_SMD:R_0603_1608Metric           | 0.01       |
| 1   | NT3H2111W0FHKH  | NFC:NXP_SOT902-3_XQFN-8_1.6x1.6mm_P0.5mm | 0.62       |
| 1   | 74AUP1G14       | Package_TO_SOT_SMD:SOT-353_SC-70-5       | 0.22       |
| 1   | 74AUP1G74       | Package_SO:VSSOP-8_2.3x2mm_P0.5mm        | 0.43       |

# Previews

## Schematics
<img width="1391" height="695" alt="image" src="https://github.com/user-attachments/assets/08fe94d9-82fb-4981-a7c2-2e5d1376b391" />

## PCB
<img width="1087" height="775" alt="image" src="https://github.com/user-attachments/assets/8504df80-c4b8-43c5-b439-6dea255583e5" />

## 3D renders
<img width="1072" height="767" alt="image" src="https://github.com/user-attachments/assets/9e24b465-dea2-4945-ae52-b0042d5da4ba" />
<img width="1135" height="781" alt="image" src="https://github.com/user-attachments/assets/f709e29e-3004-49c9-a8dd-6286ccf439d0" />
