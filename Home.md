# ISO2-2026-GrupoC05-Testing-P1 — Aparcamiento

Problema 1 (ET.02.02): calcular el coste de una estancia en un aparcamiento a partir de la fecha/hora de entrada y la de salida.

| Regla | Detalle |
|-------|---------|
| Minutos gratis | Los 30 primeros minutos de la estancia son gratis |
| Precio | 0,05 € por minuto a partir del minuto 31 |
| Tope | Como máximo 20 € por cada bloque de 24 horas contado desde la entrada |
| Errores | Fecha nula → `FechaNulaException`; salida anterior a la entrada → `SalidaAnteriorAEntradaException` |

El resto de decisiones (minutos completos, tope por bloques de 24 h, `BigDecimal`…) están en la sección «Decisiones» del [README](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1#readme).

## Reparto (Tabla 1 del enunciado)

| Paso | Qué | Pareja |
|------|-----|--------|
| 1 | Implementación del programa | Pareja 1 — Óscar y Carla |
| 2 | Diseño de los casos de prueba (ejercicio teórico) | Pareja 2 — Pablo Menchén y Pablo Santillana |
| 3 | Pruebas JUnit + Surefire + JaCoCo (rama `hotfix`) | Pareja 3 — Diego y Ángel |

## Estado de la entrega

| Paso | Entregable | Estado |
|------|------------|--------|
| 1 | Código Maven en `develop` → `main` (PR [#2](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/pull/2) y [#3](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/pull/3)) | ✅ Hecho |
| 2 | [`ISO2-2026-GrupoC05-Testing-P1.pdf`](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/blob/develop/docs/ISO2-2026-GrupoC05-Testing-P1.pdf) (PR [#5](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/pull/5)) | ✅ Hecho |
| 3 | Rama `hotfix/paso3-pruebas`: 128 pruebas, 0 fallos, 100 % de cobertura ([Informes de pruebas](Informes-de-pruebas)). PR a `main` [#6](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/pull/6) y a `develop` [#7](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/pull/7) | ✅ Hecho (PR pendientes de fusionar) |

## Enlaces

- [README](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1#readme): compilación, ejecución, clase y método que hay que probar, y decisiones de diseño.
- [Enunciado (PDF)](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/blob/main/docs/Enunciado_T2_ESP_2026-27v1.1.pdf)
- [Diseño de los casos de prueba (paso 2, PDF)](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/blob/develop/docs/ISO2-2026-GrupoC05-Testing-P1.pdf)
- [Informes de pruebas (paso 3)](Informes-de-pruebas)
- Wiki del repositorio principal del equipo: [Parte Testing](https://github.com/Diegoby35/ISO26-ISO2-C105/wiki/Parte-Testing)

## Ramas y versiones

- `main`: versiones publicadas. Versión 1.0.0 (PR #3). Con el hotfix del paso 3 pasa a **1.0.1** (el `pom.xml` de `main` todavía dice `0.1.0-SNAPSHOT`; el hotfix lo corrige).
- `develop`: integración del código.
- `feature/…`: cada cambio entra en `develop` mediante pull request.
- `hotfix/paso3-pruebas`: pruebas del paso 3. Sale de `main` y se integra en `main` y en `develop` (git flow).

## Qué hay que probar

`es.uclm.iso2.aparcamiento.dominio.CalculadoraTarifaAparcamiento#calcularCoste(LocalDateTime entrada, LocalDateTime salida)` y el constructor de `es.uclm.iso2.aparcamiento.dominio.Ticket`.

## Diseño de los casos de prueba (paso 2)

Documento: [ISO2-2026-GrupoC05-Testing-P1.pdf](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/blob/develop/docs/ISO2-2026-GrupoC05-Testing-P1.pdf) (Pablo Menchén y Pablo Santillana).

Contenido: pseudocódigo, unidades de prueba, variables, valores de prueba (clases de equivalencia, valores límite y conjetura de errores), número máximo de casos, Each Use, pairwise, cobertura de decisiones, MC/DC y comentario de resultados.

## Implementación de las pruebas (paso 3)

Diego y Ángel programaron **todos** los conjuntos del paso 2 (Each Use, pairwise, decisiones y MC/DC) y las pruebas de la consola: **128 pruebas, 0 fallos, 100 % de cobertura de líneas y ramas** (mínimo exigido: 80 %). Detalle en [Informes de pruebas](Informes-de-pruebas).
