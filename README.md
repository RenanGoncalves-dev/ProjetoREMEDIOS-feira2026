# A.M.P.A.R.O. (Assistente Modular para Administração Regular e Offline)

[![Instituição](https://img.shields.io/badge/Instituição-IFES%20Campus%20de%20Alegre-2E7D32?style=flat-square)](https://alegre.ifes.edu.br/)
[![Núcleo](https://img.shields.io/badge/Foco-Acessibilidade%20e%20NAPNE-1565C0?style=flat-square)](#contexto-institucional-e-autoria)
[![Hardware](https://img.shields.io/badge/Hardware-ESP32%20%7C%20XIAO%20ESP32--C3-E65100?style=flat-square)](#hardware-e-pinagem)
[![Mobile](https://img.shields.io/badge/App-Android%20(Capacitor%20%2B%20BLE)-00838F?style=flat-square)](#aplicativo-mobile-amparo-caixa)
[![Status](https://img.shields.io/badge/Status-Protótipo%20TCC-amber?style=flat-square)](#limitações-conhecidas-e-trabalhos-futuros)

Dispensador automatizado de medicamentos com aplicativo Android complementar, desenvolvido como Trabalho de Conclusão de Curso (TCC) no Instituto Federal do Espírito Santo (IFES), em parceria com o Núcleo de Atendimento às Pessoas com Necessidades Específicas (NAPNE).

O sistema funciona localmente, sem depender de roteadores Wi-Fi ou servidores na nuvem. A caixa se comunica diretamente com o celular via Bluetooth Low Energy (BLE) e aciona uma pulseira de alerta sensorial por rádio ESP-NOW.

> **Aviso:** Este é um protótipo experimental de pesquisa aplicada. O equipamento não deve ser utilizado para administração clínica real sem validação médica, mecânica, eletrônica e de segurança.

---

## Objetivo do projeto

Dispensadores comerciais costumam exigir configuração em redes Wi-Fi domésticas e aplicativos dependentes de internet. Isso dificulta o uso por idosos, pessoas com deficiência (PCD) e cuidadores, além de atrapalhar o transporte do aparelho em viagens.

Para contornar esses problemas, toda a contagem de tempo e o acionamento mecânico rodam localmente no ESP32, mantendo os horários ativos mesmo se a internet da casa cair. O gerenciamento é feito pelo aplicativo Android (`AMPARO_Caixa.apk`), onde o usuário cadastra doses únicas ou recorrentes, acompanha o estoque de comprimidos e dispara doses manualmente via BLE.

Ao conectar o aplicativo à caixa, o horário atual do smartphone é enviado para ajustar o relógio interno do microcontrolador e corrigir eventuais desvios (*drift*). Os dados de estoque ficam salvos na memória Flash (NVS) do ESP32 para resistir a desligamentos, e o firmware já inclui suporte via ESP-NOW para vibrar e emitir som em uma pulseira no momento em que a dose é liberada.

---

## Arquitetura de comunicação

```text
 ┌─────────────────────────┐          Bluetooth BLE           ┌──────────────────────────┐
 │    APLICATIVO MOBILE    │ ◄──────────────────────────────► │     CAIXA DISPENSADORA   │
 │  AMPARO Caixa (Android) │   Nordic UART Service (GATT)     │      ESP32 DevKit V1     │
 │  • Sincroniza relógio   │   • Envia comandos e hora (RX)   │  • Motor de Passo 28BYJ  │
 │  • Agenda horários      │   • Recebe JSON em tempo real    │  • Visor OLED SSD1306    │
 │  • Controla estoque     │                                  │  • Memória Flash (NVS)   │
 │  • Disparo manual       │                                  └────────────┬─────────────┘
 └─────────────────────────┘                                               │
                                                                 Protocolo │ ESP-NOW
                                                                (Canal Fixo│Offline)
                                                                           ▼
                                                              ┌──────────────────────────┐
                                                              │   PULSEIRA DE SUPORTE    │
                                                              │   Seeed XIAO ESP32-C3    │
                                                              │  • Alerta sonoro/vibrac. │
                                                              │    para suporte PCD      │
                                                              └──────────────────────────┘
```

---

## Aplicativo mobile (`AMPARO Caixa`)

O instalador Android ([`app_mobile/AMPARO_Caixa.apk`](./app_mobile/AMPARO_Caixa.apk)) combina uma interface web leve com acesso nativo à pilha Bluetooth do sistema operacional.

### Stack tecnológica

| Camada | Tecnologia | Função no sistema |
| :--- | :--- | :--- |
| Container nativo | Capacitor 6 (`@capacitor/core`, `@capacitor/android`) | Empacota a interface web em um aplicativo Android (`.apk`), gerencia permissões (`AndroidManifest.xml`) e faz a ponte entre JavaScript e Kotlin. |
| Plugin Bluetooth | `@capacitor-community/bluetooth-le` | Acessa as APIs `BluetoothAdapter`, `BluetoothLeScanner` e `BluetoothGatt` do Android, com *fallback* para a Web Bluetooth API em navegadores. |
| Protocolo de rádio | BLE GATT (Nordic UART Service) | Emula comunicação serial sobre BLE (`Service: 6e400001-...`) e divide pacotes maiores em blocos (*chunks*) de 20 bytes para compatibilidade de MTU. |
| Frontend | JavaScript ES6+ modular (IIFE / MVC) | Separado em três módulos (`bluetooth.js`, `ui.js` e `app.js`) sem frameworks externos, reduzindo o consumo de RAM e o tempo de abertura do app. |
| Interface e acessibilidade | HTML5 semântico e CSS3 | Tema claro/escuro automático, alto contraste, atributos ARIA e áreas de toque com no mínimo `48px` para facilitar o uso por pessoas com baixa visão ou restrição motora. |
| Build e CI/CD | Gradle 8, JDK 17 e GitHub Actions | Workflow em [`.github/workflows/build-apk.yml`](./.github/workflows/build-apk.yml) que sincroniza os arquivos web e gera o `.apk` automaticamente a cada *push*. |

### Organização dos arquivos (`app_mobile/`)

```text
app_mobile/
├── www/                        # Interface e lógica do aplicativo
│   ├── index.html              # Estrutura HTML5 com marcação ARIA
│   ├── css/
│   │   └── styles.css          # Variáveis de tema (Light/Dark) e layout responsivo
│   ├── js/
│   │   ├── bluetooth.js        # Conexão BLE em 4 etapas, leitura/escrita GATT e buffers
│   │   ├── ui.js               # Atualização de tela, barra de estoque, temas e notificações
│   │   └── app.js              # Regras de negócio, envio de hora e cálculo de agendamentos
│   └── vendor/
│       ├── capacitor.js        # Bridge nativa do Capacitor
│       └── ble-plugin.js       # Cliente do plugin BLE
├── android/                    # Projeto nativo Android (Gradle e Manifest)
├── capacitor.config.json       # Configuração do pacote (com.amparo.caixa)
├── package.json                # Dependências Node/Capacitor e scripts de compilação
├── README_APK.md               # Referência rápida de uso e comandos BLE
└── AMPARO_Caixa.apk            # Binário Android compilado
```

### Fluxo de conexão BLE (`bluetooth.js`)

Ao tocar em **Conectar Caixa**, o módulo `AmparoBluetooth` tenta estabelecer a comunicação em quatro etapas consecutivas para evitar que o usuário precise navegar pelas configurações do Android:

1. Verifica se o sistema já mantém uma sessão GATT aberta com a `AMPARO_Caixa` via `getConnectedDevices`.
2. Consulta os dispositivos pareados no Android (`getBondedDevices`) e conecta diretamente pelo endereço MAC caso a caixa já tenha sido pareada antes.
3. Executa uma varredura rápida de 3,5 segundos (`requestLEScan`) filtrando pelo nome `AMPARO_Caixa` ou pelo UUID do serviço NUS e conecta assim que localiza o equipamento.
4. Abre a janela seletora nativa do Android (`requestDevice`) caso haja mais de uma caixa compatível ao alcance.

### Protocolo de comandos (App ↔ ESP32)

O aplicativo envia comandos em texto terminados por `\n` na característica **RX** (`6e400002-b5a3-f393-e0a9-e50e24dcca9e`) e recebe respostas em **JSON** pela característica **TX** (`6e400003-b5a3-f393-e0a9-e50e24dcca9e`). Os mesmos comandos também funcionam via Monitor Serial USB (115200 baud) durante testes de bancada.

| Ação | Comando (`RX`) | Exemplo | Retorno da caixa (`TX`) |
| :--- | :--- | :--- | :--- |
| Sincronizar estado | `STATUS` | `STATUS` | JSON com estoque, relógio atual e agendamentos |
| Ajustar relógio | `HORA:<timestamp>` | `HORA:1796810400` | Atualiza o relógio interno e retorna o JSON de status |
| Dispensar dose | `DISPENSAR` | `DISPENSAR` | `{"evento":"DISPENSADO","ok":true}` seguido do status |
| Definir estoque | `ESTOQUE:<total>:<ocup>` | `ESTOQUE:7:5` | Salva os valores na Flash NVS e retorna o status |
| Agendar horário | `AGENDAR:<delay>:<rep>:<desc>` | `AGENDAR:28800:28800:A cada 8 horas` | `{"evento":"AGENDADO","ok":true}` seguido do status |
| Remover slot | `REMOVER:<id>` | `REMOVER:0` | Desativa o agendamento `id` e retorna o status |
| Limpar agenda | `LIMPAR` | `LIMPAR` | Apaga todos os agendamentos e retorna o status |

---

## Hardware e pinagem

### Componentes utilizados

| Componente | Papel no sistema | Quantidade |
| :--- | :--- | :---: |
| ESP32 DevKit V1 | Controlador principal da caixa (BLE GATT, controle do motor, NVS e relógio) | 1 |
| Display OLED 0.96" I2C (SSD1306) | Mostra status da conexão Bluetooth, estoque disponível e contagem regressiva | 1 |
| Motor de passo 28BYJ-48 + driver ULN2003 | Gira o carrossel interno para liberar os comprimidos | 1 |
| Seeed Studio XIAO ESP32-C3 *(em integração)* | Controlador compacto da pulseira de alerta | 1 |
| Estrutura impressa em 3D | Carrossel de compartimentos e carcaça da caixa e da pulseira | 1 |

### Mapa de ligações (ESP32 DevKit V1)

| Pino ESP32 | Pino do periférico | Função |
| :---: | :--- | :--- |
| `GPIO 5` | ULN2003 `IN1` | Bobina 1 do motor de passo |
| `GPIO 18` | ULN2003 `IN2` | Bobina 2 do motor de passo |
| `GPIO 19` | ULN2003 `IN3` | Bobina 3 do motor de passo |
| `GPIO 21` | ULN2003 `IN4` | Bobina 4 do motor de passo |
| `GPIO 14` | OLED `SDA` | Dados I2C do visor |
| `GPIO 27` | OLED `SCL` | Clock I2C do visor (endereço `0x3C`) |

---

## Firmware do ESP32 (PlatformIO)

O código embarcado em C++ ([`src/Caixa/main.cpp`](./src/Caixa/main.cpp)) está configurado no [`platformio.ini`](./platformio.ini) com dois ambientes separados: `[env:caixa]` e `[env:pulseira]`.

As bibliotecas nativas do core Arduino-ESP32 utilizadas são `BLEDevice.h`, `BLEServer.h` e `BLE2902.h` para o servidor BLE UART, `Preferences.h` para gravação na memória NVS e `esp_now.h` para comunicação ponto a ponto com a pulseira. Como dependências externas gerenciadas pelo PlatformIO, o projeto utiliza `arduino-libraries/Stepper@^1.1.3`, `adafruit/Adafruit GFX Library@^1.11.9` e `adafruit/Adafruit SSD1306@^2.5.9`.

No topo de [`src/Caixa/main.cpp`](./src/Caixa/main.cpp), duas macros permitem alternar modos de operação durante o desenvolvimento:

* `#define USAR_BLUETOOTH_CLASSICO 0` mantém `0` para BLE ou `1` para Bluetooth Clássico SPP (`BluetoothSerial.h`).
* `#define ATIVAR_PULSEIRA 0` mantém `0` durante testes isolados da caixa; ao mudar para `1`, habilita os envios via ESP-NOW na função `notificarPulseira()`.

---

## Como clonar, compilar e executar

### 1. Clonar o repositório
```bash
git clone [https://github.com/RenanGoncalves-dev/ProjetoREMEDIOS-feira2026.git](https://github.com/RenanGoncalves-dev/ProjetoREMEDIOS-feira2026.git)
cd ProjetoREMEDIOS-feira2026
```

### 2. Gravar o firmware na caixa (ESP32)
Com o VS Code e a extensão **PlatformIO** instalados:

```bash
# Compilar o firmware da caixa
pio run -e caixa

# Gravar na placa ESP32 via USB
pio run -e caixa --target upload

# Abrir o Monitor Serial (115200 baud)
pio device monitor
```

### 3. Gerar novas versões do aplicativo (`.apk`)

Após alterar arquivos dentro de `app_mobile/www/` (`index.html`, `css/styles.css`, `js/ui.js`, `js/bluetooth.js` ou `js/app.js`), escolha uma das opções abaixo no terminal PowerShell.

#### Opção A: Script automatizado (recomendado)
Na raiz do projeto, rode o script [`compilar_apk.ps1`](./compilar_apk.ps1):

```powershell
.\compilar_apk.ps1
```
O script sincroniza os arquivos com o Capacitor, envia o commit para o GitHub, aguarda o término do build na nuvem e baixa o novo `app_mobile/AMPARO_Caixa.apk`.

#### Opção B: Fluxo manual via GitHub Actions (sem Android Studio)
```powershell
# 1. Sincroniza os arquivos web com o projeto nativo Android
cd app_mobile
npx cap sync android
cd ..

# 2. Envia as alterações para disparar a compilação na nuvem
git pull --rebase origin main
git add .
git commit -m "Atualiza versao do aplicativo AMPARO"
git push origin main

# 3. Aguarde cerca de 75 segundos pelo build e baixe o APK atualizado
git pull origin main
```

#### Opção C: Compilação local (JDK 17 + Android SDK)
Caso o ambiente local já possua Java JDK 17 e Android SDK configurados:

```powershell
cd app_mobile
npx cap sync android
cd android
.\gradlew.bat assembleDebug
Copy-Item -Force "app\build\outputs\apk\debug\app-debug.apk" "..\AMPARO_Caixa.apk"
cd ..\..
```
Também é possível rodar `npm run build:local` diretamente dentro da pasta `app_mobile/`.

---

## Estrutura do repositório

```text
ProjetoREMEDIOS-feira2026/
├── .github/
│   └── workflows/
│       └── build-apk.yml          # Pipeline CI/CD para gerar o APK no GitHub Actions
├── app_mobile/                    # Aplicativo Android (Capacitor + BLE)
│   ├── www/                       # Código-fonte web (HTML5, CSS3, JS ES6+)
│   ├── android/                   # Projeto nativo Android (Gradle)
│   ├── README_APK.md              # Documentação de uso e protocolo BLE
│   └── AMPARO_Caixa.apk           # Instalador Android compilado
├── backups/
│   └── Caixa_main_wifi_backup.cpp # Primeira versão do firmware (baseada em WebServer Wi-Fi)
├── src/
│   ├── Caixa/
│   │   └── main.cpp               # Firmware da caixa (BLE + OLED + NVS + motor)
│   └── Pulseira/
│       └── main.cpp               # Firmware da pulseira (XIAO ESP32-C3 + ESP-NOW)
├── compilar_apk.ps1               # Script de automação para build e download do APK
├── platformio.ini                 # Configuração dos ambientes [env:caixa] e [env:pulseira]
└── README.md                      # Documentação principal do projeto
```

---

## Limitações conhecidas e trabalhos futuros

Durante o desenvolvimento deste protótipo, quatro pontos foram mapeados para evolução após a entrega do TCC:

* Como o relógio do ESP32 depende da sincronização feita pelo celular via BLE, uma queda de energia seguida de religamento sem reconexão imediata com o app faz a placa perder a hora exata. A solução prevista é adicionar um módulo RTC DS3231 com bateria moeda no mesmo barramento I2C do visor OLED.
* O motor 28BYJ-48 opera em malha aberta e não verifica se o comprimido realmente caiu. Em versões futuras, pretende-se incluir um sensor de efeito Hall para calibração inicial do carrossel (*homing*) e um sensor infravermelho no duto de saída para confirmar a dispensação.
* O serviço GATT atual não exige pareamento com senha para facilitar os testes de bancada. Para uso doméstico seguro, será necessário habilitar *BLE Bonding* com chave PIN.
* Manter o rádio Wi-Fi/ESP-NOW ligado continuamente no XIAO ESP32-C3 reduz a autonomia de baterias pequenas na pulseira. O próximo passo é migrar o firmware da pulseira para ciclos de *Deep Sleep* sincronizados ou notificações BLE de baixo consumo.

---

## Contexto institucional e autoria

* **Projeto:** A.M.P.A.R.O. (Assistente Modular para Administração Regular e Offline)
* **Repositório:** [github.com/RenanGoncalves-dev/ProjetoREMEDIOS-feira2026](https://github.com/RenanGoncalves-dev/ProjetoREMEDIOS-feira2026)
* **Instituição:** Instituto Federal do Espírito Santo (IFES), Campus de Alegre
* **Núcleo de apoio:** NAPNE (Núcleo de Atendimento às Pessoas com Necessidades Específicas)
* **Autor:** Renan Bernardo Gonçalves (hardware, firmware embarcado, aplicativo mobile e integração mecânica/eletrônica)
* **Orientador:** Prof. Carlos Alexandre Siqueira da Silva (IFES)
