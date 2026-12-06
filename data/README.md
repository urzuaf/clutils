# `data/` — Fuente Única de Verdad (SSOT)

Esta carpeta contiene todos los valores canónicos, catálogos normativos y constantes compartidas por las implementaciones de `clutils` (**Go**, **TypeScript** y **C#**).

El mapa completo de qué archivo de cada lenguaje replica cada valor está en [`index.json`](./index.json).

## Reglas obligatorias

1. **`data/` es la ley:** toda constante o catálogo compartido debe definirse primero aquí en formato JSON y replicarse con exactitud en cada implementación.
2. **Al modificar un consumidor del índice:** antes de cerrar el cambio, verificar que sus valores sigan coincidiendo exactamente con los definidos en `data/`.
3. **Al modificar un archivo en `data/`:** actualizar todos los archivos listados en `consumers` dentro de [`index.json`](./index.json) (Go, TypeScript y C#).
4. **Al agregar una nueva constante o lenguaje:** registrar el valor en `data/` y añadir su entrada/consumidor correspondiente en [`index.json`](./index.json).

## Catálogo actual

| Archivo | Contenido |
| :--- | :--- |
| [`rut/ranges.json`](./rut/ranges.json) | Rangos por defecto para generación de RUT (persona, empresa, general) |
| [`rut/validation.json`](./rut/validation.json) | Longitudes permitidas y códigos numéricos de error (`0..5`) |
| [`money/constants.json`](./money/constants.json) | Tasa IVA (`0.19`), cuadratura SII y convenciones CLP, UF y UTM |
| [`date/chile.json`](./date/chile.json) | Husos horarios oficiales (IANA y Windows), meses y días en español |
| [`telecom/subtel.json`](./telecom/subtel.json) | Plan SUBTEL: prefijos, 23 códigos de área regionales y 19 emergencias |
| [`geo/dpa.json`](./geo/dpa.json) | Catálogo oficial DPA: 16 regiones, 56 provincias y 346 comunas (CUT) |
| [`geo/roman_numerals.json`](./geo/roman_numerals.json) | Mapeo de código INE de región a números romanos históricos (`I..XVI`, `RM`) |
