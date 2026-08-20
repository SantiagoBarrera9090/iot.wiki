Sistema IoT de bajo costo que monitorea el nivel de agua y variables meteorológicas en puntos críticos de la Sabana Centro (Cundinamarca), y emite alertas tempranas **100% in situ** (sin redes de comunicación) ante riesgo de desabastecimiento o sequía.

## Problema

En 2026 el Gobierno confirmó el inicio del fenómeno de El Niño, y la CAR identificó veinte municipios de Cundinamarca en riesgo extremo de desabastecimiento de agua. Muchos puntos críticos son rurales, con poca o nula conectividad, por lo que las redes institucionales no pueden ver lo que ocurre minuto a minuto. Las comunidades necesitan una herramienta local que cruce nivel de agua y clima en tiempo real.

## Solución

Nodo basado en **ESP32** que mide nivel (ultrasónico), caudal, temperatura, humedad, presión y radiación solar; calcula un índice de evaporación y una tasa de descenso; y fusiona todas las señales en un índice de riesgo único. La alerta es completamente local — LED tipo semáforo, buzzer y LCD — con botón de reconocimiento, sin Wi-Fi/Bluetooth/LoRa/GSM. Cada lectura se registra en CSV en el dispositivo.

## Estructura del repositorio

| Carpeta / archivo | Contenido |
|---|---|
| [`RUBRICA-checklist.md`](./RUBRICA-checklist.md) | Autoevaluación: mapa de cada indicador de la rúbrica contra su evidencia en el repo |
| [`docs/diseno-uml-esquematico.md`](./docs/diseno-uml-esquematico.md) | Criterios de diseño, estándares, diagrama de bloques, UML y esquemático de interconexión |
| [`docs/protocolo-pruebas.md`](./docs/protocolo-pruebas.md) | Entorno y casos de prueba, evidencia sugerida y autoevaluación del protocolo |
| [`docs/referencias-IEEE.md`](./docs/referencias-IEEE.md) | Referencias bibliográficas en formato IEEE |
| [`negocio/modelo-de-negocio.md`](./negocio/modelo-de-negocio.md) | Lean Canvas, BOM del prototipo y análisis de viabilidad |
| [`comunicacion/pitch-3min-EN.md`](./comunicacion/pitch-3min-EN.md) | Guion del pitch de 3 minutos (inglés) y preparación de preguntas del jurado |
| [`gestion/acta-reunion-y-coevaluacion.md`](./gestion/acta-reunion-y-coevaluacion.md) | Plantilla y actas de reunión, y coevaluación de pares |
| `wokwi/` | Simulación funcional (`diagram.json` y firmware) |
