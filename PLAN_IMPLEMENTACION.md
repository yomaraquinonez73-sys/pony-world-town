# Plan de implementación — Pony World Town

## 1. Propósito

Organizar el desarrollo de Pony World Town mediante Scrum, convirtiendo la propuesta en entregas incrementales que se puedan validar con usuarios. El producto combinará un mundo social 2D, personalización, agricultura, cocina y comunicación.

## 2. Alcance inicial

El primer lanzamiento será un **MVP (producto mínimo viable)** para móvil y web, con:

- Un escenario 2D explorable y personajes personalizables.
- Chat de texto y presencia básica de otros jugadores.
- Parcelas para sembrar, esperar el crecimiento y cosechar.
- Inventario para guardar y transportar ingredientes.
- Recetas iniciales y una interacción sencilla para preparar alimentos.
- Gestos o animaciones al consumir alimentos.

La comunicación por voz, el multijugador a mayor escala, los mundos adicionales y las funciones sociales avanzadas se tratarán como ampliaciones sujetas a pruebas, presupuesto y revisión de seguridad.

## 3. Tecnologías y criterios de implementación

La guía propone HTML, CSS y JavaScript, una base de datos, comunicación en tiempo real, herramientas 2D y recursos pixel art. El repositorio actual ya está preparado con **Expo, React Native, Expo Router y TypeScript**. Para evitar una migración que no aporta valor al MVP:

| Necesidad de la guía | Aplicación en el proyecto |
|---|---|
| Interfaces con HTML, CSS y JavaScript | Interfaz móvil/web con React Native y Expo; TypeScript sobre JavaScript y estilos de React Native. Si se requiere una versión web independiente, se evaluará HTML/CSS/JS en una fase posterior. |
| Herramientas para un videojuego 2D | Construir primero la vista 2D y sus interacciones con componentes compatibles con Expo; validar una librería o motor 2D antes de adoptarlo. |
| Base de datos | Persistir cuentas, personajes, inventario, cultivos y recetas. Seleccionar el proveedor durante el Sprint 1 considerando autenticación, sincronización y coste. |
| Comunicación en tiempo real | Usar un servicio o servidor con canales en tiempo real para presencia y chat; decidir proveedor y modelo de salas en el Sprint 1. |
| Servidor | Backend/API para autenticación, sincronización y reglas de juego; evitar confiar al cliente la validación de cambios importantes del inventario o cultivos. |
| Recursos pixel art y animaciones | Crear o integrar recursos originales y optimizados para móvil, manteniendo una guía visual consistente. |

Las decisiones de proveedor para base de datos, backend y comunicación deben registrarse como decisiones técnicas antes de implementar funcionalidades dependientes. No se presupone que una tecnología específica de servicios esté incluida en el proyecto actualmente.

## 4. Organización Scrum

- **Duración:** 8 sprints de 2 semanas (16 semanas estimadas).
- **Product Owner:** prioriza el Product Backlog y valida cada incremento.
- **Scrum Master:** facilita ceremonias, seguimiento y eliminación de impedimentos.
- **Equipo de desarrollo:** diseño UX/UI, cliente móvil/web, backend, arte 2D y pruebas. Una persona puede cubrir más de un rol en un equipo pequeño.
- **Sprint Planning:** objetivo del sprint, historias seleccionadas y plan de trabajo.
- **Daily Scrum:** reunión breve diaria para coordinar el trabajo y exponer bloqueos.
- **Sprint Review:** demostración del incremento y recopilación de comentarios.
- **Retrospective:** acuerdos concretos para mejorar el siguiente sprint.

La duración es una estimación inicial; se ajustará según la capacidad real del equipo y los resultados de cada revisión.

## 5. Product Backlog priorizado

