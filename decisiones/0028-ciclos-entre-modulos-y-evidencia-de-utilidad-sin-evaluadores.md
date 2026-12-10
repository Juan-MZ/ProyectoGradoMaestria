# ADR-0028. Ciclos entre módulos y evidencia de utilidad sin evaluadores externos

- **Estado:** Aceptada
- **Fecha:** 2026-12-01
- **Relacionadas:** ADR-0024, ADR-0027, ADR-0018

## Contexto

El estudio de caso (ADR-0027) dejó dos cosas abiertas. La herramienta omitió un
ciclo entre dos módulos de un monolito modular, porque cada arista iba de una
implementación a una interfaz y no había ciclo entre paquetes. Y el tercer
componente de la hipótesis (evidencia útil para decidir) seguía «confirmado
parcialmente», a la espera de 5 a 10 evaluadores externos (ADR-0024) que no
estaban disponibles.

## Decisión

1. **Granularidad de módulo en FF2.** Se añade la propiedad opcional
   `modulos=<prefijo>`. Cada subpaquete directo del prefijo es un módulo; FF2
   agrupa el grafo por módulo, aplica Tarjan también a ese grafo y reporta los
   ciclos entre módulos con la evidencia de cada arista (paquetes y referencias
   entre clases). Sin la propiedad, el resultado es idéntico. Batería: 281
   comprobaciones (9 nuevas).
2. **Uso real del reporte.** En el sistema del estudio de caso, el responsable
   técnico decidió con el reporte cómo romper el ciclo (entre invertir la
   dependencia, llevar la alerta a la interfaz o aceptarlo) y eligió invertirla.
   Un asistente de programación implementó la corrección en una rama; las 110
   pruebas del sistema pasaron y una segunda ejecución confirmó que el ciclo
   desapareció (220/224 → 222/224 verificaciones de ciclos).
3. **Historia de los mantenedores como juicio externo.** Las desviaciones que la
   herramienta detectó en Jackson Databind 2.19.0 y Commons Lang 3.21.0 se
   rastrearon hasta sus commits (#1467/PR #4271 y LANG-1452/PR #1584) y se
   comprobó su estado en Jackson 2.23.0, 3.0.0–3.3.0 y Commons Lang 3.22.0
   (SHA-1 verificado).

## Resultado

- Los mantenedores introdujeron ambas desviaciones a propósito, con revisión, y
  las conservan en las versiones más recientes. Su juicio **no confirma** que
  sean deriva; en la discusión de Jackson (52 comentarios, 29 revisiones) nadie
  menciona el acoplamiento nuevo.
- El componente (iii) pasa a «confirmado en un caso real, sin evaluación de
  terceros».

## Alternativas consideradas

- **Simular evaluadores con un modelo de lenguaje:** no es evidencia de
  personas y comprometería todo el componente.
- **Que el autor implemente la corrección:** daría la misma decisión; se
  prefirió declarar que la implementó un asistente, como parte del código del
  sistema.
- **Dejar el componente como estaba:** honesto, pero desaprovecha evidencia
  disponible sin terceros.

## Consecuencias

- La detección por módulo se diseñó después de ver el caso; su único resultado
  favorable es en ese sistema. Se declara como amenaza.
- El usuario del caso de uso es el autor. La evaluación con terceros (ADR-0024)
  sigue siendo trabajo futuro, aunque ya no es la única evidencia del componente.
