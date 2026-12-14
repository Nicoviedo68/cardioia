# Arquitectura de CardioIA

CardioIA es la plataforma de Cortech para clínicas: un CRM de atención al paciente y un contact center con supervisión en vivo. Este documento amplía el flujo publicado en el sitio y en la demo. No describe servidores, rutas internas ni credenciales.

## Flujo

```mermaid
flowchart LR
  WA["WhatsApp / Meta"] --> CRM
  TEL["Telefonía · webphone"] --> CRM
  CRM["CRM · Gestor de Servicios<br/>PHP · JavaScript"]
  CRM --> IA["Agente de IA"]
  IA --> CRM
  CRM --> DB[("MySQL")]
  N8N["n8n"] --- CRM
  CRM --> OCP["OCP · Supervisión"]
  OCP --> DB
```

1. El paciente llega por los canales que la ficha pública del producto nombra: WhatsApp / Meta y la telefonía del contact center. En la demo del CRM el webphone permite llamar, poner en espera, silenciar y transferir.
2. Las conversaciones quedan en el CRM, el Gestor de Servicios. Ahí el equipo ve la bandeja omnicanal, toma conversaciones y trabaja admisión, agenda y seguimiento.
3. Los agentes de IA atienden pacientes, agendan citas, resuelven consultas y hacen seguimiento dentro del escritorio clínico: sala de espera, ficha, consentimiento y CIE-10.
4. La ficha del producto lista MySQL como base de datos y n8n dentro del stack. n8n acompaña la automatización de la plataforma.
5. El panel de supervisión (OCP) lee la operación: equipo en vivo, embudo de gestión y KPIs de atención.

## Qué muestra cada superficie

### Gestor de Servicios

Publicado en [cortechcol.com/CardioIA](https://cortechcol.com/CardioIA/).

- Atención omnicanal: las conversaciones con los pacientes, en un solo lugar.
- Bandeja con atención del agente de IA y del asesor.
- Admisión y agenda.
- Escritorio clínico con sala de espera, ficha, consentimiento y CIE-10.
- Contact center en la misma plataforma, con webphone y estados auxiliares del equipo.
- Acceso por usuario y contraseña. La pantalla de ingreso también ofrece reconocimiento y mensaje de texto.

### Panel de supervisión

Publicado en [cortechcol.com/ocp_cardioia](https://cortechcol.com/ocp_cardioia/).

- Indicadores generales, agendas, intención de compra, lead scoring y motor de masificación.
- Inbound, outbound y grabaciones.
- Omnicanalidad: tablero, consulta, colas, horarios, plantillas, bienvenida y reporte de WhatsApp.
- PQRSD: radicados, asignación, solución y consulta.
- Entrega de resultados.
- Configuración de agendas.
- Embudo de gestión y niveles de servicio, atención, abandono y reiteratividad.

La demo abre estas pantallas con datos ficticios y con los cambios desactivados.

## Stack publicado

| Pieza | Dónde aparece |
| --- | --- |
| PHP y JavaScript | Ficha de CardioIA y aplicación de la demo |
| MySQL | Ficha de CardioIA |
| WhatsApp / Meta | Ficha de CardioIA y reporte de WhatsApp del OCP |
| n8n | Ficha de CardioIA |
| Webphone | Demo del CRM, con JsSIP cargado en el navegador |

## Fuentes públicas

- [Inicio de Cortech](https://cortechcol.com/)
- [CardioIA](https://cortechcol.com/CardioIA/)
- [Supervisión](https://cortechcol.com/ocp_cardioia/)
- [Demo del CRM](https://cortechcol.com/CardioIA/demo.php)
- [Demo del panel](https://cortechcol.com/ocp_cardioia/demo.php)
- [Soporte](https://cortechcol.com/soporte/), donde el agente de portafolio presenta CardioIA entre los productos
- [Hoja de vida](https://cortechcol.com/CV_Nicolas_Oviedo/), ficha de stack y escritorio clínico
