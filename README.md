<p align="center">
  <img src="assets/banner.svg" alt="CardioIA. Atención omnicanal de pacientes con agentes de IA." width="960">
</p>

<p align="center">
  <a href="https://cortechcol.com/CardioIA/demo.php"><img alt="Estado: En producción" src="https://img.shields.io/badge/Estado-En%20producci%C3%B3n-22d3ee?style=flat-square"></a>
  <a href="https://cortechcol.com/CardioIA/demo.php"><img alt="Demo en vivo" src="https://img.shields.io/badge/Demo-en%20vivo-a78bfa?style=flat-square"></a>
  <img alt="PHP" src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&amp;logo=php&amp;logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&amp;logo=javascript&amp;logoColor=111827">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&amp;logo=n8n&amp;logoColor=white">
  <img alt="WhatsApp / Meta" src="https://img.shields.io/badge/WhatsApp%20%2F%20Meta-25D366?style=flat-square&amp;logo=whatsapp&amp;logoColor=white">
</p>

<p align="center">
  Plataforma con IA para clínicas · marca <a href="https://cortechcol.com">Cortech</a>
</p>

## Qué es

CardioIA es la plataforma de Cortech para clínicas y salud. Reúne, en un solo producto, un CRM de atención al paciente y un contact center supervisado en vivo.

Los agentes de IA atienden pacientes, agendan citas, resuelven consultas y hacen seguimiento. El equipo trabaja la admisión, la agenda y la operación desde el Gestor de Servicios, y la supervisión mira el servicio en el panel OCP.

La demo pública abre el producto con datos ficticios. Los cambios quedan desactivados.

## Problema que resuelve

Una clínica atiende por varios canales, agenda, hace seguimiento y necesita ver cómo va el equipo. CardioIA junta esa operación: la conversación con el paciente, el escritorio clínico y los indicadores de atención viven en la misma plataforma.

## Funcionalidades clave

**Atención al paciente**

- Conversaciones omnicanal en un solo lugar, con bandeja del agente de IA y del asesor.
- Agentes de IA que atienden, agendan citas, resuelven consultas y hacen seguimiento.
- Admisión y agenda.
- Escritorio clínico: sala de espera, ficha, consentimiento y CIE-10.

**Contact center**

- Webphone en el navegador: llamar, silenciar, poner en espera y transferir.
- Estados auxiliares del equipo y campañas.
- WhatsApp / Meta, con reporte de WhatsApp en supervisión.
- Ingreso al Gestor de Servicios y a Supervisión. La pantalla de acceso ofrece reconocimiento y mensaje de texto.

**Supervisión en vivo**

- Equipo, embudo de gestión y KPIs de atención: nivel de servicio, nivel de atención, abandono y reiteratividad.
- Indicadores de agendas, intención de compra, lead scoring y motor de masificación.
- Inbound, outbound y grabaciones.
- Omnicanalidad: tablero, consulta, colas, horarios, plantillas y bienvenida.
- PQRSD y entrega de resultados.

## Cómo funciona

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

Los canales entran al CRM. El agente de IA responde dentro de esa atención y la operación queda en MySQL. n8n está en el stack publicado del producto y acompaña la automatización. El OCP supervisa al equipo y los indicadores.

El detalle del flujo está en [docs/arquitectura.md](docs/arquitectura.md).

## Stack

El stack publicado para CardioIA es PHP, JavaScript, MySQL, WhatsApp / Meta y n8n. La demo del CRM carga además el webphone con JsSIP.

| Capa | Tecnología |
| --- | --- |
| Aplicación | PHP · JavaScript |
| Datos | MySQL |
| Canales | WhatsApp / Meta · telefonía web |
| Automatización | n8n |
| Supervisión | Panel OCP |

## Demo en vivo

| Superficie | Enlace |
| --- | --- |
| CRM · Gestor de Servicios | [Abrir demo](https://cortechcol.com/CardioIA/demo.php) |
| Panel de supervisión | [Abrir demo](https://cortechcol.com/ocp_cardioia/demo.php) |
| Página del producto | [cortechcol.com/CardioIA](https://cortechcol.com/CardioIA/) |
| Recorrido en el portafolio | [cortechcol.com](https://cortechcol.com/) · 1:30, admisión, agenda y panel de operación |

## Capturas

<p align="center">
  <img src="assets/demo.gif" alt="Demo de CardioIA: bandeja de conversaciones del CRM, con datos ficticios." width="380">
</p>

<p align="center">
  <sub>Demo pública del CRM. Datos ficticios y cambios desactivados.</sub>
</p>

## Autor

**Nicolás Cortés Oviedo** · [cortechcol.com](https://cortechcol.com) · [LinkedIn](https://www.linkedin.com/in/nicolas-cortes-oviedo) · [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)

Creador y desarrollador de CardioIA, bajo la marca Cortech.

[Volver al perfil](https://github.com/Nicoviedo68)

---

**Código fuente privado · Showcase**

Este repositorio presenta el producto. El código de producción permanece en un servidor privado.
