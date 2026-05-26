# n8n Retail BI & Automation Demo

Este proyecto muestra un ejemplo de automatización con n8n para un caso de retail ecommerce inspirado en una empresa del rubro productos para la primera infancia.

El objetivo es demostrar cómo automatizar la detección de alertas operativas relacionadas con ventas, stock y pedidos demorados.

## Problema de negocio

Un equipo comercial y operativo necesita visibilidad diaria sobre:

- Ventas por canal
- Ventas por categoría
- Stock bajo
- Pedidos demorados
- Alertas prioritarias

## Solución

Se creó un workflow en n8n que:

1. Simula pedidos de venta.
2. Normaliza los datos.
3. Calcula KPIs.
4. Detecta alertas de stock y envío.
5. Genera un resumen ejecutivo.

## KPIs calculados

- Total de órdenes
- Facturación total
- Unidades vendidas
- Ticket promedio
- Ventas por canal
- Ventas por categoría
- Cantidad de alertas operativas

## Tecnologías utilizadas

- n8n
- JavaScript
- Docker
- GitHub
- Datos mock en CSV/JSON

## Posibles integraciones futuras

- Google Sheets
- Slack
- Email
- PostgreSQL
- Power BI
- Looker Studio
- Azure Machine Learning

## Disclaimer

Este proyecto utiliza datos ficticios y no representa información real de ninguna empresa.