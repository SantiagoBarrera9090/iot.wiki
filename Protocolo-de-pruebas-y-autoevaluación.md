# Protocolo de pruebas y autoevaluación

> **Secciones 3 y 4 de la Wiki · Validación.**
> Documento base que cubre el indicador **1.2 (Validación)**: confronta cada requisito/restricción del reto con un resultado esperado y deja columna para el resultado observado en la simulación.

---

## 1. Entorno de prueba

- **Plataforma:** Wokwi (ESP32 DevKit C V4), monitor serie a 115200 baud.
- **Variables manipulables en vivo:** distancia del HC-SR04 (nivel), temperatura/humedad del DHT22, presión del BMP180, lux del LDR y posición del potenciómetro (caudal).
- **Criterio de aceptación:** el estado (VERDE/AMARILLO/ROJO), la alarma física y el LCD responden de forma coherente con la lógica de fusión, y el log CSV registra todas las variables.

---

## 2. Casos de prueba

| # | Entrada (cómo se provoca en Wokwi) | Requisito / restricción validada | Resultado esperado | Observado | OK |
| --- | --- | --- | --- | --- | :---: |
| **CP1** | Nivel ~60%, clima templado, humedad media | Estado base | Estado VERDE, LED verde, buzzer apagado |  | ☐ |
| **CP2** | Bajar nivel a 30% (distancia ↑) | Alerta por nivel | Estado AMARILLO, LED amarillo |  | ☐ |
| **CP3** | Bajar nivel < 20% | Nivel crítico | Estado ROJO, LED rojo + buzzer intermitente |  | ☐ |
| **CP4** | Subir temperatura, bajar humedad, subir lux | Medición meteorológica + evaporación | Sube índice de evaporación y de riesgo (pantalla 3) |  | ☐ |
| **CP5** | Provocar descenso rápido de nivel con evaporación alta | Lógica de fusión (descenso anómalo bajo calor) | Estado ROJO por regla de fusión aunque nivel > 20% |  | ☐ |
| **CP6** | Presionar botón "Silenciar" en estado ROJO | Reconocimiento del operador | El buzzer se calla; LED rojo permanece |  | ☐ |
| **CP7** | Tras silenciar, subir nivel y volver a bajarlo < 20% | Reactivación por nuevo evento | El buzzer vuelve a sonar (nuevo evento crítico) |  | ☐ |
| **CP8** | Observar el monitor serie | Registro histórico local | Fila CSV por muestra con las 10 variables + estado |  | ☐ |
| **CP9** | Revisar el código y el diagrama | Sin redes de comunicación | No se usa Wi-Fi/BT/LoRa/GSM; alerta 100% in situ |  | ☐ |
| **CP10** | Presión atmosférica con el slider del BMP180 | Variable meteorológica presión | El valor de presión (hPa) cambia en la pantalla 2 |  | ☐ |

> **Nota:** Diligencia las columnas **Observado** y **OK** durante la sustentación y adjunta capturas del LCD y del monitor serie en `docs/pruebas/`.

---

## 3. Evidencia sugerida

- Captura del LCD en cada uno de los tres estados.
- Captura del monitor serie con varias filas CSV (se puede pegar en una tabla o graficar).
- Un GIF/clip corto de la transición VERDE → AMARILLO → ROJO (útil también para el video).

---

## 4. Autoevaluación del protocolo de pruebas

### Qué cubre bien

- Verifica los tres estados y las dos vías de disparo del ROJO (nivel crítico y fusión).
- Confirma explícitamente la restricción de "sin redes" (CP9).
- Comprueba la trazabilidad local con el log CSV (CP8), clave al no haber conectividad.

### Limitaciones y validez

- Es validación en simulación: no captura ruido eléctrico, deriva de sensores ni condiciones ambientales reales.
- Caudal (potenciómetro) y radiación (LDR) son *proxies* de prototipado; en campo se usarían un sensor de flujo (YF-S201) y un piranómetro.
- El índice de evaporación es una fusión ponderada; su calibración frente a Penman-Monteith es trabajo futuro.
- No se prueban falsos positivos de larga duración; se recomienda añadir histéresis en los umbrales para evitar oscilaciones de estado.

### Conclusión

La solución cumple los requisitos mínimos y las restricciones del reto a nivel de simulación; las limitaciones anteriores se documentan como trabajo futuro y no comprometen la demostración del prototipo funcional.