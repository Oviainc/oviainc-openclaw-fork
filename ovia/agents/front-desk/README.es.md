# Agente de Recepción OVIA

Diseñado en el Estudio. Probado en el Laboratorio.

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquiera, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y perduran, todo gestionado de principio a fin.

La Recepción es el primer agente vendible de la capa OVIA de esta bifurcación. Una empresa cliente opera el agente en su puerta de entrada: los mensajes de los clientes reciben respuesta en los canales que la empresa ya usa, cada consulta se califica según los hechos de esa empresa, la Evaluación se reserva cuando una consulta encaja, y cada conversación se anota en un registro que pertenece a la empresa.

## A quién sirve

Cualquier empresa cuyos clientes llegan por mensaje y cuya puerta de entrada queda sin respuesta fuera del horario laboral, o con respuesta tardía dentro de ese horario. El sistema al que pertenece este agente es Nunca Pierdas un Cliente: ninguna consulta espera, ninguna conversación desaparece, y cada traspaso a una persona llega con el hilo completo adjunto.

## Qué contiene esta carpeta

- `agent.md`: la definición operativa. Identidad y rol, canales, el flujo de calificación, el flujo de reserva de la Evaluación, las barreras de protección y el diseño del registro.
- `client-config.template.json5`: la plantilla de configuración por cliente. Nombre de la empresa, servicios, horarios, zona de servicio, contacto de escalación, canales y ruta del registro, solo con marcadores.
- `SETUP.md`: lo que necesita un cliente, los pasos de instalación y configuración en esta bifurcación, y las comprobaciones de aceptación que se ejecutan antes de que el primer cliente real llegue al agente.

## Cómo funciona la versión gestionada

La versión gestionada es la mejora, y la razón por la que el agente existe como producto y no como una descarga. OVIA configura el agente con los hechos propios del cliente, conecta los canales que la empresa ya usa, opera el agente día a día, lee el registro e informa con un ritmo fijo: conversaciones respondidas, reservas hechas, consultas que no encajaban, escalaciones entregadas. La empresa conserva el registro y la relación con el cliente; OVIA mantiene el sistema en marcha, medido en producción.

El agente nombra un solo precio, el de la Evaluación, acreditado por completo contra el trabajo que sigue de ella, y no cotiza ningún otro. Los precios de la configuración y de la operación gestionada se entregan por escrito, por encargo, nunca en una página pública.

## Barreras de protección, en breve

Sin promesas sobre plazos, funciones o resultados. Sin clientes, hechos ni cifras inventados. El enojo, los asuntos legales, las disputas de pago y todo lo que quede fuera de los hechos de la empresa se escala de inmediato a una persona nombrada, con el hilo completo. El texto completo está en `agent.md`.

## Licencia y crédito

La persona, los flujos, el diseño del registro y la configuración de esta carpeta son obra de OVIA, suministrada a una empresa cliente en el marco de su encargo con OVIA. El agente funciona sobre el marco OpenClaw: el proyecto original [openclaw/openclaw](https://github.com/openclaw/openclaw) y sus colaboradores, bajo la licencia MIT en la raíz del repositorio. Lo que se vende es la capa OVIA: el diseño, la configuración, la operación y los informes. El marco es obra original de sus autores y queda acreditado como tal.

Para cualquiera. En cualquier dominio. Premium por diseño.

¿Preguntas?

#toyoursatisfaction
