
# 4to Deseo – Ecosistema de Automatización IA

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-green)
![Airtable](https://img.shields.io/badge/Airtable-Database-yellow)
![Gmail](https://img.shields.io/badge/Gmail-Notifications-red)

Proyecto desarrollado para la **Entrega Final del curso Automation IA – Coderhouse**.

El objetivo del proyecto es automatizar el proceso de recepción, clasificación y respuesta de solicitudes para la ONG ficticia **4to Deseo**, utilizando Inteligencia Artificial, una base de conocimiento (RAG), revisión humana (*Human in the Loop*) y notificaciones automáticas.

---

# Índice

- Descripción
- Arquitectura
- Tecnologías
- Workflows
- Base de datos
- Inteligencia Artificial
- Human in the Loop
- Seguridad y resiliencia
- Dashboard
- Casos de prueba
- Documentación
- Video demostrativo
- Autor

---

# Descripción

El sistema recibe solicitudes mediante un **Webhook** de n8n.

Cada solicitud es validada y almacenada en Airtable.

Posteriormente se consulta una **Base de Conocimiento (RAG)** y se envía toda la información a **OpenAI GPT-4o mini**, que genera:

- Clasificación de la solicitud.
- Prioridad.
- Resumen.
- Recomendación.
- Borrador del correo de respuesta.

Antes de enviar cualquier comunicación al solicitante, un responsable revisa y aprueba manualmente la propuesta mediante un mecanismo de **Human in the Loop (HITL)**.

Por último, un workflow independiente monitorea todos los errores del sistema y genera registros de auditoría junto con una notificación automática.

---

# Objetivos

- Automatizar la recepción de solicitudes.
- Clasificar solicitudes mediante IA.
- Generar respuestas personalizadas.
- Implementar Human in the Loop.
- Registrar errores automáticamente.
- Mantener trazabilidad completa mediante Airtable.

---

# Arquitectura General

```
                Usuario
                    │
                    ▼
              Webhook (n8n)
                    │
                    ▼
          Validación de datos
             │             │
             ▼             ▼
     Datos completos   Datos incompletos
             │             │
             ▼             ▼
         Airtable      Solicitud de datos
             │
             ▼
 Base de Conocimiento (RAG)
             │
             ▼
       OpenAI GPT-4o mini
             │
             ▼
 Clasificación + Recomendación
             │
             ▼
     Human in the Loop
             │
             ▼
 Workflow de Envío
             │
             ▼
      Gmail al solicitante

                ▲
                │
 Workflow Global de Errores
```

📄 **Diagrama completo**

➡️ **📄 [Diagrama de Arquitectura](Docs/01_Diagrama_Arquitectura_Sistema.pdf)**

---

# Tecnologías utilizadas

- n8n Cloud
- Airtable
- OpenAI API (GPT-4o mini)
- Gmail API
- GitHub

---

# Workflows

## Workflow 1 – Ingreso, RAG y Human in the Loop

**Archivo**

📂 [01_ingreso_rag_hitl_native.json](Workflows/01_ingreso_rag_hitl_native.json)

Funciones:

- Recepción mediante Webhook
- Validación
- Registro en Airtable
- Consulta de Base de Conocimiento (RAG)
- Clasificación mediante IA
- Generación del borrador
- Solicitud de aprobación

---

## Workflow 2 – Envío de solicitudes aprobadas

**Archivo**

📂 [02_envio_aprobados_native.json](Workflows/02_envio_aprobados_native.json)

Funciones:

- Detectar solicitudes aprobadas
- Enviar correo mediante Gmail
- Actualizar Airtable
- Registrar fecha de envío

---

## Workflow 3 – Manejo global de errores

**Archivo**

📂 [03_manejador_errores_native.json](Workflows/03_manejador_errores_native.json)

Funciones:

- Capturar errores mediante Error Trigger
- Registrar incidentes en Airtable
- Notificar al administrador

---

# Base de Datos

La solución utiliza Airtable como almacenamiento principal.

Tablas implementadas:

- Solicitudes
- Base de Conocimiento
- Errores

Archivos CSV incluidos:

- 📄 [airtable_solicitudes.csv](Airtable/airtable_solicitudes.csv)
- 📄 [airtable_base_conocimiento.csv](Airtable/airtable_base_conocimiento.csv)
- 📄 [airtable_errores.csv](Airtable/airtable_errores.csv)

📄 Documentación completa:

**📄 [Manual Operativo de Datos](Docs/02_Manual_Operativo_de_Datos.pdf)**

# Inteligencia Artificial

Modelo utilizado:

**OpenAI GPT-4o mini**

Funciones implementadas:

- Clasificación automática
- Priorización
- Generación de resumen
- Recomendación
- Borrador del correo

📄 Justificación técnica y económica:

➡️ [03_Matriz_de_Costos_y_Decision_de_Modelos.pdf](Docs/03_Matriz_de_Costos_y_Decision_de_Modelos.pdf)


# Human in the Loop

Antes del envío al solicitante:

1. La IA genera una propuesta.
2. Se notifica al responsable.
3. El responsable revisa la respuesta.
4. Solo después de la aprobación se ejecuta el Workflow 2.

Esto garantiza el control humano sobre todas las comunicaciones generadas mediante IA.

---

# Seguridad y Resiliencia

La solución implementa:

- Gestión segura de credenciales mediante n8n Credentials.
- Validación de datos de entrada.
- Human in the Loop.
- Registro persistente de errores.
- Workflow global de errores.
- Minimización de datos enviados al modelo.

📄 Documentación:

➡️ [04_Seguridad_y_Resiliencia.pdf](Docs/04_Seguridad_y_Resiliencia.pdf)

📄 **Informe Final del Proyecto**

➡️ [05_Informe_Final_AutomationIA_4toDeseo.pdf](Docs/05_Informe_Final_AutomationIA_4toDeseo.pdf)


---

# Dashboard

El proyecto incorpora un Dashboard desarrollado en Airtable para visualizar:

- Solicitudes recibidas
- Pendientes
- Aprobadas
- Enviadas
- Errores
- Prioridades
- Clasificaciones realizadas por IA

## Dashboard público
🔗 [Abrir Dashboard de Airtable](https://airtable.com/appztDBmpzxtBkelb/shrgc1F3Bi30BReSd)


---

# Casos de prueba

Se validaron los siguientes escenarios:

- Solicitud completa.
- Solicitud con datos faltantes.
- Consulta a la Base de Conocimiento.
- Clasificación mediante IA.
- Human in the Loop.
- Envío de correo.
- Registro automático de errores.

Las evidencias se encuentran en la carpeta screenshots:

📁 [Ver todas las capturas](screenshots/)

---

# Documentación

| Documento | Archivo |
|-----------|----------|
| Arquitectura | [01_Diagrama_Arquitectura_Sistema.pdf](Docs/01_Diagrama_Arquitectura_Sistema.pdf) |
| Manual Operativo | [02_Manual_Operativo_de_Datos.pdf](Docs/02_Manual_Operativo_de_Datos.pdf) |
| Matriz de Costos | [03_Matriz_de_Costos_y_Decision_de_Modelos.pdf](Docs/03_Matriz_de_Costos_y_Decision_de_Modelos.pdf) |
| Seguridad y Resiliencia | [04_Seguridad_y_Resiliencia.pdf](Docs/04_Seguridad_y_Resiliencia.pdf) |
| Informe Final | [05_Informe_Final_AutomationIA_4toDeseo.pdf](Docs/05_Informe_Final_AutomationIA_4toDeseo.pdf) |



---

# Video demostrativo

🎥 Video del funcionamiento completo del proyecto

🎥 [Ver demostración del proyecto](https://drive.google.com/file/d/1uAdJdiiMeBQny1m8VNhUimYHB5xvXvlg/view?usp=sharing)


# Consideraciones

- Todas las direcciones de correo utilizadas durante las pruebas son ficticias.
- El sistema fue desarrollado con fines académicos.
- El Dashboard público no expone datos personales sensibles.

---

# Autor

**Mauricio Cañete**

Entrega Final

**Automation IA – Coderhouse**

2026
