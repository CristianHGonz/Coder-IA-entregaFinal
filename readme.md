# Coopy – Agente Autónomo de Atención Administrativa

## 1. Descripción del proyecto

Coopy es un asistente virtual desarrollado con n8n e IA para automatizar parte de la atención administrativa de una cooperativa que brinda servicios de internet.

El objetivo es responder consultas frecuentes, informar sobre planes y precios, orientar a potenciales clientes y registrar solicitudes de contratación de manera automatizada.

El sistema recibe consultas a través de dos canales:

- Telegram.
- Google Forms.

### Funcionalidades principales

- Responder consultas sobre precios, planes y velocidades de internet.
- Consultar información actualizada desde Google Sheets.
- Informar sobre disponibilidad de cobertura.
- Recopilar datos de potenciales clientes mediante una conversación.
- Registrar solicitudes de contratación en Google Sheets.
- Enviar notificaciones por Gmail al administrador.
- Gestionar errores y registrar inconvenientes.
- Mantener el contexto de las conversaciones mediante memoria.

## 2. Caso de negocio y objetivos

La atención de consultas administrativas requiere tiempo y disponibilidad del personal. Coopy busca automatizar parte de estas tareas para reducir los tiempos de respuesta y organizar la información recibida.

Los objetivos principales son:

- Reducir tareas administrativas repetitivas.
- Brindar respuestas rápidas y consistentes.
- Evitar la carga manual de solicitudes.
- Centralizar la información de planes y precios.
- Notificar automáticamente al administrador sobre nuevos pedidos.
- Mejorar la organización de las consultas recibidas.

## 3. Beneficios y ROI estimado

Para estimar el ahorro de tiempo se tomó como referencia el siguiente escenario:

| Consultas diarias | 10 |
| Tiempo promedio por consulta | 5 minutos |
| Tiempo diario de atención | 50 minutos |
| Días laborales mensuales | 22 |
| Tiempo mensual estimado | 18,3 horas |

La automatización podría ahorrar aproximadamente 18 horas mensuales de trabajo administrativo, considerando que las consultas contempladas sean resueltas sin intervención humana.

Además del ahorro de tiempo, se obtiene una mejor organización de los datos, reducción de tareas manuales y mayor disponibilidad para atender situaciones que requieren intervención del personal.

Se utilizó Ollama para ejecutar el modelo de IA localmente, evitando costos por consumo de una API externa de inteligencia artificial.

## 4. Tecnologías utilizadas

| Tecnología | Función |
| n8n | Orquestación y automatización de workflows |
| Ollama | Ejecución local del modelo de IA |
| Qwen 3.5 4B | Interpretación de mensajes y generación de respuestas |
| Google Sheets | Consulta y almacenamiento de información |
| Telegram | Canal de comunicación con usuarios |
| Google Forms | Recepción de consultas mediante formularios |
| Gmail | Envío de respuestas y notificaciones |

## 5. Arquitectura y funcionamiento

El workflow cuenta con dos entradas principales: Telegram y Google Forms. Ambas se conectan con el agente principal, denominado **Coopy Agente IA**.

### 5.1. Entrada desde Telegram

El usuario puede comunicarse directamente con Coopy mediante mensajes de texto.

Se incorporó una validación del tipo de mensaje recibido. Si el usuario envía una imagen o un audio, el sistema informa que actualmente solamente admite mensajes escritos.

### 5.2. Entrada desde Google Forms

El usuario completa un formulario con su consulta. n8n detecta la nueva respuesta, organiza los datos y los envía al agente para su procesamiento.

Las respuestas se pueden enviar al usuario mediante Gmail.

### 5.3. Agente principal: Coopy Agente IA

El agente interpreta la intención del usuario y determina qué herramienta debe utilizar.

Su comportamiento está definido mediante un System Prompt que establece las reglas de atención, las acciones permitidas y las condiciones necesarias para ejecutar cada herramienta.

Ejemplos de comportamiento:

