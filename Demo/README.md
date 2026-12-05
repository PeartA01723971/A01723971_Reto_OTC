# Plataforma web y asistente de IA

**Link:** https://otc-app-equipo3.netlify.app

Es una copia de la plataforma de Recursos Humanos de OT Consulting con un módulo de inteligencia de negocios que construimos como equipo. El código está en un repositorio privado del equipo, porque los datos incluyen sueldos.

## Vistas

| Vista | Para qué sirve |
| --- | --- |
| Panorama | Quién tiene proyecto y quién no, cuánto cuesta al mes la gente sin proyecto y quién se libera en 30, 60 o 90 días |
| Disponibilidad | Buscar colaboradores por departamento, rol, habilidad, nivel y costo por hora |
| Habilidades y brechas | Cuántas personas hay por nivel en cada habilidad y cuáles habilidades son escasas |
| Armar equipo | Simulador: se piden habilidades y horas, y propone el Equipo A y el Equipo B con su costo |
| Proyectos y activos | Proyectos con alertas, asignaciones por fecha de fin y equipos de cómputo por recuperar |

## Asistente de equipos

Se le escribe en lenguaje natural, por ejemplo "necesito un equipo con finanzas en Oracle para tres meses, máximo 400 pesos la hora", y propone dos opciones:

- **Equipo A · Ideal:** el mayor nivel en las habilidades pedidas, aunque las personas ya tengan proyecto.
- **Equipo B · Mejor disponible:** el mejor equipo solo con personas sin proyecto. Si sale igual al A, se vuelve el **Económico**, el más barato que también cubre todo.

El modelo de IA (Gemini) solo interpreta la petición y decide qué consultar. Las personas, niveles y costos salen de los datos limpios, con los mismos cálculos del simulador, así que no inventa nada.

Mi parte en el demo fue su construcción y el asistente de IA.

Capturas de la plataforma: [Evidencia_Final/capturas](../Evidencia_Final/capturas).
