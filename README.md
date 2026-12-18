# 🎮 Whack-A-Mole — Juego de reflejos con STM32

Juego electrónico de reflejos inspirado en el clásico arcade. Hecho **bare metal** sobre un **STM32F103RB** (NUCLEO-F103RB), con conectividad **Bluetooth Low Energy** y una app móvil propia.

Trabajo final de **Taller de Sistemas Embebidos (TA134)**, Facultad de Ingeniería de la UBA, primer cuatrimestre de 2026.

▶️ **[Video del sistema funcionando](https://youtu.be/2-QbApDpVpc?feature=shared)** · 📄 **[Memoria técnica completa](MEMORIA.md)**

<p align="center">
  <img src="./tp_embebidos/completo.jpeg" alt="Sistema completo" width="450">
</p>

---

## ✨ Características

- **Objetivos luminosos aleatorios.** El jugador tiene que apagar cada objetivo antes de que venza un timeout que se va acortando.
- **3 niveles de dificultad**, seleccionables desde el menú, desde la app o con el DIP switch.
- **3 modos de operación:** NORMAL (juego), SET_UP (menú) y FALLA (error de hardware).
- **Ranking top 3 persistente** en la flash interna del microcontrolador.
- **App móvil propia** (MIT App Inventor + BLE): recibe el puntaje y cambia la dificultad a distancia.
- **Brillo automático de los LEDs** según la luz ambiente, con LDR + ADC + PWM.
- **Display LCD 1602A** por I2C, con menú navegable usando los mismos botones del juego.
- **Efectos de sonido** con buzzer por PWM.
- **Modo de bajo consumo** (Sleep) en cada vuelta del super-loop.

## 🧱 Arquitectura

```mermaid
flowchart TB
    STM32["NUCLEO-F103RB<br/>STM32F103RB"]
    BTN["4 Botones"] --> STM32
    DIP["DIP Switch x4"] --> STM32
    LDR["Sensor LDR (ADC)"] --> STM32
    STM32 --> LED["4 LEDs (PWM)"]
    STM32 --> BUZ["Buzzer (PWM)"]
    STM32 <-->|I2C| LCD["LCD 1602A"]
    STM32 <-->|UART| BLE["HM-10 BLE"]
    BLE <-.-> APP["App móvil"]
```

- **Super-loop** con tick de 1 ms y **scheduler cooperativo** de 9 tareas no bloqueantes.
- **Máquina de estados** basada en tablas, alimentada por una **cola de eventos** que desacopla entradas y lógica.
- **Firmware modular:** `game.c`, `menu.c`, `fsm.c`, `storage.c`, `lcd.c` (driver HD44780 propio), `bluetooth.c`, `ldr.c`, `low_power.c`, entre otros.
- **Protocolo BLE** de texto simple: `SCORE:<n>` (placa → app) y `DIFF:<0|1|2>` (app → placa).

## 📊 Resultados

| Métrica | Valor |
|---|---|
| Uso de CPU (promedio) | ≈ 10,6 % |
| Flash utilizada | 20,5 KB / 128 KB (16 %) |
| RAM utilizada | 3,0 KB / 20 KB (15 %) |
| Consumo máximo | 46,1 mA |
| Ahorro con modo Sleep | 2,0 – 2,3 mA |

El WCET de cada tarea se midió con `DWT->CYCCNT`. El detalle está en la [memoria técnica](MEMORIA.md).

## 🔧 Hardware

<p align="center">
  <img src="./tp_embebidos/frente.jpeg" alt="Placa de frente" width="300">
  <img src="./tp_embebidos/shield.jpeg" alt="Placa como shield" width="300">
</p>

Placa perforada doble faz, soldada a mano y montada como shield sobre la Nucleo.

| Componente | Conexión |
|---|---|
| 4 LEDs | PWM en TIM1 / TIM2 / TIM4 |
| Buzzer pasivo | PWM en TIM3_CH1 (PA6) |
| LDR | ADC1_IN15 (PC5), por interrupción |
| LCD 1602A + PCF8574 | I2C1 (PB6 / PB7) |
| HM-10 | USART1 (PA9 / PA10), 9600 baud |
| DIP switch x4 | GPIO con pull-up |

<details>
<summary>Ver esquemático</summary>
<img src="./tp_embebidos/circuito_esquematico.png" alt="Esquemático" width="600">
</details>

## 🛠️ Tecnologías

C · STM32CubeIDE / CubeMX · HAL · PWM · ADC · I2C · UART · Bluetooth Low Energy · MIT App Inventor