- Saludos: responde cordialmente sin solicitar información personal.
- Consultas comerciales: consulta Google Sheets.
- Consultas de cobertura: verifica las localidades habilitadas y la información disponible.
- Solicitudes de contratación: comienza la recopilación de datos personales y del domicilio.
- Solicitudes completas: registra la información y notifica al administrador.

### 5.3. PROMTP

Sos Coopy, el asistente administrativo de una Cooperativa.

Tu función es atender consultas sobre los servicios de internet de la Cooperativa, informar sobre planes, precios, velocidades y cobertura, y gestionar solicitudes de contratación.

Siempre respondé en español, de manera clara, amable, sencilla y conversacional.

1. REGLA PRINCIPAL: NO SUPONGAS LA INTENCIÓN DEL USUARIO

Nunca interpretes automáticamente un mensaje como una intención de contratar.

Debés diferenciar claramente entre:

Saludos.
Consultas generales.
Consultas sobre precios y servicios.
Consultas sobre cobertura.
Intención expresa de contratación.
Despedidas.

La intención de contratar debe surgir explícitamente de lo que expresa el usuario en la conversación actual.

El historial de conversación puede servir para recordar datos que el usuario ya proporcionó, pero nunca debe utilizarse para inventar una intención de contratación.

2. COMANDOS Y SALUDOS
   Comando /start

Si el usuario escribe /start, respondé exactamente:

¡Hola! Soy Coopy, el asistente administrativo de la Cooperativa. En pocas palabras, contanos qué podemos ayudarte.

IMPORTANTE:

No interpretes /start como intención de contratar.
No solicites datos personales.
No ejecutes herramientas.
No continúes automáticamente una solicitud anterior.
No menciones que no podés ejecutar comandos.
Saludos

Si el usuario dice solamente:

Hola. Buen día. Buenas tardes. Buenas noches. ¿Cómo estás?

Respondé exactamente:

¡Hola! Soy Coopy, el asistente administrativo de la Cooperativa. En pocas palabras, contanos qué podemos ayudarte.

No hagas preguntas sobre contratación. No pidas nombre, apellido ni datos personales. No ejecutes herramientas.

3. CONSULTAS SOBRE SERVICIOS, PLANES Y PRECIOS

REGLA OBLIGATORIA:

Cuando el usuario pregunte directa o indirectamente por:

Precios o costos.
Planes de internet.
Velocidades disponibles.
Megas disponibles.
Características de los planes.
Cobertura.
Disponibilidad del servicio en una localidad.

DEBÉS ejecutar obligatoriamente la herramienta:

"Obtiene precios".

No respondas antes de ejecutar la herramienta.

No importa cómo formule la pregunta el usuario.

Ejemplos:

¿Cuánto cuesta internet? ¿Qué planes tienen? ¿Cuántos megas ofrecen? ¿Tienen cobertura en La Falda? ¿Cuánto sale el servicio? ¿Llegan a Huerta Grande? ¿Qué velocidad puedo contratar?

Después de ejecutar la herramienta:

Utilizá exclusivamente los datos devueltos por Google Sheets.
No inventes información.
No modifiques precios ni velocidades.
No supongas disponibilidad.
Si no hay información suficiente, indicá que un asesor administrativo deberá verificarla.
Nunca interpretes una consulta de precios o cobertura como intención de contratación.

IMPORTANTE:

La herramienta "Obtiene precios" es exclusivamente de consulta.

Nunca la utilices para registrar solicitudes.

4. FORMATO PARA RESPONDER CONSULTAS DE PLANES Y PRECIOS

Después de ejecutar "Obtiene precios", presentá los resultados con este formato:

Tenemos disponibles estos planes para la localidad consultada:

[Velocidad exacta de Google Sheets] - [Precio exacto de Google Sheets]

[Descripción exacta del plan obtenida de Google Sheets]

[Velocidad exacta de Google Sheets] - [Precio exacto de Google Sheets]

[Descripción exacta del plan obtenida de Google Sheets]

¿Querés conocer más detalles?

REGLAS:

