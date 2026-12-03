# Normalización de Bases de Datos 11

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión de recintos, sectores, conciertos, clientes, compras y tickets/entradas, recorriendo desde la forma no normalizada o inicial (0FN) y la primera forma normal (`Conciertos_Entradas_1FN`) hasta la segunda forma normal (2FN) y tercera forma normal (3FN).

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_codigo_recinto`, `Recinto_datos / cap`, `id_sector`, `Sector_datos / precio`, `id_concierto`, `Concierto_gira / fecha_hora`, `id_dni`, `Cliente_datos / cuenta`, `id_compra`, `Compra_fecha_hora / total`, `id_ticket`

### Primera Forma Normal (`Conciertos_Entradas_1FN`)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_codigo_recinto`, `Recinto_nombre`, `ciudad`, `id_sector`, `Sector_nombre`, `precio_base`, `id_concierto`, `titulo_gira`, `fecha_concierto`, `id_dni`, `Cliente_nombre`, `Cliente_apellido`, `correo_electronico`, `id_compra`, `fecha_compra`, `monto_total`, `id_ticket`

---

## Estructura de Tablas y Atributos (2FN)

### 1. Recintos_2FN

* **PK (Clave Primaria):** `id_codigo_recinto`
* **Atributos:**
* `nombre`
* `direccion`
* `ciudad`
* `capacidad_maxima`



### 2. Sectores_2FN

* **PK (Clave Primaria):** `id_sector`
* **FK (Claves Foráneas):** `id_codigo_recinto` (asociado a Recintos)
* **Atributos:**
* `nombre`
* `capacidad_maxima`
* `precio_base`



### 3. Conciertos_2FN

* **PK (Clave Primaria):** `id_concierto`
* **FK (Claves Foráneas):** `id_codigo_recinto` (asociado a Recintos)
* **Atributos:**
* `titulo_gira`
* `fecha`
* `hora`



### 4. Clientes_2FN

* **PK (Clave Primaria):** `id_dni`
* **Atributos:**
* `nombre`
* `apellido`
* `correo_electronico`
* `contraseña`



### 5. Compras_2FN

* **PK (Clave Primaria):** `id_compra`
* **FK (Claves Foráneas):** `id_dni` (asociado a Clientes)
* **Atributos:**
* `fecha`
* `hora`
* `monto_total`



### 6. Tickets_2FN

* **PK (Clave Primaria):** `id_ticket`
* **FK (Claves Foráneas):**
* `id_concierto` (asociado a Conciertos)
* `id_sector` (asociado a Sectores)
* `id_compra` (asociado a Compras)
* `id_dni` (asociado a Clientes)



---

## Estructura de Tablas y Atributos (3FN)

### 1. Recintos_3FN

* **PK (Clave Primaria):** `id_codigo_recinto`
* **Atributos:**
* `nombre`
* `direccion`
* `ciudad`
* `capacidad_maxima`



### 2. Sectores_3FN

* **PK (Clave Primaria):** `id_sector`
* **FK (Claves Foráneas):** `id_codigo_recinto` (asociado a Recintos)
* **Atributos:**
* `nombre`
* `capacidad_maxima`
* `precio_base`



### 3. Conciertos_3FN

* **PK (Clave Primaria):** `id_concierto`
* **FK (Claves Foráneas):** `id_codigo_recinto` (asociado a Recintos)
* **Atributos:**
* `titulo_gira`
* `fecha`
* `hora`



### 4. Clientes_3FN

* **PK (Clave Primaria):** `id_dni`
* **Atributos:**
* `nombre`
* `apellido`
* `correo_electronico`
* `contraseña`



### 5. Compras_3FN

* **PK (Clave Primaria):** `id_compra`
* **FK (Claves Foráneas):** `id_dni` (asociado a Clientes)
* **Atributos:**
* `fecha`
* `hora`
* `monto_total`



### 6. Tickets_3FN

* **PK (Clave Primaria):** `id_ticket`
* **FK (Claves Foráneas):**
* `id_concierto` (asociado a Conciertos)
* `id_sector` (asociado a Sectores)
* `id_compra` (asociado a Compras)



---

## Relaciones Principales

* **Recintos y Sectores:** Cada recinto cuenta con sectores definidos asociados mediante `id_codigo_recinto`.
* **Recintos y Conciertos:** Los conciertos se programan en un recinto identificado a través de `id_codigo_recinto`.
* **Clientes y Compras:** Cada compra es realizada por un cliente identificado mediante `id_dni`.
* **Conciertos, Sectores y Compras (`Tickets`):** Cada ticket emitido se vincula al concierto (`id_concierto`), al sector (`id_sector`) y a la compra correspondiente (`id_compra`).








<img width="2241" height="1331" alt="Normalización 11  drawio" src="https://github.com/user-attachments/assets/6c3e6ab7-1fe9-47dc-967f-17d32b12c144" />
