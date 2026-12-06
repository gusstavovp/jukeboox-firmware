# Esquema elétrico — Jukeboox Parte 2

Referência de montagem baseada na pinagem do firmware e na documentação do circuito. Confirme a correspondência com o protótipo fechado antes da entrega final.

```mermaid
flowchart TD
    Fonte["Fonte externa 5 V e jack"] --> Trilhos["Trilhos 5 V e GND"]
    Trilhos --> ESP["ESP32 DOIT"]
    Trilhos --> DF["DFPlayer Mini"]
    Trilhos --> AMP["PAM8406 HW-301"]
    ESP -->|"3,3 V e SPI"| RFID["RC522"]
    ESP <-->|"UART 9600"| DF
    SD["microSD FAT32"] --- DF
    DF -->|"DAC L e R"| AMP
    AMP --> Falantes["Falantes esquerdo e direito"]
```

| Origem | Destino | Função |
| --- | --- | --- |
| Jack + e − | Trilhos +5 V e GND da protoboard | Alimentação externa |
| Trilhos +5 V e GND | ESP32 5V/VIN e GND | Alimentação da ESP32 |
| Trilhos +5 V e GND | DFPlayer VCC/GND e PAM8406 5V/GND | Alimentação do áudio |
| ESP32 3V3 e GND comum | RC522 3.3V e GND | Alimentação do leitor |
| ESP32 GPIO5 | RC522 SDA/SS | Seleção SPI |
| ESP32 GPIO18 | RC522 SCK | Clock SPI |
| ESP32 GPIO19 | RC522 MISO | Dados do leitor |
| ESP32 GPIO23 | RC522 MOSI | Dados para o leitor |
| ESP32 GPIO22 | RC522 RST | Reset do leitor |
| ESP32 GPIO21 (TX) | DFPlayer RX | Comandos UART |
| DFPlayer TX | ESP32 GPIO32 (RX) | Eventos UART |
| DFPlayer DAC_L e DAC_R | PAM8406 LIN e RIN, com GND de áudio comum | Entrada de áudio estéreo |
| PAM8406 LOUT+/LOUT− | Par do falante esquerdo | Saída esquerda |
| PAM8406 ROUT+/ROUT− | Par do falante direito | Saída direita |

A ESP32 fica fora da protoboard, e o DFPlayer fica na protoboard. O RC522 fica sob a área de aproximação do disco. Os pinos IRQ do RC522, BUSY e SPK1/SPK2 do DFPlayer ficam livres. A manivela é decorativa. Na conferência da caixa, registre fotos do interior e a especificação dos alto-falantes efetivamente instalados.
