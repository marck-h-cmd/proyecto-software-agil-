# Cuadro comparativo — Metodologías tradicionales vs. ágiles (Scrum)

| Criterio | Metodologías tradicionales (Cascada) | Metodologías ágiles (Scrum) |
|---|---|---|
| Enfoque | Predictivo y secuencial, basado en planificación detallada previa | Iterativo e incremental, organizado en Sprints de duración fija (2–4 semanas) |
| Manejo de requisitos | Se fijan al inicio; los cambios son costosos y poco frecuentes | Se gestionan en el Product Backlog, priorizado y refinado constantemente por el Product Owner |
| Ciclo de vida | Fases secuenciales: análisis, diseño, implementación, pruebas, despliegue | Eventos repetidos por Sprint: Sprint Planning, Daily Scrum, Sprint Review y Retrospectiva |
| Entrega | Una entrega final al cierre del proyecto | Incremento de producto funcional al final de cada Sprint |
| Documentación | Exhaustiva y formal, elaborada antes de construir | Suficiente y necesaria; se prioriza el software funcionando sobre la documentación |
| Rol del cliente | Participa principalmente al inicio (requisitos) y al final (aceptación) | El Product Owner representa al cliente y participa activamente en cada Sprint Review |
| Roles del equipo | Jefe de proyecto y equipo estructurado jerárquicamente | Product Owner, Scrum Master y Equipo de Desarrollo autoorganizado |
| Ventajas | Buen control de alcance, costo y cronograma cuando los requisitos son estables | Alta capacidad de adaptación, entrega temprana de valor, retroalimentación continua del cliente |
| Desventajas | Rígida ante cambios; riesgos se detectan tarde | Requiere alta disciplina del equipo y disponibilidad constante del Product Owner; menor previsibilidad del alcance total |

## Análisis y justificación metodológica de los 3 proyectos

### Caso 1 — Sistema de inventarios estable
**Metodología recomendada:** Cascada (tradicional)

Los requisitos de un sistema de inventarios estable ya operativo suelen estar bien definidos: reglas de negocio conocidas, procesos de entrada/salida de stock consolidados y bajo nivel de incertidumbre. En este contexto, un enfoque secuencial permite planificar alcance, costo y cronograma con precisión, y la documentación exhaustiva facilita el mantenimiento a largo plazo por distintos equipos.

### Caso 2 — Plataforma de comercio electrónico en evolución
**Metodología recomendada:** Ágil (Scrum)

Una plataforma e-commerce en evolución compite en un mercado cambiante: nuevas funcionalidades, cambios en la experiencia de usuario y ajustes según el comportamiento del cliente son constantes. Scrum es especialmente adecuado porque organiza el trabajo en Sprints cortos con entregas de incremento funcional, lo que permite validar rápidamente con usuarios reales. El Product Backlog se puede reordenar en cada Sprint Planning según cambios de mercado sin detener el desarrollo, y el Sprint Review ofrece un espacio formal para recibir retroalimentación directa del cliente/Product Owner e incorporarla en el siguiente ciclo, reduciendo el riesgo de construir funcionalidades innecesarias.

### Caso 3 — Software médico regulado
**Metodología recomendada:** Híbrida, con fuerte componente tradicional

El software médico está sujeto a normativas y estándares de calidad (trazabilidad, validación, documentación de evidencia) que exigen procesos formales y verificables, similares a Cascada. Sin embargo, puede incorporarse iteración interna (por ejemplo, ciclos cortos de desarrollo y verificación) siempre que cada incremento pase por las validaciones regulatorias exigidas antes de avanzar, combinando control normativo con flexibilidad técnica limitada.

## Integración tecnológica

- **Estructura de carpetas:** `backend/` (FastAPI), `frontend/` (Next.js), `docs/` (documentación).
- **Esquema preliminar:** Cliente Next.js → API FastAPI → Base de Datos PostgreSQL.
- **Por qué se beneficia de un enfoque ágil:** la arquitectura desacoplada (frontend/backend/API) permite que cada componente evolucione y se despliegue de forma independiente en ciclos cortos, algo que un enfoque predictivo con entregas únicas no aprovecharía; además, el feedback de usuarios sobre la interfaz (frontend) y el rendimiento de la API pueden retroalimentar el desarrollo en paralelo, típico de equipos Scrum multidisciplinarios organizados en Sprints.

## Preguntas de análisis

**1. ¿Por qué las metodologías tradicionales tienen dificultades en proyectos de innovación?**
Porque parten de la premisa de que los requisitos son conocidos y estables desde el inicio, lo cual rara vez ocurre en proyectos de innovación. Al fijar el alcance y la planificación de forma temprana, cualquier cambio o hallazgo posterior (por ejemplo, un ajuste de mercado o una funcionalidad no prevista) resulta costoso de incorporar, ya que implica retroceder en fases que se consideraban cerradas. Además, al no haber entregas parciales tempranas, los errores de enfoque solo se detectan al final, cuando ya se invirtió gran parte del presupuesto y tiempo.

**2. ¿Cuál de los 4 valores del Manifiesto consideras más difícil de aplicar y por qué?**
"Colaboración con el cliente sobre negociación contractual" suele ser el más difícil de aplicar en la práctica. Muchas organizaciones y clientes están acostumbrados a esquemas contractuales donde el alcance, costo y plazo se cierran desde el inicio, y modificar esa cultura requiere confianza mutua y disposición del cliente a participar activamente durante todo el proyecto (no solo al firmar el contrato). Sin ese compromiso continuo del cliente, el valor pierde sentido práctico, aunque el equipo de desarrollo sea ágil internamente.

**3. ¿Significa ser ágil que se prescinde totalmente de la documentación? Argumenta.**
No. El Manifiesto Ágil no elimina la documentación, sino que prioriza el software funcionando sobre documentación exhaustiva que no aporta valor directo. En la práctica, equipos ágiles como los que usan Scrum sí documentan lo esencial: historias de usuario, criterios de aceptación, decisiones de arquitectura y documentación técnica necesaria para el mantenimiento. La diferencia está en generar solo la documentación que realmente se usará y mantenerla actualizada de forma incremental, en lugar de producir documentos extensos por cumplimiento formal antes de construir el producto.

**4. ¿En qué escenario seguirías eligiendo una metodología tradicional?**
En proyectos con requisitos estables, bien conocidos y con bajo margen de cambio, como sistemas internos de gestión ya maduros, proyectos de infraestructura con especificaciones técnicas fijas, o contextos regulados donde la normativa exige documentación y validación formal antes de avanzar de fase (como en el caso del software médico analizado). En estos escenarios, la previsibilidad de alcance, costo y cronograma que ofrece un enfoque tradicional resulta más valiosa que la flexibilidad de un enfoque ágil.

