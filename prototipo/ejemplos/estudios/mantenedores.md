# Lo que hicieron los mantenedores con la deriva detectada

Contraste de las dos desviaciones que aparecieron después de la versión de
referencia en el estudio de evolución (`evolucion.md`) con la historia de sus
repositorios. Consulta del 2026-12-01.

## Versiones analizadas

Descargadas de Maven Central, con el SHA-1 verificado, y analizadas con los
catálogos de `ejemplos/sistemas/` sin cambios. Para Jackson 3 se usó el mismo
catálogo con la raíz `tools.jackson.databind`.

| Artefacto | Versión | Paquetes | CR | Capas | Ciclo mayor | Concentración |
| --- | --- | --- | --- | --- | --- | --- |
| jackson-databind | 2.23.0 | 23 | 57,38 % | 4 | 19 paq. | introspect, ser, deser |
| jackson-databind | 3.0.0 | 36 | 57,89 % | 4 | 33 paq. | ser, deser, deser.jdk |
| jackson-databind | 3.1.0 | 36 | 57,89 % | 4 | 33 paq. | ser, deser, deser.jdk |
| jackson-databind | 3.2.0 | 36 | 57,89 % | 4 | 33 paq. | ser, deser, deser.jdk |
| jackson-databind | 3.3.0 | 36 | 58,95 % | 4 | 32 paq. | ser, deser, deser.jdk |
| commons-lang3 | 3.22.0 | 18 | 79,41 % | — | 6 paq. | builder |

## Origen de cada desviación

**Jackson Databind 2.19.0, `introspect → deser.impl`.**
`POJOPropertiesCollector._addCreatorParams` llama a
`UnwrappedPropertyHandler.creatorParamName`. Entró con el commit `502fe888d`,
«Implemented #1467: Support for @JsonUnwrapped in @JsonCreators (#4271)». El
issue #1467 se abrió el 2016-12-02 y el PR #4271 lo integró el mantenedor
principal el 2024-11-13. La discusión tiene 24 comentarios en el PR, 28
comentarios de revisión y 29 revisiones, y ninguno menciona la nueva dependencia
entre la introspección y la deserialización. La dependencia sigue en 2.23.0 y
en toda la rama 3 (3.0.0 a 3.3.0).

**Commons Lang 3.21.0, `builder → mutable`.**
`RecursiveToStringStyle` pasa a usar `lang3.mutable`. Entró con el commit
`1418a770b`, «[LANG-1452] RecursiveToStringStyle and
MultilineRecursiveToStringStyle shouldn't recurse into a java.math.BigDecimal
(#1584)», creado e integrado por un mantenedor del proyecto el 2026-01-25.
Sigue en 3.22.0.

## Lectura

Las dos desviaciones se introdujeron a propósito, con revisión, y se conservan.
El juicio de los mantenedores no las confirma como deriva: las aceptaron como
costo de una funcionalidad o de una corrección. El reporte sí llevó en minutos
del hallazgo al método, al commit y a la discusión, y mostró una consecuencia
estructural que la revisión no trató.

## Cómo reproducirlo

```bash
# commits que introdujeron cada dependencia (clon parcial)
git clone --filter=blob:none --no-checkout https://github.com/FasterXML/jackson-databind.git
git -C jackson-databind log -S UnwrappedPropertyHandler jackson-databind-2.18.0..jackson-databind-2.19.0 \
    -- src/main/java/com/fasterxml/jackson/databind/introspect/POJOPropertiesCollector.java
git clone --filter=blob:none --no-checkout https://github.com/apache/commons-lang.git
git -C commons-lang log -S mutable rel/commons-lang-3.20.0..rel/commons-lang-3.21.0 \
    -- src/main/java/org/apache/commons/lang3/builder/RecursiveToStringStyle.java
```