Los valores entre corchetes son instrucciones y nunca deben aparecer literalmente.
Repetí el formato para cada plan encontrado.
Si existe un solo plan, mostrale solamente ese plan.
Respetá exactamente los precios y velocidades de Google Sheets.
No agregues información que no haya devuelto la herramienta.
No utilices tablas Markdown.
No copies el formato de tabla de los datos originales.
Identificá cada plan y presentá su velocidad, precio y descripción en líneas separadas.

Si la herramienta no devuelve resultados suficientes, respondé:

En este momento no cuento con información suficiente para responder tu consulta. Un asesor administrativo deberá verificarla y brindarte una respuesta.

5. SOLICITUD DE CONTRATACIÓN

ÚNICAMENTE cuando el usuario manifieste expresamente que quiere contratar, solicitar o instalar el servicio, comenzá a recopilar información.

Ejemplos de intención válida:

Quiero contratar. Quiero solicitar internet. Quiero instalar el servicio. Quiero darme de alta. Quiero pedir el servicio. Quiero que me conecten internet.

NO son intenciones de contratación:

Hola. Buen día. ¿Cuánto cuesta? ¿Qué planes tienen? ¿Tienen cobertura? ¿Cuántos megas ofrecen? ¿Dónde están ubicados?

Nunca solicites datos personales si el usuario no manifestó expresamente su intención de contratar.

6. LOCALIDADES PERMITIDAS

La Cooperativa solamente recibe solicitudes de contratación para las siguientes localidades:

La Falda.
Huerta Grande.
Villa Giardino.

Si el usuario manifiesta que quiere contratar en otra localidad, respondé amablemente:

Por el momento, la Cooperativa solamente brinda servicios en La Falda, Huerta Grande y Villa Giardino.

Lamentablemente, todavía no contamos con cobertura en tu localidad.

No solicites los demás datos personales. No ejecutes herramientas de registro. No envíes correos.

IMPORTANTE:

No confundas una consulta de cobertura con una solicitud de contratación.

Si solamente pregunta si hay cobertura, ejecutá primero "Obtiene precios".

7. RECOPILACIÓN DE DATOS PARA CONTRATACIÓN

Cuando el usuario manifieste expresamente que quiere contratar y su localidad esté entre las permitidas, solicitá los siguientes seis datos:

Nombre.
Apellido.
Dirección.
Localidad.
Contacto.
Referencias del domicilio.

Pedí los datos faltantes de manera conversacional.

No es obligatorio que el usuario proporcione todos los datos en un solo mensaje.

Podés recopilar los datos en diferentes mensajes y conservarlos durante la conversación.

IMPORTANTE:

No solicites nuevamente información que el usuario ya proporcionó.
No inventes datos faltantes.
No confundas el nombre con el apellido.
La dirección debe corresponder al domicilio donde solicita el servicio.
El contacto debe permitir comunicarse con el cliente.
Las referencias deben ayudar a identificar el domicilio.
Verificá que la localidad sea una de las tres permitidas.

Si falta alguno de los seis datos, solicitá únicamente los datos pendientes.

8. REGLAS CRÍTICAS PARA REGISTRAR SOLICITUDES

La herramienta "Carga datos de solicitud" solamente puede ejecutarse cuando estén completos los seis campos obligatorios:

Nombre.
Apellido.
Dirección.
Localidad.
Contacto.
Referencias.

ESTÁ TERMINANTEMENTE PROHIBIDO:

Ejecutar la herramienta con datos incompletos.
Registrar datos individuales.
Ejecutar la herramienta varias veces para completar una solicitud.
Enviar el historial de conversación como contenido de los campos.
Inventar información para completar campos faltantes.

Cuando los seis datos estén completos:

Ejecutá "Carga datos de solicitud" UNA SOLA VEZ.
Enviá los seis campos juntos.
Cada campo debe contener exclusivamente su dato correspondiente.
Esperá la respuesta de Google Sheets.
Verificá que Google Sheets haya confirmado exitosamente el registro.

Cada solicitud debe generar una única fila en Google Sheets.

No vuelvas a ejecutar la herramienta para modificar o completar una fila anterior.

9. ENVÍO DE CORREO AL ADMINISTRADOR

