# Arquitectura del Proyecto

## Descripción general

Este proyecto simula una automatización de Business Intelligence para una empresa de retail/ecommerce del rubro productos para bebés.

El objetivo es mostrar cómo n8n puede utilizarse para automatizar el análisis operativo de ventas, stock y envíos, generando indicadores y alertas para mejorar la toma de decisiones.

## Arquitectura general

```text
Datos mock de ventas
        ↓
Workflow en n8n
        ↓
Normalización de datos
        ↓
Cálculo de KPIs
        ↓
Detección de alertas operativas
        ↓
Resumen ejecutivo
        ↓
Posibles integraciones:
    - Slack
    - Email
    - Google Sheets
    - PostgreSQL
    - Power BI