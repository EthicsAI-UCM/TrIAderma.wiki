## Sprint 1
 
**Objetivo:** definir el equipo y las características del proyecto (idea, alcance, uso de la IA, modelos y datos, actores, paradigma actual, riesgos y organización).
**Entrega:** Memoria del Sprint 1, 27 de septiembre de 2026.
 
| ID | Tarea | Historias | Estado |
|---|---|---|---|
| S1-01 | Describir al equipo (roles, puntos fuertes y débiles) | — | Hecho |
| S1-02 | Redactar el *oneliner* y el alcance del problema (triaje dermatológico en España, extensible a otras especialidades y regiones) | — | Hecho |
| S1-03 | Definir el uso de la IA: análisis de fotos e historial, gravedad, evolución, reordenación de la lista de espera, consultas virtuales | US-03, US-04, US-05, US-06, US-13 | Hecho |
| S1-04 | Definir modelos y datos: *deterioration index*, YOLO, series temporales, convenio con hospitales públicos | US-03, US-06, US-14 | Hecho |
| S1-05 | Identificar los cuatro actores (proveedor, servicio de salud, colectivo médico, pacientes) y elegir el rol de proveedor tecnológico | US-17 | Hecho |
| S1-06 | Analizar proyectos similares (Epic Deterioration Index, Legit.Health) | — | Hecho |
| S1-07 | Definir la diferenciación e innovación: automatización total del triaje y predicción de la evolución | US-03, US-06 | Hecho |
| S1-08 | Identificar riesgos éticos y regulatorios (DI privativo, TRIPOD, EU AI Act) | US-17 | Hecho |
| S1-09 | Definir la organización: canal de comunicación (Discord y reuniones presenciales), cómo abordar la falta de un «oeste» (rasgo creativo) y *team building* | — | Hecho |
| S1-10 | Recopilar la bibliografía | — | Hecho |
 
---
 
## Sprint 2
 
**Objetivo:** refinar la especificación a partir de las críticas y plantear nuevos puntos de mejora. Creación del mockup y discusión de aspectos como la la personalización o la robustez

**Entrega:** Memoria del Sprint 2, 11 de octubre de 2026.
 
| ID | Tarea | Historias | Estado |
|---|---|---|---|
| S2-01 | Redefinir TrIAderma como herramienta de soporte al triaje en hospitales públicos | — | Hecho |
| S2-02 | Definir la procedencia e integridad de los datos (colaboración con hospitales, EEDS) | US-14 | Hecho |
| S2-03 | Analizar los sesgos de piel (fototipos V y VI de Fitzpatrick, infrarrepresentación en datos) | US-15 | Hecho |
| S2-04 | Analizar los problemas legales: Oficina de IA europea, protección de datos con *edge computing*, reparto de responsabilidad técnica y médica | US-16, US-18 | Hecho |
| S2-05 | Crear el mockup de la app móvil con ayuda de Gemini | US-01, US-02, US-07, US-08, US-09, US-10, US-12 | Hecho |
| S2-06 | Mockup: vista de paciente (casos activos, nueva cita, fotos de evolución, gestión de citas) | US-01, US-02, US-07, US-08, US-09 | Hecho |
| S2-07 | Mockup: vista del médico de cabecera (casos entrantes con prioridad y gravedad, vista previa de la lista de espera, ajuste de orden) | US-04, US-10, US-11 | Hecho |
| S2-08 | Mockup: vista del dermatólogo (citas y pacientes asignados, evolución del tratamiento) | US-12 | Hecho |
| S2-09 | Diseñar el diagrama de funcionamiento (paciente → triaje IA → médico de cabecera → derivación → dermatólogo) | US-01, US-03, US-04, US-11 | Hecho |
| S2-10 | Definir personalización y accesibilidad: modo guiado y diseño accesible | US-19, US-20 | Hecho |
| S2-11 | Evaluar la robustez: identificar 10 casos de fallo y planificar soluciones | US-21 | Hecho |
| S2-12 | Analizar riesgos reales (AUROC de 0,685 del Deterioration Index), beneficiados y perjudicados | US-15, US-19 | Hecho |
| S2-13 | Preparar imágenes, figuras y bibliografía de la memoria | — | Hecho |
 
---

## Sprint 3
**Objetivo:** abordar los sesgos en dermatología (datos, accesibilidad, métricas, usuarios y riesgos).

**Entrega:** Memoria del Sprint 3, 25 de octubre de 2026.

ID | Tarea | Responsable | Historias | Estado
-- | -- | -- | -- | --
S3-01 | Analizar sesgos en los datos de entrenamiento: ~78 % de los datos de hombres blancos de mediana edad, piel infantil y patologías raras no contempladas, data augmentation que hereda el sesgo | Daniel | US-14, US-15 | Hecho
S3-02 | Compromiso de equidad étnica: evitar datos sintéticos básicos, integrar datasets reales y diversos (EHDS e IIS) y auditorías clínicas independientes del tono de piel | Daniel | US-14, US-15 | Hecho
S3-03 | Compromiso de representación de género: reequilibrar muestras 50/50 y etiquetar variables anatómicas | Daniel | US-14, US-15 | Hecho
S3-04 | Analizar la brecha de uso en ancianos y discapacidad (p. ej. daltonismo) | Álvaro | US-19, US-20 | Hecho
S3-05 | Compromiso de inclusión de tercera edad: Modo Guiado (voz, UI simplificada) y convivencia con la atención presencial | Álvaro | US-19 | Hecho
S3-06 | Compromiso de protección infantil: gestión tutelada con cuentas de tutores legales y ponderación diagnóstica adaptada a la piel pediátrica | Álvaro | US-18 | Hecho
S3-07 | Compromiso de objetividad y accesibilidad universal: neutralidad clínica y cumplimiento de WCAG | Álvaro | US-20 | Hecho
S3-08 | Definir las métricas de equidad: Demographic Parity y Equalized Odds (TPR y FPR) | Carlos | US-15, US-17 | Hecho
S3-09 | Fijar los criterios mínimos para producción: precisión clínica, resistencia a fallos visuales y triaje ágil (vía rápida oncológica) | Carlos | US-15, US-21 | Hecho
S3-10 | Redactar las fórmulas del anexo (ecuaciones 1 y 2) | Carlos | US-15 | Hecho
S3-11 | Elaborar el mapa de usuarios y poder: médico de cabecera, dermatólogo, paciente digital, colectivos vulnerables y hospital | Zhixian | US-10, US-11, US-12, US-18 | Hecho
S3-12 | Analizar la plausibilidad técnica del proyecto | Marco | — | Hecho
S3-13 | Definir las líneas rojas: sin imágenes forzadas, sin diagnóstico médico, menores solo con supervisión, sin cesión de datos a terceros | Marco | US-02, US-16, US-18 | Hecho
S3-14 | Definir el protocolo de emergencias: detención ante fallos de seguridad, filtraciones o caídas drásticas de aciertos, con aviso a usuarios y hospitales | Marco | US-17, US-21 | Hecho
S3-15 | Definir la rendición de cuentas: reclamaciones con respuesta inicial en 7 días, cita presencial o comité médico y posibles compensaciones | Marco | US-18 | Hecho
S3-16 | Elaborar la tabla de riesgos (7 riesgos con gravedad, probabilidad, prevención y contingencia) | Marco | US-15, US-16, US-20, US-21 | Hecho