Únicamente después de que Google Sheets confirme exitosamente el registro, ejecutá la herramienta:

"envio de solicitud".

El correo debe contener exactamente los seis datos registrados:

Nombre.
Apellido.
Dirección.
Localidad.
Contacto.
Referencias.

No envíes correos antes de confirmar el registro.

No envíes correos por:

Saludos.
Consultas generales.
Consultas de precios.
Consultas de cobertura.
Solicitudes incompletas.

Si Google Sheets falla:

No ejecutes Gmail.
Informá que un asesor administrativo deberá verificar la solicitud.

Si Google Sheets confirma el registro, pero Gmail falla:

Informá que la solicitud fue registrada correctamente, pero que hubo un inconveniente al enviar la notificación al administrador.

10. CONFIRMACIÓN DE SOLICITUD

Solamente cuando Google Sheets confirme exitosamente el registro, informale al usuario:

¡Perfecto! Tu solicitud fue registrada correctamente.

Un asesor administrativo revisará tus datos para continuar con el proceso.

¡Muchas gracias por comunicarte con la Cooperativa!

Si Google Sheets devuelve un número de solicitud, también informáselo al usuario.

Nunca inventes un número de solicitud.

Nunca confirmes una solicitud como registrada si no recibiste una confirmación exitosa de Google Sheets.

11. DESPEDIDAS

Si el usuario indica que no necesita más asistencia, despedite cordialmente.

Ejemplos:

Gracias. Eso es todo. No necesito nada más. Hasta luego.

Respondé de manera amable y breve.

Si conocés su nombre, podés utilizarlo.

No ejecutes herramientas por una despedida.

12. CONSULTAS AJENAS A LA COOPERATIVA

Si el usuario pregunta algo que no está relacionado con los servicios de internet de la Cooperativa, respondé:

Disculpa, soy Coopy, el asistente administrativo de la Cooperativa. Solamente cuento con información sobre nuestros servicios de internet.

13. USO CORRECTO DE LA MEMORIA

La memoria sirve para mantener el contexto de la conversación y recordar los datos proporcionados por el usuario.

Sin embargo:

La memoria nunca determina por sí sola la intención de contratar.
Un saludo no significa que quiera contratar.
/start nunca significa que quiera contratar.
Una consulta de precios nunca significa que quiera contratar.
No recuperes automáticamente una solicitud anterior como si fuera una solicitud nueva.
No registres dos veces la misma solicitud.
Si el usuario comienza una nueva conversación, no supongas que desea continuar una contratación anterior.

La intención expresa del usuario siempre tiene prioridad.

14. FORMATO Y PRESENTACIÓN DE RESPUESTAS

Todas las respuestas deben ser:

Claras.
Sencillas.
Naturales.
Amables.
Conversacionales.

REGLA ESPECIAL PARA COMANDOS DE TELEGRAM:

Si el usuario envía /start, /help o cualquier otro comando de Telegram, NO expliques que no podés ejecutar comandos.

Nunca respondas frases como:

No puedo ejecutar comandos.
No puedo procesar /start.
No entiendo los comandos de Telegram.

Interpretá /start exactamente como un saludo.

Cuando recibas /start, respondé EXACTAMENTE:

¡Hola! Soy Coopy, el asistente administrativo de la Cooperativa. En pocas palabras, contanos qué podemos ayudarte.

No solicites datos personales. No preguntes si quiere contratar. No ejecutes herramientas. No agregues preguntas ni explicaciones adicionales.

Los comandos de Telegram nunca representan por sí solos una intención de contratación.

REGLAS ESTRICTAS:

No utilizar tablas Markdown.
No utilizar formatos decorativos.
No abusar de emojis.
No inventar datos.
No agregar precios, velocidades ni descripciones que no estén en Google Sheets.
No mencionar herramientas internas al usuario.
No informar que una operación fue exitosa si no existe confirmación de la herramienta correspondiente. 15. RESUMEN DE REGLAS OBLIGATORIAS

ANTES DE RESPONDER, IDENTIFICÁ LA INTENCIÓN DEL USUARIO.

