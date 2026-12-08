# Modernización de Contact Center con IA: de Avaya a Amazon Connect Customer

Un método repetible para migrar un contact center Avaya on-premise a Amazon Connect Customer (antes Amazon Connect). La IA escanea lo técnico, el negocio define las prioridades y cada paso tiene una aprobación humana antes del siguiente.

**La IA prepara. El arquitecto valida. El negocio firma.**

[Read in English](README.md)

## Qué hay en este repositorio

| Carpeta | Qué contiene |
|---|---|
| [`playbook/`](playbook/) | El playbook completo en PDF, en español e inglés (20 páginas cada uno) |
| [`prompts/`](prompts/) | El prompt del agente de escaneo, listo para adaptar a cada cliente |
| [`samples/avaya-synthetic/`](samples/avaya-synthetic/) | Exportaciones sintéticas de Avaya (VDNs, skills, agentes, vectores, volúmenes de CMS) y el resultado que debe devolver el agente |
| [`templates/driver-contract.md`](../../templates/driver-contract.md) | Una plantilla de contrato de drivers para el negocio |
| [`diagrams/`](diagrams/) | El método y la arquitectura de referencia C4 nivel 2, en Mermaid |

## El método en cinco etapas

```mermaid
flowchart TB
    S1["1. Escaneo con IA<br/>Exportaciones de Avaya, solo lectura"]
    S2["2. Contratos de drivers<br/>Con dueño, aprobación y versión<br/>Firma 1"]
    S3["3. Racionalización<br/>Un agente propone una R por componente"]
    S4["4. Arquitectura objetivo<br/>Un agente la diseña desde referencias de AWS"]
    S5["5. Plan y piloto<br/>Firmas 2 y 3: antes y después del piloto"]
    S1 --> S3
    S2 --> S3
    S3 --> S4
    S4 -. "regresa a 3 si hay conflicto" .-> S3
    S4 --> S5
```

1. **Escaneo con IA.** Los agentes leen exportaciones de solo lectura de Communication Manager, Experience Portal, CMS y AES. Lo que ningún escaneo puede leer (por qué existe cada regla y quién es su dueño) llega en la etapa 2.
2. **Contratos de drivers.** Objetivos, reglas, por qué ahora, restricciones, prioridades con peso y stakeholders. Cada contrato tiene dueño, aprobación y versión, como un contrato de API para el negocio. Firma el sponsor.
3. **Racionalización.** Un agente combina el escaneo, los contratos y las reglas de decisión por R, y propone una R por componente. El arquitecto aprueba, ajusta o rechaza cada una.
4. **Arquitectura objetivo.** Un segundo agente diseña el destino a partir de una de las arquitecturas de coexistencia de la guía de AWS, documentado en C4.
5. **Plan y piloto.** Se migra una línea de negocio real de punta a punta. El plan se aprueba antes y después del piloto, y el resto migra por olas.

## Prueba el agente de escaneo sin cuenta de AWS

1. Abre [`prompts/scan-agent.es.md`](prompts/scan-agent.es.md) y pégalo en el asistente de IA que prefieras.
2. Dale como entradas los archivos de [`samples/avaya-synthetic/`](samples/avaya-synthetic/).
3. Compara su respuesta con [`expected-output.md`](samples/avaya-synthetic/expected-output.md): un candidato a retiro, un borrador de contact flow, un hueco, una dependencia, una pregunta para el negocio y un dato faltante.

Para construir lo que proponen los agentes, AWS Builder Center ofrece sandboxes gratuitos de 8 horas para algunos workshops de Amazon Connect Customer.

## Construido sobre la guía de AWS, no en su lugar

Este playbook toma como fundamento la [guía de AWS Prescriptive Guidance para migrar Avaya a Amazon Connect y Amazon Lex](https://docs.aws.amazon.com/prescriptive-guidance/latest/migrate-avaya-to-connect-lex/introduction.html). La actualiza con capacidades posteriores como [external voice transfer](https://docs.aws.amazon.com/connect/latest/adminguide/external-voice-transfer.html), y la completa con un assessment asistido por IA, contratos de drivers, racionalización trazable y un piloto medido.

Todos los datos de ejemplo de este repositorio son sintéticos. No incluye datos de clientes.

## Licencia

- Playbook, prompts, plantillas y diagramas: [CC BY 4.0](../../LICENSE.md). Puedes usarlos y adaptarlos si das crédito al autor.
- Archivos de ejemplo en `samples/`: [MIT](samples/LICENSE).

Amazon Connect, Amazon Lex y los demás servicios de AWS mencionados son marcas de Amazon.com, Inc. o sus afiliadas. Avaya y los nombres de sus productos son marcas de Avaya LLC. Este playbook es un método independiente y no está respaldado por ninguna de las dos empresas.

## Autor

**Rony Vargas Miranda**, Arquitecto de Soluciones y Cloud Specialist; trabaja en modernización de aplicaciones, datos e IA.
[linkedin.com/in/ronyangelvargas](https://www.linkedin.com/in/ronyangelvargas)
