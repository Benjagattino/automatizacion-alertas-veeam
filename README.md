# 🔔 Automatización de alertas de backups – Veeam

![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat&logo=microsoft&logoColor=white)
![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?style=flat&logo=microsoft-sharepoint&logoColor=white)
![Veeam](https://img.shields.io/badge/Veeam-00B336?style=flat&logoColor=white)
![Office 365](https://img.shields.io/badge/Office%20365-D83B01?style=flat&logo=microsoft-office&logoColor=white)

Automatización diseñada para procesar alertas de Veeam Backup & Replication, detectar fallos reales y warnings persistentes, reduciendo el ruido operativo y mejorando la respuesta ante incidentes de backup.

---

## 📌 Problema

En entornos productivos con múltiples jobs de backup es común encontrar:

- Gran volumen de correos automáticos difíciles de priorizar
- Warnings que se repiten día tras día sin seguimiento
- Dificultad para diferenciar errores críticos de eventos menores
- Riesgo de pasar por alto fallos reales (**alert fatigue**)

---

## ✅ Solución implementada

Se desarrolló un flujo en Power Automate que:

- Captura alertas enviadas por Veeam vía correo electrónico
- Clasifica el estado del backup (Success / Warning / Error)
- Consulta el historial del job en SharePoint
- Detecta warnings **persistentes** entre ejecuciones consecutivas
- Escala únicamente cuando corresponde — sin ruido innecesario

---

## ⚙️ Tecnologías utilizadas

| Componente | Rol |
|---|---|
| Veeam Backup & Replication | Origen de las alertas |
| Microsoft Power Automate | Motor de automatización |
| SharePoint Online | Almacenamiento de estado histórico |
| Office 365 (buzón compartido) | Recepción de correos de Veeam |

---

## 🧠 Flujo de funcionamiento

```
Veeam ejecuta job de backup
          │
          ▼
  Envía alerta por email
          │
          ▼
Power Automate detecta nuevo correo
  (trigger: buzón compartido, cada 1 min)
          │
          ▼
  Extrae: nombre del job + estado
          │
          ▼
  Consulta histórico en SharePoint
          │
     ┌────┴────┐
     │         │
  Warning    Error / Success
     │         │
     ▼         ▼
¿Es persistente?   Notificar / Registrar
  Sí  │  No
      ▼    ▼
  Escalar  Registrar sin notificar
```

> Diagrama detallado en [`docs/`](./docs/readme.md)

---

## 📁 Estructura del repositorio

```
automatizacion-alertas-veeam/
├── README.md
├── automatizacion/
│   ├── README.md                            # Nota de anonimización
│   └── power-automate-veeam-alerts-flow.json  # Flujo exportado (anonimizado)
└── docs/
    └── readme.md                            # Descripción detallada del flujo
```

---

## 🔐 Seguridad

El archivo JSON fue exportado desde Power Automate y anonimizado: se eliminaron tenant IDs, dominios reales, correos internos e identificadores de recursos. Ver [`automatizacion/README.md`](./automatizacion/README.md).
