# human-readable-reports

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **Español** | [Português](README.pt-BR.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

**Tu agente de código escribe informes técnicamente correctos e ilegibles.** Muros de jerga, listas de `file:line`, viñetas telegráficas, términos inventados. El equipo deja de leer. Esta skill lo arregla: contenido profundo, lectura fácil.

---

## El problema (no son imaginaciones tuyas)

La "verborrea de la IA" y el "AI slop" ya son quejas habituales: los LLM están entrenados para dar respuestas largas, exhaustivas y llenas de matices, así que sus informes salen por defecto con una forma que solo le gustaría al otro agente del autor. Cuando el documento no se puede leer, **la persona se convierte en el cuello de botella.**

## El arreglo, de un vistazo

> **Antes** — lo que escribe un agente por defecto:
> ```
> parseInput() es O(n²) por el escaneo anidado (utils.js:88);
> la latencia crece de forma cuadrática con el tamaño de la lista → tirones en la UI a escala.
> ```
>
> **Después** — el mismo hallazgo, con esta skill:
> > **El procesado de la entrada se vuelve lento a medida que crece la lista.**
> > Vuelve a recorrer la lista entera por cada elemento, así que con una lista
> > larga la pantalla da tirones.
> > *(ubicación en el código en las notas de abajo)*

Los mismos hechos. Solo uno de los dos lo leerá tu equipo de verdad.

Para ver un informe completo escrito de las dos maneras, con la regla detrás de cada cambio, mira
[`examples/`](./examples/): el informe de un test de CI inestable, antes y después (en inglés).

## Las 14 reglas

1. **Primero el lector** — decide quién lee antes de escribir; por defecto, un desarrollador junior que no estaba allí.
2. **Primero la idea** — cada sección empieza con la conclusión en una frase sencilla.
3. **Lo concreto antes que lo abstracto** — una imagen sencilla para un concepto nuevo; la secuencia real de hechos para una causa o un cambio.
4. **Frases completas**, no fragmentos — viñetas para elementos paralelos, frases para causa y efecto.
5. **Explica la jerga o quítala** — nada de fórmulas sin explicar ni de términos inventados.
6. **La evidencia, al final** — nada de `file:line` en el texto; va en notas al final.
7. **Las celdas de una tabla se leen como frases**, no como código.
8. **Quita la paja** — sin carraspeos, sin salvedades innecesarias, sin relleno.
9. **Revelación progresiva** — esconde la profundidad en secciones desplegables.
10. **Tono: de compañero, no de clase magistral.**
11. **Los números van con la evidencia** — nada sin medir, ninguna afirmación más fuerte que los datos.
12. **Higiene de documentos compartidos** — sin adornos ni emojis; sigue el formato de la versión anterior.
13. **Artículos y charlas** pueden abrir con una escena, pero nunca inventar la experiencia del autor.
14. **Los documentos de referencia solo cuentan el diseño final** — sin números de ticket, referencias cruzadas ni historial de cambios; eso va en el mensaje del commit.

Las reglas completas, la checklist y el límite de "cuándo NO usarla" están en [`SKILL.md`](./SKILL.md) (en inglés).

> Este README sigue sus propias reglas. Esa es la demo.

## Cuándo NO usarla

¿Escribes una **especificación o un plan que un agente ejecuta paso a paso**? Entonces la precisión
gana a la sencillez: deja en el texto los `file:line` exactos, las firmas y el código. Esta skill es
para el informe *que lee una persona*.

## Contribuir

Issues y PRs son bienvenidos, sobre todo mejores ejemplos de antes/después y reglas que detecten
fallos que aquí no se cubren.

## Apoyo

Si esta skill te ahorra tiempo, puedes [invitarme a un café](https://ko-fi.com/riversound): ayuda a que el proyecto siga avanzando. ¡Gracias!

## Licencia

MIT — ver [`LICENSE`](./LICENSE).
