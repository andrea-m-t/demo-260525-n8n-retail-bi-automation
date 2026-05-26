# Pasos del Workflow en n8n


## Objetivo

Automatizar el análisis operativo de ventas, stock y envíos para detectar alertas y generar un resumen ejecutivo.

El workflow simula un caso de uso de Business Intelligence y automatización para una empresa de retail/ecommerce.

## Flujo general

```text
Manual Trigger
        ↓
Mock ventas y stock
        ↓
Normalizar + KPIs
        ↓
Resumen BI + alertas