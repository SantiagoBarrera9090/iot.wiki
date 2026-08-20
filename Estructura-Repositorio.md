# Diseño, UML y esquemático de interconexión

> **Sección 2 de la Wiki · Solución propuesta.**
> Documento base que cubre el indicador **1.1 (Diseño)** de la rúbrica: criterios de diseño, estándares de ingeniería, arquitectura, UML y esquemático de interconexión.

---

## 1. Criterios de diseño establecidos

| Criterio | Decisión de diseño |
| --- | --- |
| **Bajo costo** | Componentes de prototipado rápido (ESP32 + sensores comunes). |
| **Alerta in situ sin redes** | Notificación local: LED (semáforo), buzzer y LCD; sin Wi-Fi/BT/LoRa/GSM. |
| **Fusión multi-señal** | Un índice de riesgo pondera nivel, evaporación y tasa de descenso. |
| **Modularidad** | Software separado en módulos (sensado, procesamiento, actuación, display, log). |
| **Escalabilidad** | Nodo replicable en varios puntos críticos de la Sabana Centro. |
| **Robustez** | Lecturas periódicas no bloqueantes; botón de reconocimiento; reactivación ante nuevo evento crítico. |
| **Autonomía (despliegue real)** | Preparado para alimentación con panel solar + batería. |

---

## 2. Estándares de ingeniería aplicados

- **Modelo de referencia IoT ITU-T Y.2060** (capas: dispositivo, red, servicio, aplicación) — aquí la "red" se sustituye por **notificación local** por diseño.
- **Notación UML (ISO/IEC 19501)** para casos de uso, actividad y módulos.
- **Bus I²C (NXP UM10204)** para LCD y BMP180; **UART** para consola/log.
- **Unidades SI** en todas las variables; **CSV** para el registro local.
- **FAO-56 (Penman-Monteith)** como referencia teórica de evapotranspiración (aquí se usa un *proxy*).

---

## 3. Diagrama de bloques (hardware + software)

```mermaid
flowchart LR
  subgraph HW_Sensado["Hardware - Sensado"]
    S1["HC-SR04 (nivel)"]
    S2["Potenciometro (caudal)"]
    S3["DHT22 (temp/humedad)"]
    S4["BMP180 (presion)"]
    S5["LDR (radiacion)"]
  end
  subgraph MCU["ESP32 - Software"]
    P1["Modulo Sensado"]
    P2["Modulo Procesamiento: evaporacion + tasa + FUSION"]
    P3["Modulo Actuacion (alarma)"]
    P4["Modulo Display"]
    P5["Modulo Log"]
  end
  subgraph HW_Salida["Hardware - Salida in situ"]
    O1["LED verde/amarillo/rojo"]
    O2["Buzzer"]
    O3["LCD 16x2"]
  end
  S1 --> P1
  S2 --> P1
  S3 --> P1
  S4 --> P1
  S5 --> P1
  P1 --> P2
  P2 --> P3 --> O1
  P3 --> O2
  P2 --> P4 --> O3
  P2 --> P5
  B["Boton silenciar"] --> P3
```

---

## 4. UML

### 4.1 Casos de uso

```mermaid
flowchart LR
  Op(["Operador / Autoridad local"])
  Amb(["Entorno (agua + clima)"])
  U1["Monitorear variables en tiempo real"]
  U2["Evaluar riesgo por fusion de senales"]
  U3["Emitir alerta in situ (LED+buzzer+LCD)"]
  U4["Silenciar/reconocer alarma"]
  U5["Registrar historico (CSV)"]
  Amb --> U1
  U1 --> U2 --> U3
  Op --> U4
  U2 --> U5
  Op --> U1
```

### 4.2 Diagrama de actividad — lógica de fusión

```mermaid
flowchart TD
  A["Leer sensores"] --> B["Calcular evaporacion y tasa de descenso"]
  B --> C["Calcular indice de riesgo (0-100)"]
  C --> D{"nivel < 20%?"}
  D -- Si --> R["Estado = ROJO"]
  D -- No --> E{"riesgo >= 60?"}
  E -- Si --> R
  E -- No --> F{"descenso rapido Y evaporacion alta?"}
  F -- Si --> R
  F -- No --> G{"nivel < 40% o riesgo >= 35?"}
  G -- Si --> Y["Estado = AMARILLO"]
  G -- No --> V["Estado = VERDE"]
  R --> H["LED rojo + buzzer intermitente"]
  Y --> I["LED amarillo"]
  V --> J["LED verde"]
  H --> K["Actualizar LCD + log"]
  I --> K
  J --> K
  K --> A
```

### 4.3 Diagrama de módulos (clases)

```mermaid
classDiagram
  class Sensado {
    +leerDistanciaCM() float
    +leerSensores() void
    -nivelPct
    -caudalLmin
    -tempC
    -humPct
    -presHpa
    -irradWm2
  }
  class Procesamiento {
    +calcularDerivadas() void
    +fusionar() void
    -evapIndex
    -tasaDescenso
    -riesgo
    -estado
  }
  class Actuacion {
    +actualizarAlarma() void
    -alarmaSilenciada
  }
  class Display {
    +actualizarPantalla() void
    -pantalla
  }
  class Registro {
    +logSerial() void
  }
  Sensado --> Procesamiento : datos crudos
  Procesamiento --> Actuacion : estado
  Procesamiento --> Display : variables + estado
  Procesamiento --> Registro : fila CSV
```

---

## 5. Esquemático de interconexión (net list)

### Alimentación

| Red | Origen ESP32 | Componentes |
| --- | --- | --- |
| 3.3 V | `3V3` | DHT22, BMP180, LDR, Potenciómetro |
| 5 V | `5V` | HC-SR04, LCD I²C |
| GND | `GND.1/2/3` | Todos los módulos (común) |

### Señales

| Señal | Pin ESP32 | Destino |
| --- | --- | --- |
| TRIG / ECHO | `GPIO5` / `GPIO18` | HC-SR04 |
| DATA 1-wire | `GPIO15` | DHT22 |
| I²C SDA / SCL | `GPIO21` / `GPIO22` | LCD (0x27) + BMP180 (0x77) |
| ADC radiación | `GPIO34` | LDR AO |
| ADC caudal | `GPIO35` | Potenciómetro SIG |
| Salidas LED | `GPIO25` / `26` / `27` | Verde / Amarillo / Rojo (con R 220 Ω) |
| Buzzer | `GPIO13` | Buzzer (+) |
| Botón | `GPIO14` | Pulsador a GND (INPUT_PULLUP) |

> **Nota — esquemático "vivo":** El diagrama verificado vive en `wokwi/diagram.json`. Para mostrarlo en la Wiki, exporta una captura desde Wokwi (menú del proyecto → *screenshot*) y colócala en `docs/esquematicos/`.
>
> La Wiki es un repositorio separado del código, por lo que una ruta relativa `docs/...` no resuelve desde aquí. Sube la imagen a la Wiki o enlázala con la URL *raw* del repositorio principal, por ejemplo:
>
> ```markdown
> ![Esquemático de interconexión](https://raw.githubusercontent.com/<usuario>/<repo>/main/docs/esquematicos/esquematico.png)
> ```

---

## 6. Viabilidad (resumen)

**Técnica:** todos los componentes existen como piezas de prototipado y la simulación funciona (ver `docs/protocolo-pruebas.md`). Detalle económico y operativo en `negocio/modelo-de-negocio.md`.