| Prioridad | Épica | Resultado esperado |
|---|---|---|
| Must | Base técnica y experiencia de entrada | Navegación, estructura de pantallas, diseño inicial y configuración de calidad. |
| Must | Personaje y mundo | Crear/modificar apariencia y moverse por un escenario 2D. |
| Must | Socialización | Identidad visible, presencia de otros jugadores y chat de texto. |
| Must | Agricultura e inventario | Sembrar, consultar el estado, cosechar y guardar productos. |
| Must | Cocina y consumo | Elaborar recetas válidas, consumir el resultado y reproducir una reacción. |
| Should | Almacenamiento y herramientas | Refrigerador, canastas y estaciones de trabajo con funciones básicas. |
| Could | Comunicación por voz | Conversación por voz en salas con controles de privacidad y permisos. |
| Could | Contenido ampliado | Más escenarios, cultivos, recetas, expresiones y opciones de personalización. |

## 6. Plan de sprints

### Sprint 1 — Descubrimiento y cimientos técnicos

**Objetivo:** acordar el MVP, la arquitectura inicial y los criterios de aceptación.

- Refinar historias, flujos principales y prototipos de baja fidelidad.
- Definir modelo inicial de datos: usuario, personaje, objeto, cultivo, receta y sala.
- Comparar opciones de persistencia, backend y tiempo real; documentar decisiones.
- Configurar estructura de navegación, convenciones, flujo de ramas y estrategia de pruebas.
- Identificar riesgos de privacidad, moderación, accesibilidad y rendimiento.

**Entregable:** backlog priorizado, prototipo validable y decisiones técnicas iniciales.

### Sprint 2 — Navegación y personalización

**Objetivo:** permitir que una persona entre a la aplicación y configure su personaje.

- Crear las pantallas de entrada y navegación principal.
- Diseñar el modelo visual del personaje y opciones iniciales de apariencia.
- Implementar selección y vista previa de colores, accesorios y expresiones.
- Guardar y recuperar la configuración de personaje.

**Entregable:** flujo navegable y personaje básico persistente.

### Sprint 3 — Escenario 2D y movimiento

**Objetivo:** explorar un escenario inicial con controles apropiados para móvil.

- Implementar el mapa inicial con recursos gráficos pixel art.
- Añadir movimiento, límites del escenario e interacciones sencillas con objetos.
- Revisar legibilidad, rendimiento y adaptación a distintos tamaños de pantalla.
- Definir el comportamiento visual cuando no hay conexión, si aplica.

**Entregable:** escenario explorable en dispositivos objetivo.

### Sprint 4 — Presencia social y chat de texto

**Objetivo:** habilitar una primera interacción social entre jugadores.

- Integrar autenticación o identidad de prueba según el alcance acordado.
- Mostrar presencia básica de otros jugadores en una sala.
- Implementar envío y recepción de mensajes de texto en tiempo real.
- Añadir controles de bloqueo, reporte y límites básicos de mensajes.

**Entregable:** sala social de prueba con chat y controles básicos de seguridad.

### Sprint 5 — Agricultura y cosecha

**Objetivo:** completar el ciclo básico de cultivo.

- Crear parcelas e interacción para seleccionar semillas.
- Modelar estados y tiempos del cultivo, con reglas coherentes entre sesiones.
- Permitir cosechar cultivos listos y actualizar el inventario.
- Mostrar estados y confirmaciones de la acción al usuario.

**Entregable:** ciclo sembrar → crecer → cosechar funcional.

### Sprint 6 — Inventario y almacenamiento

**Objetivo:** organizar y transportar los productos recolectados.

- Implementar inventario con cantidades y límites definidos.
- Añadir canasta o bandeja como contenedor de transporte.
- Añadir refrigerador como almacenamiento persistente.
- Evitar duplicación o pérdida de objetos ante reconexiones y acciones repetidas.

**Entregable:** ingredientes visibles y transferibles entre inventario y almacenamiento.

### Sprint 7 — Cocina, recetas y reacciones

**Objetivo:** convertir ingredientes en alimentos y reflejar su consumo en el personaje.

- Crear catálogo inicial de recetas y requisitos de ingredientes.
- Añadir una estación de cocina y preparación de recetas válidas.
- Implementar la creación del alimento y el consumo.
- Reproducir gestos o animaciones para reacciones positivas o negativas.

**Entregable:** ciclo recolectar → cocinar → consumir con reacción visual.

### Sprint 8 — Integración, pruebas y lanzamiento del MVP

