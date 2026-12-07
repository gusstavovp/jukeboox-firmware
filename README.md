# Jukeboox — firmware da Parte 2

A ESP32 lê os discos RFID, controla o DFPlayer Mini e oferece um painel Wi-Fi local com título da faixa, volume de **0 a 30** e controles de reprodução.

- [Tabela completa de faixas por arquivo](docs/faixas-microsd.md)
- [Sketch do produto](Jukeboox_Produto/Jukeboox_Produto.ino)
- [Esquema elétrico e tabela de ligações](docs/esquema-eletrico.md)
- [Simulação e documentação da Parte 1](https://gusstavovp.github.io/jukeboox-circuito-3d/)

## Reprodução da montagem

1. Use uma ESP32 DOIT DevKit V1, um RC522, um DFPlayer Mini, um microSD FAT32, um PAM8406 HW-301, dois alto-falantes compatíveis, fonte externa de 5 V, jack, protoboard, jumpers e a caixa. Consulte o esquema para montar a bancada com a alimentação desligada.
2. No Arduino IDE, instale o pacote de placas **esp32** da Espressif e as bibliotecas [MFRC522](https://github.com/miguelbalboa/rfid) e [DFRobotDFPlayerMini](https://github.com/DFRobot/DFRobotDFPlayerMini). Abra o sketch, selecione a **DOIT ESP32 DEVKIT V1** e a porta da placa.
3. Coloque as pastas `01` a `06` diretamente na raiz do microSD FAT32. Em cada pasta, comece em `0001.mp3` e siga sem lacunas. Exemplos: `/01/0001.mp3`, `/02/0001.mp3` e `/06/0001.mp3`. Confira a ordem na [tabela de faixas](docs/faixas-microsd.md).
4. Grave o firmware na ESP32. Abra o Monitor Serial em **115200 baud**, aproxime um disco por vez e anote o UID exibido. Registre qual pasta pertence a cada disco.
5. Os seis UIDs já estão cadastrados conforme a tabela abaixo. Ao substituir um disco, atualize o UID correspondente na tabela `musicas` e grave novamente.
6. No celular, conecte-se à rede **Jukeboox** com a senha `jukeboox` e acesse [o painel local](http://192.168.4.1/). Aproxime um disco cadastrado e confira o áudio, a faixa exibida, a troca de disco e os botões.

| Pasta | Seleção no código | Faixas no catálogo | UID nesta revisão |
| --- | --- | ---: | --- |
| 01 | Guilherme Soares | 10 | `E16BDADC` |
| 02 | Gustavo Araujo | 12 | `416F90DC` |
| 03 | Gustavo Lima | 10 | `01CE92DC` |
| 04 | Paulo Gabryel | 10 | `01398ADC` |
| 05 | Pedro Victor | 17 | `B1BC05DD` |
| 06 | Raycia Jordana | 10 | `017741DD` |

A montagem da caixa está em andamento. A conferência final deve comparar as ligações e as faixas reais com esta revisão.
