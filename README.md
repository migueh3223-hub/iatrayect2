# asistente_ia

Biblioteca RIWI - Maqueta solo HTML y CSS

Los estados y recorridos se muestran con controles radio y etiquetas HTML estilizadas mediante CSS;
no se utiliza JavaScript.

## Limitación: 
el campo de texto no procesa preguntas libres y el estado de carga es ilustrativo.

Las preguntas predefinidas permiten recorrer las pantallas.\nEl correo de contacto es ilustrativo y debe reemplazarse por el canal oficial.
Los datos de catálogo son ejemplos.\n

## Exploración con proveedores

En el desarrollo del asistente, se exploró ek desarrollo del asistente con el proveedor de inteligencia aritficial Lovable. Este fue el resultado
https://riwi-biblioteca-viva.lovable.app/

Aqui, el asistente se encuentre en la parte inferior derecha en formato tipo chatbot.

## 1. Resumen de funciones y decisiones

### Uso por varios usuarios

El asistente virtual se desarrolló para atender las consultas de diferentes usuarios de la Biblioteca RIWI. Se busca que cada persona pueda interactuar con el asistente de manera independiente, sin que sus consultas o datos personales sean expuestos a otros usuarios.

Como medida de privacidad, la interfaz incluye una advertencia que recomienda no compartir documentos, contraseñas ni información personal. Además, se contempla que las conversaciones no sean utilizadas para otros fines sin el consentimiento de los usuarios.

### Transparencia sobre el uso de inteligencia artificial

Para garantizar que los usuarios sepan con quién están interactuando, el asistente se identifica claramente como **«Asistente virtual automatizado»**.

También se informa que las respuestas son generadas mediante inteligencia artificial. Esta decisión busca evitar que las personas confundan el asistente con un funcionario de la biblioteca y promover un uso consciente de la herramienta.

## Prevención de información inventada

Para reducir el riesgo de que el asistente presente información incorrecta como si fuera verdadera, se establecieron las siguientes medidas:

- **Uso de fuentes definidas:** las respuestas deben basarse en la información disponible en el banco de conocimiento de la biblioteca.

- **Identificación de fuentes:** cuando el asistente proporciona una respuesta, se busca mostrar la fuente de información y la regla aplicada.

- **Reconocimiento de incertidumbre:** si no cuenta con información suficiente para responder, debe comunicarlo claramente en lugar de inventar datos.

- **Información no verificada:** los datos que no se encuentran disponibles o no pueden comprobarse deben identificarse como no verificados.

- **Derivación a una persona:** cuando una consulta requiere confirmación o intervención humana, el asistente debe recomendar acudir al personal de la biblioteca.

Para las demostraciones se utiliza un catálogo de ejemplo con cuatro registros ficticios, identificados explícitamente como datos de demostración. Estos registros no deben interpretarse como información real de la biblioteca.

## Control humano y responsabilidad

El asistente funciona como una herramienta de orientación y consulta, no como sustituto del personal de la biblioteca. Las decisiones que puedan tener consecuencias importantes para los usuarios deben contar con intervención humana.

Estas decisiones se fundamentan en principios de privacidad, transparencia, consentimiento, equidad y responsabilidad en el uso de inteligencia artificial.

## MEJORAS REALIZADAS DESPUÉS DE REVISAR Y PROBAR LA MAQUETA

1. Se corrigió el recorrido de las consultas para que al seleccionar una pregunta se llegue directamente a su respuesta, en lugar de dejar al usuario en el listado.

2. Se incorporaron nuevas preguntas predeterminadas para ampliar los temas que se pueden consultar:
   - ¿Cómo puedo solicitar un préstamo?
   - ¿Cuántos días puedo tener un libro?
   - ¿Puedo renovar un préstamo?
   - ¿Qué necesito para inscribirme?
   - ¿Tienen libros de programación?

3. Se agregó la opción “Volver a las preguntas” desde las respuestas para facilitar la navegación.

4. Se ajustó el botón de reinicio para regresar al inicio del recorrido.

5. Se revisó la navegación entre los estados para evitar que la vista de carga oculte las demás respuestas.