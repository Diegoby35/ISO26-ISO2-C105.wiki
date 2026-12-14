# 🧪 Parte Testing

Segunda parte de las prácticas y segundo ejercicio teórico (enunciado [T2_ESP_2026-27v1.1.pdf](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/blob/main/docs/T2_ESP_2026-27v1.1.pdf)). Cada problema tiene su propio repositorio Maven y su propia wiki.

## Repositorios

| Problema | Repositorio | Wiki |
|---|---|---|
| 1 · Aparcamiento (ET.02.02) | [ISO2-2026-GrupoC05-Testing-P1](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1) | [Wiki P1](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/wiki) |
| 2 · Tipo de beca (ET.02.03) | [ISO2-2026-GrupoC05-Testing-P2](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2) | [Wiki P2](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/wiki) |
| 3 · Riego en invernaderos (ET.02.04) | [ISO2-2026-GrupoC05-Testing-P3](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3) | [Wiki P3](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki) |

## Parejas

| Pareja | Componentes |
|---|---|
| Pareja 1 | Óscar y Carla |
| Pareja 2 | Pablo Menchén y Pablo Santillana |
| Pareja 3 | Diego y Ángel |

## Reparto por parejas (Tabla 1 del enunciado)

| Problema | Paso 1 · Implementación | Paso 2 · Casos de prueba (teoría) | Paso 3 · JUnit + Surefire + JaCoCo |
|---|---|---|---|
| 1 | Pareja 1 — Óscar y Carla | Pareja 2 — Pablo Santillana y Pablo Menchén | Pareja 3 — Diego y Ángel |
| 2 | Pareja 2 — Pablo Menchén y Pablo Santillana | Pareja 3 — Diego y Ángel | Pareja 1 — Óscar y Carla |
| 3 | Pareja 3 — Diego y Ángel | Pareja 1 — Óscar y Carla | Pareja 2 — Pablo Menchén y Pablo Santillana |

## Estado de cada problema

| Problema | Paso 1 · Implementación | Paso 2 · PDF de casos de prueba | Paso 3 · Informe de pruebas |
|---|---|---|---|
| 1 | ✅ `main` ([v1.0.1](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/releases/tag/v1.0.1)) | ✅ [ISO2-2026-GrupoC05-Testing-P1.pdf](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/blob/develop/docs/ISO2-2026-GrupoC05-Testing-P1.pdf) | ✅ [Informes de pruebas P1](https://github.com/oscarpl06/ISO2-2026-GrupoC05-Testing-P1/wiki/Informes-de-pruebas) (128 pruebas, 100 % de cobertura) |
| 2 | ✅ `main` ([v1.0.1](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/releases/tag/v1.0.1)) | ✅ [ISO2-2026-GrupoC05-Testing-P2.pdf](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/wiki/ISO2-2026-GrupoC05-Testing-P2.pdf) | ✅ [Informes de pruebas P2](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/wiki/Informes-de-pruebas) (203 pruebas, 100 % de cobertura; rama `hotfix/paso3-pruebas`, PR [#4](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/pull/4) a `main` y [#5](https://github.com/pablosky40/ISO2-2026-GrupoC05-Testing-P2/pull/5) a `develop`, fusionados) |
| 3 | ✅ `main` ([v1.0.1](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/releases/tag/v1.0.1)) | ✅ [ISO2-2026-GrupoC05-Testing-P3.pdf](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/ISO2-2026-GrupoC05-Testing-P3.pdf) | ✅ [Informes de pruebas P3](https://github.com/Angel35-2006/ISO2-2026-GrupoC05-Testing-P3/wiki/Informes-de-pruebas) (240 pruebas, 95,28 % de líneas) |

En cada repositorio el código está en `develop`, las versiones publicadas en `main` y las pruebas del paso 3 en una rama `hotfix/…` que se integra en `main` y en `develop` mediante pull request.
