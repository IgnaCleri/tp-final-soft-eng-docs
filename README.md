# <div align="center"> Presentacion del proyecto final de Ingenieria en Software

<div align="center"> Universidad Nacional De Cordoba  </div>
<div align="center"> Facultad De Ciencias Exactas Fisicas Y Naturales </div>

## Resumen del proyecto 
Sistema de Riego es una propuesta de sistema orientado al riego domestico automatizado de una planta. La idea central del proyecto es construir una solucion integral capaz de observar el estado del entorno, tomar decisiones de riego y ofrecer al usuario una vista clara de lo que ocurre en tiempo real y de lo que ya ocurrio historicamente.

El sistema estara compuesto, a nivel funcional, por un dispositivo de adquisicion y accionamiento, un componente de procesamiento de reglas y decisiones, un almacenamiento historico y un dashboard de visualizacion y control. Su objetivo es mantener condiciones adecuadas de riego a partir de mediciones del suelo y del ambiente, incorporando tambien la posibilidad de intervencion manual.

La propuesta contempla un enfoque automatico basado en umbrales y condiciones climaticas actuales, pero sin perder de vista la necesidad de control directo. Por eso, el sistema combinara decisiones autonomas, riego manual local mediante boton fisico y riego remoto programable desde la interfaz.

## Funcionamiento general
El funcionamiento general del sistema se basa en un ciclo continuo de medicion, analisis, decision y accion. Periodicamente se obtendran datos del estado del suelo y del ambiente, y esas mediciones seran enviadas al sistema para su registro y evaluacion.

Con esa informacion, el sistema decidira si corresponde activar el riego segun reglas definidas a partir de la humedad del suelo, la temperatura ambiente y la humedad ambiente. Si las condiciones indican falta de agua o riesgo de estres para la planta, se activara el mecanismo de riego.

Ademas del modo automatico, existiran dos formas de intervencion manual. La primera sera un boton fisico que permitira disparar un riego inmediato en cualquier momento. La segunda sera una orden remota programada desde el dashboard, capaz de ejecutar un riego en un horario definido sin depender de las condiciones detectadas por los sensores.

El sistema tambien contemplara situaciones de contingencia. Si alguna medicion no resulta confiable o si un sensor presenta fallas, se notificara esa situacion en el dashboard y se mantendra un modo degradado de riego periodico minimo para evitar que la planta quede completamente desatendida.

## Adquisicion de datos 
La adquisicion de datos se apoyara en tres modalidades distintas de entrada, cumpliendo con el requerimiento funcional del proyecto. Estas modalidades seran:

- humedad del suelo;
- temperatura ambiente y humedad ambiente;
- boton fisico de activacion manual.

La humedad del suelo permitira estimar de forma directa la necesidad de riego. La temperatura y la humedad ambiente aportaran contexto para ajustar la decision, ya que una planta no requiere el mismo tratamiento bajo condiciones templadas que bajo calor intenso o ambiente seco. El boton manual funcionara como una entrada explicita de usuario para forzar una accion inmediata.

Se preve que las mediciones se realicen con una frecuencia tentativa de un minuto, dejando abierta la posibilidad de ajustar ese valor mas adelante segun necesidades de precision, consumo o comportamiento observado en las pruebas.

## Métodos de acceso
El sistema ofrecera dos formas principales de acceso a sus funcionalidades. Por un lado, existira un acceso local y fisico mediante el boton de riego manual. Por otro lado, existira un acceso remoto a traves del dashboard, desde donde se podra observar el estado general del sistema y programar acciones de riego.

Desde la perspectiva del usuario, el acceso remoto sera el medio principal para consultar informacion historica, ver el estado en vivo del sistema y conocer los ultimos eventos relevantes. El acceso fisico, en cambio, se pensara como una accion rapida, directa e inmediata frente a una necesidad puntual.

## Arquitectura de comunicacion 
La propuesta seguira una logica de comunicacion desacoplada entre captura, procesamiento, persistencia y visualizacion. Las mediciones del dispositivo seran recibidas por el sistema central, almacenadas para su consulta posterior y utilizadas como base para la toma de decisiones.

El dashboard consumira la informacion procesada y almacenada por el sistema central, tanto para mostrar el estado actual como para recuperar historial de valores y eventos. De esta manera, la interfaz no dependera del dispositivo para consultar datos de dominio, sino del componente responsable de consolidar y gestionar la informacion del sistema.

Tambien se espera que el dashboard pueda reflejar actualizaciones sin recarga manual, de manera que el usuario pueda seguir la evolucion de variables y resultados del sistema en tiempo real o cuasi real.

## Políticas de seguridad
Aunque se trata de un sistema academico y de alcance acotado, se considera importante definir criterios basicos de seguridad y confiabilidad funcional. En primer lugar, no toda medicion sera aceptada automaticamente como valida: el sistema aplicara verificaciones para detectar valores fuera de rango o inconsistentes con el comportamiento esperable del entorno.

Por ejemplo, una lectura extremadamente alta de temperatura, un cambio brusco injustificado entre muestras o un patron repetitivo sospechoso podran interpretarse como datos no confiables. En esos casos, el sistema debera registrar el evento, advertirlo en el dashboard y evitar que una lectura anomala afecte negativamente la decision de riego.

Como politica complementaria, ante fallas o perdida de confiabilidad en sensores relevantes, el sistema no quedara completamente inactivo, sino que pasara a un modo de contingencia con riego periodico minimo para preservar la planta mientras se informa el problema al usuario.

