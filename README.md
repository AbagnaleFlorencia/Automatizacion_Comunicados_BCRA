# BCRA Regulatory Monitor & Automated Compliance System

## 🎯 Objetivo
Automatizar el monitoreo diario, análisis comparativo y gestión de tareas para las Comunicaciones tipo "A" del BCRA. El sistema reduce un proceso manual de **~60 minutos a solo 13 segundos**.

## ⚙️ Arquitectura del Flujo (n8n)
El workflow sigue una lógica de triaje inteligente:
1. **Recolección:** `Schedule Trigger` diario + `HTTP Request` para capturar nuevas normativas.
2. **Procesamiento:** Extracción de datos de PDFs y análisis mediante **IA Generativa (Gemini)**.
3. **Lógica:** Nodo `If` para clasificar urgencia (plazos < 15 días).
4. **Acción:** - **Flujo Urgente:** Conversión de Markdown a HTML -> Envío de Email -> Creación de ticket en Notion con prioridad "Urgente".
   - **Flujo Programado:** Creación directa de ticket en Notion ("Siguiente Sprint").

## 🛠️ Tech Stack
- **n8n:** Orquestación de flujos y lógica.
- **Google Gemini (LLM):** Análisis legal, resumen y comparación normativa.
- **Notion API:** Gestión de backlog y trazabilidad.
- **Gmail API:** Notificaciones críticas.

## 🚀 Impacto
- **Eficiencia:** 90% de reducción en el tiempo de análisis manual.
- **Escalabilidad:** Trazabilidad total de procesos legales corporativos.
- **Disponibilidad:** Monitoreo 24/7 sin intervención humana.


https://github.com/user-attachments/assets/83afd779-4b79-45b5-a10e-25a22803b8e0

