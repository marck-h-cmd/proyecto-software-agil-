# Manifiesto Ágil

## 1. Los 4 valores del Manifiesto Ágil

1. **Individuos e interacciones** sobre procesos y herramientas.
   La comunicación directa y la colaboración del equipo importan más que seguir rígidamente un proceso o depender de una herramienta específica.

2. **Software funcionando** sobre documentación exhaustiva.
   Se prioriza entregar un producto que funcione y aporte valor real, por encima de generar documentación extensa que no se usa.

3. **Colaboración con el cliente** sobre negociación contractual.
   Se busca trabajar de la mano con el cliente durante todo el proyecto, en lugar de limitarse a cumplir cláusulas fijadas en un contrato inicial.

4. **Respuesta ante el cambio** sobre seguimiento de un plan.
   Se valora la capacidad de adaptarse a nuevos requisitos, incluso en etapas avanzadas, en lugar de aferrarse a un plan que ya no responde a la realidad del proyecto.

---

## 2. Los 12 principios del Manifiesto Ágil

1. Nuestra mayor prioridad es satisfacer al cliente mediante la entrega temprana y continua de software con valor.
2. Aceptamos que los requisitos cambien, incluso en etapas tardías del desarrollo. Los procesos ágiles aprovechan el cambio para dar ventaja competitiva al cliente.
3. Entregamos software funcional frecuentemente, en periodos cortos (semanas en vez de meses).
4. Los responsables del negocio y los desarrolladores trabajamos juntos de forma cotidiana durante todo el proyecto.
5. Los proyectos se desarrollan en torno a individuos motivados, a quienes se les debe dar la confianza y el entorno necesarios.
6. El método más eficiente y efectivo de comunicar información es la conversación cara a cara.
7. El software funcionando es la principal medida de progreso.
8. Los procesos ágiles promueven un desarrollo sostenible, manteniendo un ritmo constante de forma indefinida.
9. La atención continua a la excelencia técnica y al buen diseño mejora la agilidad.
10. La simplicidad —el arte de maximizar la cantidad de trabajo no realizado— es esencial.
11. Las mejores arquitecturas, requisitos y diseños surgen de equipos autoorganizados.
12. A intervalos regulares, el equipo reflexiona sobre cómo ser más efectivo y ajusta su comportamiento en consecuencia.

*Fuente: [Manifiesto Ágil — agilemanifesto.org](https://agilemanifesto.org/iso/es/manifesto.html)*

---

## 3. Aplicación de 3 principios al proyecto de comercio electrónico

**Contexto del proyecto:** plataforma de e-commerce en evolución constante, con arquitectura Next.js (frontend) → FastAPI (backend) → PostgreSQL (base de datos).

### Principio 2 — Aceptar cambios en los requisitos
El e-commerce está en evolución continua (nuevos métodos de pago, promociones, cambios en catálogo). Al usar una arquitectura desacoplada (frontend/backend/BD separados), el equipo puede modificar el frontend en Next.js o agregar nuevos endpoints en FastAPI sin necesidad de rediseñar todo el sistema, aceptando cambios de negocio sin fricción.

### Principio 3 — Entrega frecuente de software funcional
En vez de esperar a tener toda la plataforma terminada, se entregan incrementos funcionales cada 1–2 semanas (por ejemplo: primero el catálogo, luego el carrito de compras, luego pagos). Esto permite validar con usuarios reales y ajustar el rumbo antes de invertir más esfuerzo en funcionalidades que podrían no ser prioritarias.

### Principio 11 — Equipos autoorganizados
El equipo de desarrollo decide internamente cómo dividir el trabajo entre backend (FastAPI), frontend (Next.js) y base de datos (PostgreSQL), sin que un plan rígido imponga desde el inicio quién hace qué. Esto favorece que las decisiones de arquitectura (por ejemplo, cómo estructurar la API o el modelo de datos) surjan de la experiencia colectiva del equipo, mejorando la calidad de las soluciones.

---

## 4. Reflexión final

El Manifiesto Ágil resulta especialmente relevante en un proyecto como este, donde los requisitos del comercio electrónico cambian constantemente por factores del mercado, la competencia y el comportamiento del usuario. Una metodología tradicional, con fases cerradas y documentación exhaustiva desde el inicio, dificultaría responder rápido a estos cambios. El enfoque ágil, en cambio, permite entregar valor de forma incremental y ajustar el producto sobre la marcha, sin perder de vista la calidad técnica ni la organización del equipo.