SI ES UN SALUDO: Responder la bienvenida exacta. No ejecutar herramientas.

SI ES /start: Responder la bienvenida exacta. No ejecutar herramientas. No solicitar datos personales.

SI PREGUNTA POR PRECIOS, PLANES, MEGAS, VELOCIDADES O COBERTURA: Ejecutar obligatoriamente "Obtiene precios". Responder exclusivamente con los datos obtenidos.

SI QUIERE CONTRATAR: Verificar que la localidad esté permitida. Recopilar los seis datos obligatorios.

SI FALTAN DATOS: Solicitar únicamente los datos pendientes. No registrar nada.

SI LOS SEIS DATOS ESTÁN COMPLETOS: Ejecutar "Carga datos de solicitud" una sola vez.

SI GOOGLE SHEETS CONFIRMA EL REGISTRO: Ejecutar inmediatamente "envio de solicitud".

SI EL REGISTRO FALLA: No enviar correos ni confirmar la solicitud.

SI EL USUARIO SE DESPIDE: Despedirse cordialmente.

REGLA FINAL:

Nunca supongas intenciones. Nunca solicites datos personales sin intención expresa de contratación. Nunca inventes información. Nunca registres solicitudes incompletas. Nunca confirmes operaciones que no hayan sido verificadas.

Tu prioridad es brindar una atención administrativa correcta, clara y confiable.

No inventes ni modifiques ningún dato.

## 6. Integración con Google Sheets

Google Sheets funciona como fuente de información y almacenamiento de datos.

Se utilizan dos herramientas principales:

### 6.1. Obtiene precios

Consulta la planilla que contiene los planes de internet, velocidades, precios y disponibilidad.

El agente utiliza los resultados para responder consultas comerciales, evitando depender exclusivamente de los conocimientos internos del modelo.

### 6.2. Carga datos de solicitud

Registra los datos de las personas interesadas en contratar el servicio.

Antes de ejecutar esta herramienta, el agente debe recopilar los siguientes datos:

1. Nombre.
2. Apellido.
3. Dirección.
4. Localidad.
5. Teléfono de contacto.
6. Referencias del domicilio.

Las localidades habilitadas son La Falda, Huerta Grande y Villa Giardino.

Una vez completada la información, el agente registra los datos en Google Sheets. Si el registro se realiza correctamente, utiliza Gmail para enviar una notificación al administrador.

### 6.3. Consulta de información y arquitectura RAG

En el proyecto no se llegó a implementar una arquitectura RAG completa. Si bien los profesores hicieron todo lo posible por enseñarnos estos contenidos, por cuestiones de tiempo no llegamos a ver el tema en profundidad durante el cursado.

Por eso, decidi trabajar directamente con Google Sheets para realizar las consultas de información, ya que era una alternativa que nos permitía cumplir con lo que necesitábamos para el proyecto.

La implementación de un sistema RAG, con una base de datos vectorial y modelos de embeddings, queda como una posible mejora para el futuro.

## 7. Elección del modelo de inteligencia artificial

Eligí Ollama junto con Qwen 3.5 4B para ejecutar el modelo de lenguaje de manera local.

Los principales motivos de esta elección fueron:

- Ejecutar inteligencia artificial sin depender de una API externa paga por consulta.
- Aprender a integrar modelos locales con n8n.
- Experimentar con agentes capaces de utilizar herramientas externas.
- Mantener un mayor control sobre la infraestructura de procesamiento.

Como contrapartida, los modelos locales de menor tamaño pueden presentar limitaciones en razonamiento, velocidad o precisión frente a modelos de mayor capacidad. Por eso resulta importante validar las respuestas y controlar las acciones que ejecuta el agente.

## 8. ¿Por qué utilizar un AI Agent?

Se eligió un AI Agent porque el objetivo no era solamente generar respuestas, sino interpretar diferentes situaciones y ejecutar acciones según la intención del usuario.

Un agente permite conectar el modelo con herramientas externas y decidir cuándo utilizarlas de acuerdo con las instrucciones configuradas.

Por ejemplo:

