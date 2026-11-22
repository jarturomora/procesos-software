# Solución de la Actividad 1: Consulta de precios de carburantes en España

## 1. Alcance y supuestos

La solución propuesta permite consultar los precios publicados por las estaciones de servicio españolas a partir del [conjunto de datos del Ministerio para la Transición Ecológica y el Reto Demográfico](https://geoportalgasolineras.es/geoportal-instalaciones/DescargarFicheros). La información puede visualizarse como una lista o sobre un mapa interactivo.

Se considera **usuario** a cualquier persona que accede al servicio; no necesita registrarse. La **fuente oficial de datos** es un sistema externo. Cuando esa fuente no está disponible, la aplicación puede mostrar la última copia válida almacenada, indicando claramente su fecha de actualización.

## 2. Requisitos funcionales

| ID | Nombre | Descripción |
| --- | --- | --- |
| RF-01 | Obtener datos oficiales | El sistema recuperará de la fuente oficial la última información disponible de las estaciones de servicio y de sus precios. |
| RF-02 | Seleccionar carburante | El sistema permitirá seleccionar el tipo de carburante cuyo precio se desea consultar. |
| RF-03 | Consultar en lista | El sistema mostrará las estaciones encontradas en una lista con, al menos, nombre o rótulo, dirección, localidad, precio del carburante seleccionado y fecha de actualización. |
| RF-04 | Consultar en mapa | El sistema representará las estaciones encontradas mediante marcadores en un mapa interactivo y permitirá desplazarse y cambiar el nivel de zoom. |
| RF-05 | Buscar y filtrar | El sistema permitirá buscar o filtrar estaciones por provincia, municipio, código postal, rótulo, tipo de carburante y rango de precios. |
| RF-06 | Consultar detalle | El sistema permitirá abrir el detalle de una estación para consultar su dirección, ubicación, horario, productos disponibles, precios y fecha de actualización, siempre que dichos datos estén disponibles en la fuente. |
| RF-07 | Localizar estaciones cercanas | Con autorización expresa del usuario, el sistema obtendrá su ubicación, mostrará las estaciones próximas y permitirá ordenarlas por distancia. |
| RF-08 | Informar sobre la vigencia de los datos | El sistema mostrará la fecha y hora de la última actualización y avisará cuando esté utilizando una copia almacenada debido a que la fuente oficial no está disponible. |

## 3. Requisitos no funcionales

| ID | Categoría | Descripción verificable |
| --- | --- | --- |
| RNF-01 | Rendimiento | El 95 % de las consultas de lista y mapa deberá mostrar una primera respuesta en un máximo de 2 segundos, medidos con hasta 500 usuarios concurrentes y excluyendo el tiempo de respuesta de la fuente externa durante una actualización. |
| RNF-02 | Disponibilidad | El servicio deberá alcanzar una disponibilidad mensual mínima del 99,5 %, excluidas las ventanas de mantenimiento notificadas. |
| RNF-03 | Actualidad de los datos | El sistema comprobará la existencia de nuevos datos al menos cada 30 minutos. Si la copia mostrada supera las 24 horas, presentará una advertencia visible al usuario. |
| RNF-04 | Usabilidad y accesibilidad | La interfaz será adaptable a móvil, tableta y escritorio y cumplirá WCAG 2.2 nivel AA. Toda información ofrecida en el mapa deberá disponer también de una alternativa textual en la lista. |
| RNF-05 | Seguridad | Todas las comunicaciones se realizarán mediante HTTPS. El sistema validará y saneará los datos procedentes de la fuente externa antes de almacenarlos o mostrarlos. |
| RNF-06 | Privacidad | La ubicación del usuario solo se solicitará al ejecutar la búsqueda por proximidad, no se conservará después de la consulta y la aplicación seguirá siendo utilizable si el permiso se deniega. |
| RNF-07 | Compatibilidad | La aplicación será operativa en las dos últimas versiones estables de Chrome, Firefox, Edge y Safari. |
| RNF-08 | Mantenibilidad | Los fallos de descarga, validación y consulta se registrarán con fecha, componente y causa, sin incluir la ubicación precisa del usuario ni otros datos personales. |

## 4. Diagrama de casos de uso

El diagrama utiliza el [soporte nativo para casos de uso disponible desde Mermaid 12.0.0](https://mermaid.js.org/syntax/usecase.html). Esta notación todavía se identifica mediante la palabra clave `usecase-beta`; por ello, un visor basado en una versión anterior de Mermaid puede mostrar el código sin renderizarlo.

![Diagrama de casos de uso](assets/casos-de-uso-actividad-1.png)

Las flechas `include` apuntan al comportamiento reutilizado: toda consulta necesita recuperar precios y todo conjunto recuperado debe validarse. Las flechas `extend` parten del comportamiento opcional y apuntan al caso base: filtrar, abrir un detalle o usar la ubicación no es obligatorio para completar una consulta.

## 5. Trazabilidad entre requisitos y casos de uso

| Caso de uso | Requisitos cubiertos |
| --- | --- |
| CU-01. Consultar precios en lista | RF-02, RF-03, RF-08 |
| CU-02. Consultar precios en mapa | RF-02, RF-04, RF-08 |
| CU-03. Recuperar precios oficiales | RF-01, RF-08 |
| CU-04. Validar datos recibidos | RF-01, RF-08 |
| CU-05. Aplicar búsqueda y filtros | RF-02, RF-05 |
| CU-06. Consultar detalle de estación | RF-06 |
| CU-07. Localizar estaciones cercanas | RF-07 |

## 6. Casos de uso en formato expandido

### CU-01. Consultar precios en lista

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Consultar en formato textual las estaciones y el precio de un carburante. |
| **Actor principal** | Usuario. |
| **Actores secundarios** | Fuente oficial de datos. |
| **Requisitos relacionados** | RF-02, RF-03 y RF-08. |
| **Disparador** | El usuario selecciona la vista «Lista». |
| **Precondiciones** | La aplicación está accesible. No es necesario que el usuario se autentique. |
| **Curso típico** | 1. El usuario accede a la aplicación.<br>2. El sistema muestra el carburante seleccionado por defecto y los criterios de consulta disponibles.<br>3. El usuario selecciona un carburante.<br>4. El sistema ejecuta **CU-03. Recuperar precios oficiales**.<br>5. El sistema ordena inicialmente los resultados por precio ascendente.<br>6. El sistema muestra la lista con el rótulo, dirección, localidad, precio y fecha de actualización de cada estación.<br>7. El usuario recorre la lista o cambia su ordenación. |
| **Cursos alternativos y excepciones** | **A1 — No hay resultados:** en el paso 5 no se encuentran estaciones; el sistema informa de ello y permite cambiar el carburante o los filtros.<br>**A2 — Fuente no disponible:** en el paso 4, CU-03 devuelve la última copia válida; el sistema muestra los resultados junto con una advertencia y su fecha de actualización.<br>**A3 — No existe una copia válida:** el sistema informa de que la consulta no está disponible y ofrece reintentarla. |
| **Postcondiciones** | La lista y la vigencia de sus datos quedan visibles; no se modifica información del sistema. |
| **Relaciones** | Incluye CU-03. Puede ser extendido por CU-05 y CU-06. |

### CU-02. Consultar precios en mapa

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Visualizar geográficamente las estaciones y sus precios. |
| **Actor principal** | Usuario. |
| **Actores secundarios** | Fuente oficial de datos y proveedor cartográfico. |
| **Requisitos relacionados** | RF-02, RF-04 y RF-08. |
| **Disparador** | El usuario selecciona la vista «Mapa». |
| **Precondiciones** | El navegador puede ejecutar el componente cartográfico; la ubicación del usuario no es necesaria. |
| **Curso típico** | 1. El usuario selecciona un carburante y abre la vista «Mapa».<br>2. El sistema ejecuta **CU-03. Recuperar precios oficiales**.<br>3. El sistema centra el mapa en España y representa las estaciones mediante marcadores.<br>4. El sistema muestra el precio seleccionado en cada marcador o en su información asociada.<br>5. El usuario desplaza el mapa o cambia el zoom.<br>6. El sistema actualiza los marcadores del área visible.<br>7. El usuario selecciona un marcador y el sistema muestra un resumen de la estación. |
| **Cursos alternativos y excepciones** | **A1 — Exceso de marcadores:** en el paso 3 el sistema agrupa estaciones cercanas; al aumentar el zoom deshace progresivamente las agrupaciones.<br>**A2 — Servicio cartográfico no disponible:** el sistema informa del problema y ofrece la misma consulta en formato de lista.<br>**A3 — Datos oficiales no disponibles:** se aplica la copia válida descrita en CU-03 y se muestra su antigüedad.<br>**A4 — Estación sin coordenadas válidas:** la estación no se dibuja en el mapa, pero permanece disponible en la vista de lista. |
| **Postcondiciones** | El mapa muestra las estaciones correspondientes a la consulta y la fecha de actualización de los datos. |
| **Relaciones** | Incluye CU-03. Puede ser extendido por CU-05, CU-06 y CU-07. |

### CU-03. Recuperar precios oficiales

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Proporcionar a la consulta el conjunto de precios oficiales más reciente que sea válido. |
| **Actor principal** | Usuario, indirectamente a través de CU-01 o CU-02. |
| **Actor secundario** | Fuente oficial de datos. |
| **Requisitos relacionados** | RF-01 y RF-08. |
| **Disparador** | CU-01 o CU-02 requiere los datos de estaciones y precios. |
| **Precondiciones** | La fuente oficial está configurada; puede existir o no una copia válida almacenada. |
| **Curso típico** | 1. El sistema comprueba la fecha de la copia local válida.<br>2. Si debe actualizarse, solicita la última versión a la fuente oficial.<br>3. La fuente devuelve el conjunto de datos.<br>4. El sistema ejecuta **CU-04. Validar datos recibidos**.<br>5. El sistema almacena de forma atómica la nueva versión válida.<br>6. El sistema entrega los datos y su fecha de actualización al caso de uso solicitante. |
| **Cursos alternativos y excepciones** | **A1 — Copia vigente:** en el paso 1 la copia cumple la política de actualización; el sistema omite los pasos 2 a 5 y la devuelve.<br>**A2 — Fuente no disponible o tiempo agotado:** el sistema registra el fallo y devuelve la última copia válida, marcándola como almacenada.<br>**A3 — Sin copia válida:** si además falla la fuente, el sistema devuelve un error controlado al caso solicitante y permite un reintento posterior.<br>**A4 — Datos nuevos no válidos:** CU-04 rechaza el conjunto; el sistema conserva la versión válida anterior y registra la causa. |
| **Postcondiciones** | Se devuelve una versión identificada y válida, o un error controlado; una actualización fallida nunca sustituye a la última copia válida. |
| **Relaciones** | Es incluido por CU-01 y CU-02. Incluye CU-04. |

### CU-04. Validar datos recibidos

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Evitar que datos incompletos, incoherentes o inseguros se incorporen a las consultas. |
| **Actor principal** | Usuario, indirectamente a través de CU-03. |
| **Actor secundario** | Fuente oficial de datos. |
| **Requisitos relacionados** | RF-01 y RF-08. |
| **Disparador** | CU-03 recibe una nueva versión de la fuente oficial. |
| **Precondiciones** | Se ha descargado un conjunto de datos y se conoce su formato esperado. |
| **Curso típico** | 1. El sistema verifica que el archivo o respuesta puede leerse y que contiene la estructura esperada.<br>2. Comprueba los campos obligatorios de cada registro.<br>3. Normaliza formatos numéricos, textos, fechas y coordenadas.<br>4. Comprueba que los precios, fechas y coordenadas estén dentro de rangos admitidos.<br>5. Descarta duplicados exactos y contabiliza los registros rechazados.<br>6. Verifica que el conjunto supere los umbrales mínimos de integridad configurados.<br>7. Marca la versión como válida y devuelve el resultado a CU-03. |
| **Cursos alternativos y excepciones** | **A1 — Registros aislados incorrectos:** el sistema rechaza esos registros, registra los motivos y acepta el resto si se mantienen los umbrales de integridad.<br>**A2 — Estructura incompatible:** el sistema rechaza la versión completa y notifica el error a CU-03.<br>**A3 — Conjunto vacío o degradación anómala:** el sistema rechaza la versión para impedir que sustituya a una copia válida. |
| **Postcondiciones** | El conjunto queda clasificado como válido o rechazado y existe un resumen trazable de la validación. |
| **Relaciones** | Es incluido por CU-03. |

### CU-05. Aplicar búsqueda y filtros

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Reducir los resultados de una consulta según los criterios del usuario. |
| **Actor principal** | Usuario. |
| **Requisitos relacionados** | RF-02 y RF-05. |
| **Disparador** | Durante una consulta, el usuario abre los filtros o escribe un criterio de búsqueda. |
| **Precondiciones** | CU-01 o CU-02 está en curso y existe un conjunto de datos consultable. |
| **Curso típico** | 1. El sistema muestra los criterios disponibles.<br>2. El usuario indica uno o varios criterios: provincia, municipio, código postal, rótulo, carburante o rango de precios.<br>3. El usuario aplica los criterios.<br>4. El sistema valida los valores introducidos.<br>5. El sistema combina los filtros y busca las estaciones coincidentes.<br>6. Actualiza la lista o el mapa y muestra el número de resultados.<br>7. El sistema conserva los filtros mientras el usuario alterna entre ambas vistas. |
| **Cursos alternativos y excepciones** | **A1 — Criterio no válido:** el rango de precios es incoherente o un valor tiene formato incorrecto; el sistema señala el campo y mantiene la consulta anterior.<br>**A2 — Sin coincidencias:** el sistema muestra cero resultados y permite retirar individualmente los filtros.<br>**A3 — Limpiar filtros:** el usuario solicita eliminar los criterios y el sistema restaura la consulta sin filtros. |
| **Postcondiciones** | La vista activa contiene únicamente las estaciones que cumplen todos los criterios válidos. |
| **Relaciones** | Extiende CU-01 o CU-02 en el punto opcional «aplicar criterios». |

### CU-06. Consultar detalle de estación

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Consultar toda la información disponible de una estación concreta. |
| **Actor principal** | Usuario. |
| **Requisitos relacionados** | RF-06. |
| **Disparador** | El usuario selecciona una estación en la lista o en el mapa. |
| **Precondiciones** | La estación forma parte de los resultados actuales y posee un identificador interno. |
| **Curso típico** | 1. El usuario selecciona una estación.<br>2. El sistema recupera el registro correspondiente de la versión consultada.<br>3. El sistema muestra rótulo, dirección, ubicación, horario, carburantes, precios disponibles y fecha de actualización.<br>4. El usuario revisa la información.<br>5. El usuario cierra el detalle.<br>6. El sistema regresa a la lista o al mapa conservando la posición y los filtros. |
| **Cursos alternativos y excepciones** | **A1 — Campo no disponible:** el sistema muestra «No disponible» sin inventar ni completar el valor.<br>**A2 — Registro retirado tras una actualización:** el sistema informa de que la estación ya no figura en la versión vigente y devuelve al usuario a los resultados actualizados.<br>**A3 — Error de lectura:** el sistema muestra un mensaje recuperable y permite volver a los resultados. |
| **Postcondiciones** | El usuario ha consultado el detalle; la consulta y sus filtros permanecen sin cambios. |
| **Relaciones** | Extiende CU-01 o CU-02 cuando el usuario selecciona una estación. |

### CU-07. Localizar estaciones cercanas

| Campo | Descripción |
| --- | --- |
| **Objetivo** | Mostrar y ordenar las estaciones próximas a la ubicación actual del usuario. |
| **Actor principal** | Usuario. |
| **Actor secundario** | Servicio de geolocalización del navegador o dispositivo. |
| **Requisitos relacionados** | RF-07. |
| **Disparador** | El usuario selecciona «Cerca de mí» en la vista de mapa. |
| **Precondiciones** | CU-02 está en curso; el dispositivo ofrece un mecanismo de geolocalización. |
| **Curso típico** | 1. El sistema explica para qué necesita la ubicación y solicita permiso.<br>2. El usuario concede el permiso.<br>3. El dispositivo devuelve unas coordenadas con su precisión estimada.<br>4. El sistema centra el mapa en esa zona.<br>5. Calcula la distancia aproximada a las estaciones de los resultados.<br>6. Muestra las estaciones cercanas y permite ordenarlas por distancia.<br>7. El sistema descarta la ubicación cuando finaliza la consulta. |
| **Cursos alternativos y excepciones** | **A1 — Permiso denegado:** el sistema no insiste, informa de que la función es opcional y permite introducir manualmente un municipio o código postal.<br>**A2 — Posición no disponible o tiempo agotado:** el sistema informa del problema y mantiene el mapa en su estado anterior.<br>**A3 — Precisión insuficiente:** el sistema avisa de que las distancias son aproximadas y permite volver a solicitar la posición.<br>**A4 — No hay estaciones próximas:** el sistema amplía progresivamente el área o permite modificar los filtros. |
| **Postcondiciones** | Si se obtuvo permiso, el mapa queda centrado y los resultados pueden ordenarse por distancia; la ubicación precisa no se almacena. |
| **Relaciones** | Extiende CU-02 en el punto opcional «usar ubicación actual». |
