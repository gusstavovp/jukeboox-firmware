# Jukeboox — firmware da Parte 2

A ESP32 lê os discos RFID, controla o DFPlayer Mini e oferece um painel Wi-Fi local com título da faixa, volume de **0 a 30** e controles de reprodução.

- [Sketch do produto](Jukeboox_Produto/Jukeboox_Produto.ino)
- [Esquema elétrico e tabela de ligações](docs/esquema-eletrico.md)
- [Simulação e documentação da Parte 1](https://gusstavovp.github.io/jukeboox-circuito-3d/)

## Reprodução da montagem

1. Use uma ESP32 DOIT DevKit V1, um RC522, um DFPlayer Mini, um microSD FAT32, um PAM8406 HW-301, dois alto-falantes compatíveis, fonte externa de 5 V, jack, protoboard, jumpers e a caixa. Consulte o esquema para montar a bancada com a alimentação desligada.
2. No Arduino IDE, instale o pacote de placas **esp32** da Espressif e as bibliotecas [MFRC522](https://github.com/miguelbalboa/rfid) e [DFRobotDFPlayerMini](https://github.com/DFRobot/DFRobotDFPlayerMini). Abra o sketch, selecione a **DOIT ESP32 DEVKIT V1** e a porta da placa.
3. Coloque as pastas `01` a `06` diretamente na raiz do microSD FAT32. Em cada pasta, comece em `0001.mp3` e siga sem lacunas. Exemplos: `/01/0001.mp3`, `/02/0001.mp3` e `/06/0001.mp3`. Use a ordem dos títulos no código para as pastas de catálogo conhecido.
4. Ajuste `SENHA_WIFI` para uma senha própria de 8 a 63 caracteres e grave. Abra o Monitor Serial em **115200 baud**, aproxime um disco por vez e anote o UID exibido. Registre qual pasta pertence a cada disco.
5. Na tabela `musicas`, troque o `nullptr` da coluna de UID pela sequência confirmada entre aspas, em maiúsculas e sem espaços. Use um UID diferente em cada entrada. Para a pasta `06`, ajuste também `totalPasta06` para o número real de MP3 e o nome da seleção. O painel usa rótulos como **Faixa 1** para essa pasta enquanto o catálogo de títulos estiver pendente. Grave novamente.
6. No celular, conecte-se à rede **Jukeboox** e acesse [o painel local](http://192.168.4.1/). Aproxime um disco cadastrado e confira o áudio, a faixa exibida, a troca de disco e os botões.

| Pasta | Seleção no código | Faixas no catálogo | UID nesta revisão |
| --- | --- | ---: | --- |
| 01 | Gustavo Araujo | 12 | A confirmar |
| 02 | Raycia Jordana | 10 | A confirmar |
| 03 | Guilherme Soares | 10 | A confirmar |
| 04 | Paulo Gabryel | 10 | A confirmar |
| 05 | Gustavo Lima | 10 | A confirmar |
| 06 | Playlist 06 | A confirmar | A confirmar |

As entradas sem UID confirmado ficam desativadas. A pasta 06 também exige uma quantidade de faixas maior que zero. A montagem da caixa está em andamento. A conferência final deve comparar as ligações e as faixas reais com esta revisão.