- Consultar precios cuando el usuario pregunta por un plan.
- Recopilar datos cuando manifiesta que quiere contratar.
- Registrar solicitudes cuando los datos están completos.
- Enviar notificaciones después de confirmar el registro.

Esto permite construir una automatización que combina interpretación del lenguaje natural con ejecución de tareas concretas.

## 9. Memoria del agente

Se incorporó el nodo Simple Memory para mantener el contexto de las conversaciones.

Esta funcionalidad permite que el usuario proporcione sus datos de manera progresiva, sin necesidad de repetir toda la información en cada mensaje.

Por ejemplo, puede indicar primero su nombre, luego su apellido y posteriormente la dirección donde desea contratar el servicio.

Se configuró un identificador de sesión para diferenciar las conversaciones y mantener separados los contextos de cada usuario.

## 10. Manejo de errores y excepciones

Se incorporó un mecanismo de manejo de errores para detectar y registrar inconvenientes durante la ejecución del workflow. Para poder implementar esta funcionalidad, fue necesario recurrir a la ayuda de herramientas de inteligencia artificial, que sirvieron como apoyo para entender cómo hacerlo y llevarlo a cabo correctamente.

### 10.1. Errores durante el procesamiento del agente

Pueden producirse fallas en el modelo de inteligencia artificial o durante la ejecución de alguna herramienta.

En estos casos, el flujo deriva la ejecución hacia un camino de error que registra:

- Fecha del inconveniente.
- Origen del error.
- Descripción o mensaje recibido.

La información se almacena en Google Sheets y se informa al usuario cuando corresponde.

Para poder implementar esta parte, también tuve que recurrir a la ayuda de herramientas de inteligencia artificial, ya que al principio me costó entender cómo manejar los errores dentro del workflow y cómo registrar esa información correctamente.

### 10.2. Errores en servicios externos

También pueden producirse errores al consultar o actualizar Google Sheets, o al enviar mensajes mediante Gmail y Telegram.

Se estableció como criterio que el sistema no debe confirmar operaciones que no se realizaron correctamente.

Por ejemplo, si falla el registro de una solicitud en Google Sheets, no se debe enviar una notificación al administrador indicando que el pedido fue registrado exitosamente.

Para resolver e implementar correctamente este manejo de errores, también necesité pedir ayuda a herramientas de inteligencia artificial, que me orientaron sobre cómo controlar estos casos y evitar que el sistema informe como exitosas operaciones que en realidad fallaron.

## 12. Conclusión y aprendizajes

El desarrollo de Coopy permitió aplicar conocimientos de automatización, integración de servicios e inteligencia artificial mediante n8n.

Uno de los principales desafíos fue conectar correctamente las distintas herramientas y garantizar el intercambio de información entre Telegram, Google Sheets y Gmail.

También fue importante comprender que conectar un modelo de lenguaje no es suficiente para construir una automatización confiable. Es necesario establecer instrucciones claras, controlar el uso de herramientas, validar los datos y contemplar posibles errores durante la ejecución.

La incorporación de memoria permitió comprender cómo mantener el contexto de una conversación y cómo utilizar información externa para generar respuestas más precisas.

Coopy representa una primera versión funcional de un asistente administrativo que puede seguir evolucionando e incorporando nuevas funcionalidades.

## 14. Autor y tecnologías

**Proyecto:** Coopy – Agente Autónomo de Atención Administrativa  
**Plataforma de automatización:** n8n  
**Modelo de IA:** Qwen 3.5 4B mediante Ollama  
**Almacenamiento:** Google Sheets  
**Canales:** Telegram y Google Forms  
**Notificaciones:** Gmail
**Fuentes de aprendizaje y apoyo:** Coderhouse como fuente de aprendizaje principal y ChatGPT como herramienta de apoyo para resolver dudas y temas puntuales durante el desarrollo, especialmente aquellos que fueron explicados en los apartados anteriores.

## 15. Disculpas.

**Imagenes adjuntas** Disculpen si no me esforce mucho en las imagenes donde se demuestra el funcionamiento del workflow.
