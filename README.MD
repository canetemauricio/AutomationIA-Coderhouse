# 4to Deseo – Ecosistema de Automatización IA

## 📌 Descripción

Este proyecto corresponde a la **Entrega Final del curso Automation IA - Coderhouse**.

Se desarrolló un ecosistema de automatización utilizando **n8n**, **Airtable**, **OpenAI** y **Gmail** para gestionar de forma inteligente las solicitudes de colaboración de la ONG ficticia **4to Deseo**.

El sistema recibe solicitudes mediante un Webhook, analiza el contenido utilizando Inteligencia Artificial, consulta una base de conocimiento (RAG), genera una recomendación y un borrador de respuesta, solicita aprobación humana antes del envío y registra cualquier error ocurrido durante el proceso.

---

# 🎯 Objetivos

- Automatizar la recepción de solicitudes.
- Clasificar automáticamente cada solicitud mediante IA.
- Generar un borrador de respuesta personalizado.
- Implementar Human in the Loop antes del contacto con el solicitante.
- Registrar todos los errores del sistema.
- Mantener trazabilidad completa mediante Airtable.

---

# 🏗 Arquitectura General

```
                Usuario
                    │
                    ▼
              Webhook (n8n)
                    │
                    ▼
          Validación de datos
             │             │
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
          OpenAI GPT
             │
             ▼
 Clasificación + Recomendación
             │
             ▼
     Aprobación Humana
             │
             ▼
 Workflow de Envío
             │
             ▼
        Gmail al Cliente

                ▲
                │
      Workflow Global de Errores
```

El diagrama completo se encuentra en:

**docs/01_arquitectura.pdf**

---

# ⚙ Tecnologías utilizadas

- n8n Cloud
- Airtable
- OpenAI API
- Gmail API
- GitHub

---

# 📂 Estructura del repositorio

```
docs/
```

Documentación del proyecto.

```
workflows/
```

Workflows exportados desde n8n.

```
airtable/
```

Archivos CSV con la estructura de la base de datos.

```
screenshots/
```

Capturas de evidencia del funcionamiento.

```
video/
```

Enlace al video demostrativo.

---

# 🔄 Workflows

## Workflow 1

**01_ingreso_rag_hitl_native.json**

Responsabilidades:

- Recepción de solicitudes
- Validación
- Registro en Airtable
- Consulta RAG
- Clasificación mediante IA
- Generación del borrador
- Solicitud de aprobación

---

## Workflow 2

**02_envio_aprobados_native.json**

Responsabilidades:

- Detectar solicitudes aprobadas
- Enviar correo al solicitante
- Actualizar estado
- Registrar fecha de envío

---

## Workflow 3

**03_manejador_errores_native.json**

Responsabilidades:

- Capturar errores globales
- Registrar errores en Airtable
- Enviar alertas por correo electrónico

---

# 🗃 Base de Datos

El sistema utiliza Airtable como base de datos principal.

Tablas implementadas:

- Solicitudes
- Base de Conocimiento
- Errores

Documentación completa:

**docs/02_manual_operativo_datos.pdf**

---

# 🤖 Inteligencia Artificial

Modelo utilizado:

**OpenAI GPT-4o mini**

Funciones:

- Clasificación automática
- Priorización
- Recomendación
- Generación del borrador de respuesta

Justificación técnica y económica:

**docs/03_matriz_costos.pdf**

---

# 👤 Human in the Loop

Antes de contactar al solicitante:

1. La IA genera una recomendación.
2. Se envía un correo al responsable.
3. El responsable revisa la información.
4. Solo tras la aprobación se ejecuta el Workflow 2.

---

# 🛡 Seguridad y Resiliencia

El proyecto implementa:

- Gestión segura de credenciales mediante n8n Credentials.
- Validación de datos de entrada.
- Prevención de envíos automáticos sin aprobación.
- Workflow global de errores.
- Registro persistente de errores.
- Minimización de datos enviados a la IA.

Más información:

**docs/04_seguridad_resiliencia.pdf**

---

# 📊 Dashboard

Se creó un Dashboard público en Airtable para visualizar:

- Solicitudes recibidas
- Pendientes
- Aprobadas
- Enviadas
- Errores
- Tasa de errores

Enlace:

**(Agregar Shared View de Airtable)**

Documentación:

**docs/05_dashboard_control.pdf**

---

# 🧪 Casos de prueba realizados

Se ejecutaron pruebas para validar:

- Solicitud completa
- Solicitud incompleta
- Error de Airtable
- Error del modelo IA
- Human in the Loop
- Envío final
- Registro automático de errores

Las evidencias se encuentran en:

```
screenshots/
```

---

# 🎥 Video demostrativo

Video (3 minutos):

**(Agregar enlace)**

---

# 📁 Archivos incluidos

- Documentación PDF
- Workflows n8n (.json)
- Esquema Airtable
- Capturas de evidencia
- Dashboard
- Video
- README

---

# 👨‍💻 Autor

**Mauricio Cañete**

Entrega Final

Automation IA – Coderhouse

2026