**Objetivo:** estabilizar el flujo completo y preparar una versión de evaluación.

- Corregir defectos en los flujos principales y validar persistencia.
- Probar en dispositivos y navegadores incluidos en el alcance.
- Revisar rendimiento, accesibilidad, permisos, privacidad y manejo de errores.
- Preparar instrucciones de prueba, notas de versión y backlog posterior al MVP.
- Demostrar el producto a usuarios y priorizar mejoras según sus comentarios.

**Entregable:** MVP integrado y listo para una prueba piloto controlada.

## 7. Historias de usuario representativas

- Como jugador, quiero personalizar mi personaje para reconocerlo y expresarme en el mundo.
- Como jugador, quiero recorrer un escenario para descubrir espacios e interactuar con ellos.
- Como jugador, quiero conversar por texto con otros jugadores para coordinar actividades.
- Como jugador, quiero sembrar y cosechar productos para obtener ingredientes.
- Como jugador, quiero guardar ingredientes para utilizarlos después.
- Como jugador, quiero preparar recetas con los ingredientes disponibles para crear alimentos.
- Como jugador, quiero que mi personaje reaccione al comer para que la experiencia sea más expresiva.
- Como jugador, quiero bloquear o reportar una interacción para mantener una experiencia segura.

## 8. Criterios de aceptación del MVP

1. El usuario puede crear o modificar un personaje y conservar su configuración al volver a entrar.
2. El usuario puede recorrer el escenario inicial y ver interacciones claramente identificables.
3. El chat permite enviar y recibir texto en la sala acordada, con tratamiento visible de errores de conexión.
4. El usuario puede sembrar, consultar el estado y cosechar al menos un tipo de cultivo.
5. Los productos cosechados aparecen en el inventario y no se duplican al actualizar o reconectar.
6. Una receta se prepara solo si están disponibles los ingredientes requeridos.
7. El consumo del alimento activa al menos una reacción visual del personaje.
8. Las funciones sociales ofrecen controles básicos para bloquear o reportar.
9. Los flujos principales se prueban en las plataformas y dispositivos definidos para el MVP.

## 9. Definition of Done

Una historia se considera terminada cuando:

- Cumple sus criterios de aceptación y se integra con el resto del flujo.
- Tiene revisión de código y pruebas apropiadas para la lógica añadida.
- No introduce errores conocidos que bloqueen los flujos del MVP.
- Maneja estados de carga, error y ausencia de conexión cuando corresponda.
- Se verifica en al menos una plataforma objetivo y se documentan limitaciones relevantes.
- El Product Owner acepta el resultado en la Sprint Review.

## 10. Seguimiento y riesgos

**Indicadores:** historias aceptadas frente a planificadas por sprint, defectos abiertos/cerrados, resultados de pruebas de usuario y estabilidad de las acciones sincronizadas.

| Riesgo | Mitigación |
|---|---|
| Alcance demasiado amplio para el primer lanzamiento | Priorizar el MVP y posponer voz y contenido ampliado hasta validar el producto. |
| Conflictos de datos en agricultura o inventario | Validar cambios en el backend y probar reconexión, reintentos y acciones repetidas. |
| Latencia o desconexiones en funciones sociales | Probar condiciones de red y mostrar estados de conexión y error comprensibles. |
| Uso indebido del chat o voz | Diseñar controles de privacidad, bloqueo y reporte antes de abrir pruebas sociales. |
| Rendimiento limitado por recursos gráficos | Optimizar imágenes y animaciones y medir en dispositivos de capacidad baja. |
| Incertidumbre sobre servicios y costes | Comparar proveedores en el Sprint 1 y registrar límites y costes antes de comprometer la arquitectura. |

## 11. Trabajo posterior al MVP

Tras la prueba piloto, priorizar con evidencia de uso: comunicación por voz con permisos y controles adecuados, nuevos cultivos y recetas, más escenarios, espacios personalizables, actividades comunitarias y mejoras de accesibilidad. La inclusión de cada función dependerá de la retroalimentación, viabilidad técnica y recursos disponibles.
