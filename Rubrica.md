# Autoevaluación contra la rúbrica — Challenge #1

Cruce de cada indicador de la rúbrica con dónde lo cubrimos y el nivel objetivo.

## Modelo de calificación

- **Niveles por indicador:** Novato 0.2 · Aprendiz 0.5 · Bueno 0.8 · Experto 1.0 (equivalen a 1.0 / 2.5 / 4.0 / 5.0 en escala 0–5).
- **Pesos por competencia:** Diseño 60% · Comunicación 30% · Autoaprendizaje 10%.
- **Nota final** ≈ Σ (peso · nivel_competencia) · 5. Todo en "Bueno" → 4.0; todo "Experto" → 5.0.
- ⚠️ **Regla crítica:** si no hay entregable para un indicador, ese indicador vale **CERO**. Por eso cada fila de abajo tiene un archivo asociado.

## Competencia 1 — Diseño Ingenieril (60%)

| Indicador | Qué exige el nivel Bueno/Experto | Dónde lo cubrimos | Estado |
|---|---|---|---|
| **1.1 Diseño** | Criterios de diseño, diagrama de bloques HW/SW, UML de la solución y de cada módulo, esquemático de interconexión, viabilidad y modelo de negocio; aplica estándares de ingeniería y restricciones. | `docs/diseno-uml-esquematico.md`, `README.md`, `negocio/modelo-de-negocio.md` | ✅ Listo para "Bueno"; añadir detalle → "Experto" |
| **1.2 Validación** | Prototipo/simulación donde el hardware conecta con la lógica de software; transiciones de todas las etapas; partes vitales del ecosistema IoT funcionan; sensores/actuadores de prototipado. | `wokwi/` (sim funcional) + `docs/protocolo-pruebas.md` | ✅ Simulación validada + protocolo con casos |

## Competencia 2 — Comunicación (30%)

| Indicador | Qué exige el nivel Bueno/Experto | Dónde lo cubrimos | Estado |
|---|---|---|---|
| **2.1 Oral** | Presentación clara con ayudas audiovisuales; responde todas las preguntas del jurado; segunda lengua (inglés). | `comunicacion/pitch-3min-EN.md` | ✅ Guion + slides + Q&A (falta ensayar) |
| **2.2 Escrita** | Documento en Wiki, coherente y completo; tablas/figuras armónicas; referencias IEEE, en su mayoría de los últimos 5 años; sin errores ortográficos. | `portafolio/estructura-repo-y-wiki.md` + `docs/referencias-IEEE.md` | ⚠️ Montar la Wiki y añadir 2–3 papers recientes |

## Competencia 3 — Autoaprendizaje (10%)

| Indicador | Qué exige el nivel Bueno/Experto | Dónde lo cubrimos | Estado |
|---|---|---|---|
| **3.1 Apropiar conocimiento IoT** | Apropia nuevo conocimiento (conceptos IoT) para resolver el problema. | `docs/diseno-uml-esquematico.md` (marco IoT) + sección de uso de IA | ✅ |
| **3.2 Rol en el equipo** | Contribuye a su rol empleando un acta de reunión y evaluación. | `gestion/acta-reunion-y-coevaluacion.md` + `gestion/roles-y-tablero.md` | ✅ Acta + coevaluación (llenar cada sesión) |

## Acciones para subir de "Bueno" (0.8) a "Experto" (1.0)

1. **Diseño:** añadir ideas poco comunes/innovadoras (p. ej. autoconsumo solar, histéresis en las alertas para evitar falsos positivos, calibración del índice de evaporación) y acabado profesional del prototipo.
2. **Validación:** mostrar con soltura las transiciones verde→amarillo→rojo y el log CSV en vivo.
3. **Oral:** equilibrio entre lenguaje técnico y común; captar y mantener la atención; responder todas las preguntas con seguridad.
4. **Escrita:** narrativa interesante, sin errores ortográficos, figuras estéticas y referencias IEEE recientes.
5. **Equipo:** acta de reunión y coevaluación diligenciadas en cada sesión (evidencia objetiva).

## Riesgos de "cero" a evitar

- Falta de UML o de modelo de negocio → cae el indicador 1.1.
- Sin acta de reunión/evaluación → cae el indicador 3.2.
- Wiki incompleta o sin referencias IEEE 