## Hardware propuesto
El hardware propuesto para el proyecto se orienta a un escenario simple de riego domestico para una sola planta. El sistema contara con una unidad de control encargada de recibir lecturas, procesarlas y activar la salida de riego cuando corresponda.

Como elementos funcionales principales se consideran:

- un sensor de humedad del suelo;
- un sensor de temperatura y humedad ambiente;
- un boton para riego manual;
- una salida de control para accionar la bomba de agua;
- una bomba que enviara agua a traves de una manguera hacia una unica planta.

La planta sera regada a traves de una unica linea de riego, por lo que el sistema no contempla en esta etapa manejo de multiples zonas ni distribucion diferenciada.

## Posibles estados del sistema
Desde una mirada funcional, el sistema podra encontrarse en distintos estados operativos segun las condiciones observadas y las acciones en curso.

Entre los estados principales se contemplan:

- monitoreo normal, cuando el sistema recibe y registra mediciones correctamente;
- riego automatico, cuando las reglas de decision determinan que la planta necesita agua;
- riego manual local, cuando el usuario activa el boton fisico;
- riego remoto programado, cuando se ejecuta una orden definida desde el dashboard;
- alerta por medicion no confiable, cuando se detectan datos fuera de rango o inconsistentes;
- modo degradado o de contingencia, cuando falla una fuente de datos importante y se aplica un riego minimo periodico.

Estos estados permiten describir el comportamiento esperado del sistema sin entrar todavia en definiciones de implementacion interna.

## Algoritmos en el Backend
El sistema incorporara al menos tres lineamientos algoritmicos principales para la toma de decisiones y el control funcional.

El primer algoritmo sera el de riego automatico. Su objetivo sera decidir cuando regar a partir de una ponderacion conjunta entre la humedad del suelo, la temperatura ambiente y la humedad ambiente. No se tratara de observar una sola variable de manera aislada, sino de considerar el contexto general para determinar si la planta requiere agua.

El segundo algoritmo sera el de validacion y confiabilidad de mediciones. Este debera detectar valores fuera de rango y tambien lecturas sospechosas por cambios abruptos o patrones anormales. Su finalidad sera evitar que datos erraticos disparen decisiones incorrectas y, al mismo tiempo, informar la situacion al dashboard.

El tercer algoritmo estara vinculado al riego remoto programado. Desde el dashboard se podra definir una accion de riego para un horario determinado, y el sistema debera ejecutarla sin importar las condiciones actuales relevadas por los sensores. Este mecanismo funcionara como una orden manual remota con prioridad operativa.

Como complemento, todos los eventos relevantes deberan quedar registrados historicamente, incluyendo mediciones aceptadas, mediciones descartadas por falta de confiabilidad, activaciones manuales, riegos automaticos y riegos remotos programados.

## Patrones de diseño 
En esta etapa no se profundizara en decisiones de diseño detalladas ni en la aplicacion concreta de patrones. Sin embargo, se reconoce desde ya que la solucion requerira mecanismos claros para desacoplar la propagacion de cambios, encapsular estrategias de decision y organizar responsabilidades entre los componentes del sistema.

Este apartado queda planteado como un espacio de futura formalizacion, a desarrollar cuando se avance sobre el diseño detallado y la arquitectura del proyecto.

## Forntend : Dashboard de control 
El dashboard sera la cara visible del sistema y el principal punto de interaccion remota. Su funcion sera ofrecer una vista clara del estado actual del riego, del comportamiento reciente de los sensores y de los eventos importantes asociados al cuidado de la planta.

Como contenido funcional minimo, el dashboard debera mostrar en vivo:

- humedad del suelo;
- temperatura ambiente;
- humedad ambiente;
- estado actual de la bomba o del riego;
- informacion del ultimo riego realizado.

Ademas, el sistema debera permitir consultar informacion historica tanto en formato grafico como estructurado. Esto incluye la evolucion de las variables ambientales y del suelo, asi como el registro de riegos realizados y otros eventos relevantes.

Respecto del ultimo riego, la interfaz debera exponer al menos la fecha, la hora y los valores de los sensores en el momento en que se produjo. Tambien se contempla la posibilidad de incorporar alertas visibles ante fallas o lecturas no confiables, aunque esto se considera inicialmente como una ampliacion deseable y no como el foco central de la primera version.

## Valor de la idea
La propuesta tiene valor porque aborda un problema concreto y cotidiano mediante una solucion integradora que combina observacion, automatizacion y control. Un sistema de riego domestico inteligente puede ayudar a sostener el cuidado de una planta incluso cuando el usuario no puede supervisarla constantemente.

Desde el punto de vista academico, la idea resulta valiosa porque permite articular de manera natural adquisicion de datos, procesamiento, persistencia historica, visualizacion en vivo y toma de decisiones basada en reglas. Esto genera un caso de estudio completo y coherente para trabajar distintas capas de un sistema de software.

Como posible agregado futuro, se contempla la integracion con una API de clima. Esa ampliacion permitiria considerar pronosticos de lluvia para inhibir el riego durante una jornada en la que se espera precipitacion. Si finalmente la lluvia no ocurre, el propio sistema podria detectarlo posteriormente a partir del estado del suelo y compensar con un riego acorde. Esta extension no forma parte del alcance inicial, pero aporta una linea de crecimiento consistente con la idea general del proyecto.

