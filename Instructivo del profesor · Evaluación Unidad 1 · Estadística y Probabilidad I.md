# Instructivo del profesor · Evaluación de la Unidad 1

Estadística y Probabilidad I · CCH Oriente, UNAM · Nov 30, 2026 · @Mike Rivers

## Qué es el examen

El archivo **Evaluacion\_Unidad1\_Estadistica.html** aplica un examen de 15 reactivos de opción múltiple, con 5 opciones cada uno, sobre la Unidad 1 de Estadística y Probabilidad I. Funciona sin internet y sin instalar nada: se abre con doble clic en cualquier navegador actualizado (Chrome, Edge o Firefox).

- **Banco:** 45 reactivos, 9 por cada uno de los 5 temas de la unidad. Los datos numéricos se generan al azar, así que dos alumnos casi nunca reciben los mismos números.
- **Cada examen:** 3 reactivos por tema, elegidos al azar. Las 5 opciones de cada reactivo se barajan para cada alumno (algoritmo de Fisher-Yates).
- **Situaciones:** distintas de los problemas resueltos en las secuencias, pero del mismo tipo (Cablebús, tortillerías de Iztapalapa, horas de sueño, básquetbol, batería del celular, Metro, entre otras).
- **Distractores:** construidos a partir de los errores frecuentes registrados en las secuencias, como usar F\_i en lugar de F\_(i−1), dar la posición ℓ como valor del cuantil o dividir entre N en lugar de n − 1.
- **Enfoque:** además de cálculo, hay reactivos de reversibilidad (dato faltante), flexibilidad (transformaciones de los datos), lectura de gráficos y juicio crítico (sesgos e inferencia informal prudente).
- **Calificación:** 10 × aciertos / 15, con dos decimales. Las preguntas sin responder cuentan como incorrectas.

## Antes de aplicar

Cambia las claves antes de compartir el archivo: las que trae de fábrica aparecen en este instructivo.

1. Abre el archivo con un editor de texto (Bloc de notas, Notepad++ o Visual Studio Code), no con el navegador.
2. Busca el bloque **CONFIGURACIÓN DEL DOCENTE**, al inicio del `<script>` (usa Ctrl + F).
3. Cambia solo el texto entre comillas o el número de cada línea de la tabla.
4. Guarda el archivo con codificación UTF-8 (es la opción predeterminada en esos editores).
5. Ábrelo en el navegador y presenta un intento de prueba con un número de cuenta ficticio, por ejemplo 999999999.
6. Entra al panel docente y usa **Restablecer todos sus intentos** para borrar esa prueba.

| Línea | Valor de fábrica | Para qué sirve |
| --- | --- | --- |
| `CLAVE_PROFESOR` | `CCH-ESTAD-2026` | Clave que dictas en el aula para iniciar el examen. Puedes usar una por grupo o turno, p. ej. `512-MATUTINO`. |
| `CLAVE_ADMIN` | `ADMIN-MARE-2026` | Clave del botón «Acceso Docente / Gestión». No la compartas. |
| `MAX_INTENTOS` | `2` | Oportunidades por número de cuenta en cada computadora. |
| `TIEMPO_LIMITE_MIN` | `0` | 0 = sin límite. Con 90, por ejemplo, el examen se envía solo a los 90 minutos. |
| `GRUPOS` | 501 a 520 y 701 a 720 | Grupos que aparecen en el selector. |
| `FORMS_URL` | "" (vacío) | Vínculo rellenado previamente de tu formulario de Microsoft Forms. Si está vacío, no aparece el botón «Enviar mi resultado (Forms)». Ver la sección Recibir los resultados con Microsoft Forms. |

Las claves no distinguen mayúsculas de minúsculas.

**Cómo distribuirlo.** Comparte el archivo `.html` por Teams, Classroom o USB, o cópialo en el escritorio de las computadoras del laboratorio. También puede publicarse como página (por ejemplo, en GitHub Pages); en ese caso, cada alumno debe usar siempre el mismo navegador y la misma computadora para que se respete el control de oportunidades.

**Celulares.** En Android, un archivo `.html` abierto desde Descargas, Teams o Drive no ejecuta el examen: los botones no responden y aparece un aviso rojo. Para aplicarlo en celulares, publícalo como página web y comparte el enlace (sección **Publicar el examen en línea con GitHub Pages**). En computadoras basta con abrir el archivo con doble clic.

**Revisa un examen antes de aplicarlo.** En el panel docente, el botón **Ver un examen de muestra con respuestas** genera un examen al azar con la respuesta correcta marcada y el procedimiento. Cada vez que lo pulses verás otra combinación.

## Publicar el examen en línea con GitHub Pages

Para aplicar el examen en celulares, publícalo como página web gratuita y comparte el enlace. La versión actual está en **https://impmare2027.github.io/segunda\_evaluacion/**.

**1. Crea el repositorio** (solo la primera vez)

1. Entra a github.com con tu cuenta y pulsa **+ → New repository**.
2. Escribe un nombre corto y sin espacios, por ejemplo `segunda_evaluacion`. La descripción es opcional.
3. En **Choose visibility** elige **Public**: con una cuenta gratuita, GitHub Pages solo funciona con repositorios públicos.
4. Deja **Add README** en Off, **No .gitignore**, **No license** y el hash **SHA-1**. Pulsa **Create repository**.

**2. Prepara el archivo**

1. Cambia `CLAVE_PROFESOR` y `CLAVE_ADMIN` con el Bloc de notas (sección Antes de aplicar). En un repositorio público, cualquiera puede leer el código.
2. Cambia el nombre del archivo a `index.html`. Con otro nombre, el enlace no abre el examen directamente.

**3. Sube el archivo**

1. En la página del repositorio, dentro de **Quick setup**, pulsa el enlace **uploading an existing file**.
2. Arrastra `index.html` al recuadro (o pulsa **choose your files**) y espera a que aparezca su nombre.
3. Pulsa **Commit changes**.

**4. Activa la página**

1. Pulsa **Settings** (el engrane de la barra superior del repositorio) y, en el menú izquierdo, **Pages** (sección «Code and automation»).
2. En **Source** deja **Deploy from a branch**; en **Branch** elige **main** y la carpeta **/(root)**. Pulsa **Save**.
3. Espera de 1 a 3 minutos y recarga. Arriba aparecerá **«Your site is live at…»** con el botón **Visit site**.

**5. Comparte el enlace**

- El enlace tiene la forma `https://usuario.github.io/repositorio/`. En tu caso: **https://impmare2027.github.io/segunda\_evaluacion/**.
- No compartas la dirección `github.com/…/blob/main/index.html`: esa muestra el código, no el examen.
- Publícalo en el chat o en una tarea de Teams o Classroom, escríbelo en el pizarrón o muéstralo como código QR (en Edge: clic derecho en la página → «Crear código QR para esta página»).
- Pide que lo abran en Chrome o Edge en una ventana normal, no dentro de la app de Teams, y dicta la clave solo cuando todos estén listos.
- Antes de cada aplicación, pruébalo en tu celular con una cuenta ficticia (por ejemplo, 999999999) y borra ese intento en el panel docente con **Restablecer todos sus intentos**.

**6. Cambia la clave o actualiza el examen**

- **Cambiar una clave:** abre `index.html` en el repositorio, pulsa el lápiz, busca la clave con Ctrl + F, cámbiala y pulsa **Commit changes**. La página se actualiza sola en uno o dos minutos.
- **Reemplazar el examen:** sube un nuevo `index.html` con **Add file → Upload files**; sustituye al anterior.
- **Quitar copias:** borra del repositorio cualquier otra copia del examen, como `Evaluacion_Unidad1_Estadistica….html`. Ábrela, pulsa **…** y elige **Delete file**; si no, quedaría disponible con otro enlace.

**Cómo funciona en línea**

- Cada celular o navegador guarda sus propias dos oportunidades. Si un alumno cambia de teléfono, empieza de nuevo; cada resultado lleva fecha, hora e intento, así que puedes detectarlo.
- El panel docente de tu aparato solo ve los intentos hechos en ese aparato. Para reunir los resultados usa Microsoft Forms (siguiente sección); el código de respaldo queda como alternativa.
- Si el enlace muestra «404», espera unos minutos y recarga. Si sigue igual, revisa que el archivo se llame exactamente `index.html` y que Pages esté en la rama **main**.

## Recibir los resultados con Microsoft Forms

En el celular, el alumno no tiene que enviar ningún archivo. Al terminar toca **📨 Enviar mi resultado (Forms)**; se abre tu formulario con sus datos ya escritos y solo pulsa **Enviar**. Se configura una sola vez.

**1. Crea el formulario**

1. Entra a forms.office.com con tu cuenta institucional y pulsa **Nuevo formulario** (no «Nuevo cuestionario»). Ponle un título, por ejemplo «Resultados · Evaluación Unidad 1».
2. Agrega estas 10 preguntas, en este orden, todas de tipo **Texto** y obligatorias:

| Pregunta (título sugerido) | Tipo | Palabra clave para el vínculo |
| --- | --- | --- |
| Número de cuenta | Texto | CUENTA |
| Apellidos | Texto | APELLIDOS |
| Nombre(s) | Texto | NOMBRES |
| Grupo | Texto | GRUPO |
| Intento | Texto | INTENTO |
| Aciertos | Texto | ACIERTOS |
| Calificación | Texto | CALIFICACION |
| Tiempo (min) | Texto | TIEMPO |
| Fecha y hora | Texto | FECHA |
| Código de verificación | Texto con **Respuesta larga** activada | RESULTADO |

Usa **Texto** también para el grupo, no una pregunta de opción. El código de verificación mide unos 600 caracteres; por eso necesita respuesta larga.

**2. Decide quién puede responder**

En **… → Configuración**, con «Solo las personas de mi organización pueden responder» el alumno debe iniciar sesión con su cuenta institucional y Forms registra quién respondió. Con «Cualquiera puede responder» no pide inicio de sesión. No actives «Una respuesta por persona»: cada alumno tiene dos intentos.

**3. Obtén el vínculo rellenado previamente**

1. Pulsa **…** (arriba a la derecha) y elige **Obtener vínculo rellenado previamente** (en inglés, *Get Pre-filled URL*).
2. Activa **Habilitar respuestas rellenadas previamente** (*Enable pre-filled answers*).
3. En cada pregunta, escribe como respuesta su palabra clave de la tabla, en mayúsculas: CUENTA, APELLIDOS, NOMBRES…
4. Al final, pulsa **Obtener vínculo rellenado previamente** y copia el vínculo.

**4. Pégalo en el examen**

1. En GitHub, abre `index.html`, pulsa el lápiz y busca `FORMS_URL` con Ctrl + F (en la computadora, lo mismo con el Bloc de notas).
2. Pega el vínculo entre las comillas: `const FORMS_URL = "https://forms.office.com/…";`. Pulsa **Commit changes**.
3. Espera uno o dos minutos y abre el examen. En **Acceso Docente / Gestión**, la tarjeta **Formulario de Microsoft Forms** debe decir «Todos los campos se detectaron».
4. Pulsa **Abrir enlace de prueba**: verás el formulario lleno con datos ficticios (cuenta 999999999). No lo envíes, o borra después esa respuesta en Forms.

**5. Recoge y verifica los resultados**

1. En Forms, abre **Respuestas** y pulsa **Abrir resultados en Excel**. Tendrás una fila por intento con cuenta, nombre, grupo, intento, aciertos y calificación.
2. Las respuestas prellenadas se pueden editar antes de enviarse. Para comprobar que nadie cambió su calificación, copia completa la columna **Código de verificación** y pégala en **Acceso Docente / Gestión → Importar códigos de respaldo o columna RESULTADO de Forms → Importar**.
3. El panel lista la calificación verificada de cada código. Si no coincide con la del Excel, el alumno la modificó; si el código fue alterado, el panel lo rechaza.
4. Después puedes pulsar **Descargar CSV consolidado** para obtener el detalle de cada reactivo: letra elegida, letra correcta y resultado.

Si un alumno cerró la pantalla sin enviar el formulario, puede volver a abrir el enlace del examen en el mismo celular e ingresar con sus datos: la tabla de sus intentos tiene el botón **Enviar mi resultado (Forms)**.

## Día de la aplicación

Calcula alrededor de 60 a 80 minutos por intento; el examen no tiene límite de tiempo salvo que lo configures.

1. Comparte el enlace del examen (o el archivo, si se aplica en computadoras) y pide que lo abran en Chrome o Edge, en una ventana normal: no en modo incógnito ni dentro de la app de Teams.
2. Comparte el instructivo del alumno o repasa sus puntos principales.
3. Escribe o dicta la clave de acceso solo cuando todos estén listos.
4. Cada alumno escribe apellidos, nombre(s), grupo y número de cuenta de 9 dígitos. El sistema los pasa a mayúsculas.
5. Antes de iniciar, la pantalla le indica «Oportunidad 1 de 2» o «Oportunidad 2 de 2 (último intento)».
6. Durante el examen puede consultar el **Formulario Oficial Unidad 1** desde la barra superior; solo contiene fórmulas.
7. Al enviar, ve su calificación, el desglose por tema y la revisión de cada reactivo, y se descarga su CSV.
8. Pide que suba el CSV a la tarea de Teams o Classroom antes de salir; desde el celular, que toque «Enviar mi resultado (Forms)» y pulse Enviar en el formulario.

**Recomendaciones**

- Que cada alumno use la misma computadora y el mismo navegador para sus dos intentos.
- Permite calculadora científica, lápiz y papel; la revisión final muestra el procedimiento de cada reactivo.
- Si una computadora se apaga o se cierra la pestaña, el alumno vuelve a ingresar con sus mismos datos y continúa el mismo examen con sus respuestas guardadas.
- Para el segundo intento, el alumno recibe otra versión elegida al azar.

## Control de las dos oportunidades

Un intento cuenta desde que el alumno pulsa **Comenzar**, no desde que lo envía; así, cerrar la ventana no sirve para obtener otra versión.

| Situación al ingresar | Qué ve el alumno |
| --- | --- |
| Sin intentos | «Oportunidad 1 de 2» y el botón para comenzar. |
| Un intento concluido | Su calificación anterior, «Oportunidad 2 de 2 (último intento)» y una versión nueva. |
| Intento en curso | Aviso de intento en curso; continúa el mismo examen con sus respuestas. |
| Dos intentos concluidos | Acceso bloqueado, resumen de ambos intentos y botones para volver a descargar sus CSV o copiar sus códigos. |

Si el alumno escribe un número de cuenta ya registrado con otro nombre, el sistema le muestra un aviso para que lo comunique; ese caso también quedará visible en el CSV.

**Límites que debes conocer**

- Los registros se guardan en el almacenamiento local del navegador (`localStorage`) de cada computadora. Si el alumno cambia de computadora o de navegador, empieza otra vez con 2 oportunidades.
- Borrar los datos de navegación o usar modo incógnito también borra el registro.
- Las claves pueden leerse en el código fuente del archivo. Para un examen en el aula con supervisión es suficiente; para un examen de alto riesgo conviene una plataforma con servidor.
- Comparar el CSV consolidado con las entregas de Teams o Classroom permite detectar intentos de más: cada fila trae la fecha, la hora y el número de intento.

## Panel docente

Se abre con el enlace discreto **Acceso Docente / Gestión** de la esquina inferior derecha y la clave `CLAVE_ADMIN`. Solo muestra los registros guardados en esa computadora.

| Función | Qué hace |
| --- | --- |
| Resumen y tabla | Cuentas registradas, intentos concluidos y en curso; calificación, aciertos y fecha de cada intento. |
| Descargar CSV consolidado | Un archivo con una fila por intento de todos los alumnos de esa computadora: `Eval_U1_Consolidado_AAAAMMDD_HHMM.csv`. |
| Ver un examen de muestra | Genera un examen al azar con la respuesta correcta y el procedimiento. No se guarda. |
| Cancelar intento en curso | Para un alumno cuyo intento quedó abierto por una falla; ese intento deja de contar. |
| Eliminar el último intento | Borra el intento más reciente de una cuenta y le devuelve esa oportunidad. |
| Restablecer todos sus intentos | Borra por completo el registro de una cuenta. |
| Importar códigos de respaldo | Agrega al consolidado los resultados que los alumnos te envíen como código; rechaza los alterados y no duplica los repetidos. |

Las tres acciones de gestión piden confirmación y no se pueden deshacer. Descarga antes el CSV consolidado y úsalas solo ante una falla técnica comprobada.

## Recolección y consolidación de resultados

En celulares, la vía para reunir los resultados es Microsoft Forms (sección Recibir los resultados con Microsoft Forms). En computadoras hay además tres vías; la más práctica es que cada alumno suba su CSV a una tarea de Teams o Classroom.

1. **CSV individual.** Se descarga solo al enviar el examen, con el nombre `Eval_U1_[Cuenta]_[Grupo]_Intento[1 o 2].csv`, por ejemplo `Eval_U1_320123456_512_Intento1.csv`.
2. **CSV consolidado.** Desde el panel docente de cada computadora del laboratorio.
3. **Código de respaldo.** Un texto que empieza con `EYP1U1.` y que el alumno copia desde la pantalla de resultados. Lo pegas en el panel docente (uno por renglón) para agregarlo al consolidado. Incluye una verificación que detecta si alguien lo modificó. Es la alternativa cuando no se pudo enviar el formulario de Forms.

**Columnas del CSV** (85 en total; UTF-8 con BOM, así que Excel respeta acentos y Ñ):

| Columna | Contenido |
| --- | --- |
| `Fecha_Hora` | Fecha y hora del envío (AAAA-MM-DD HH:MM:SS). |
| `Numero_Cuenta`, `Apellidos`, `Nombres`, `Grupo` | Datos del alumno, en mayúsculas. |
| `Intento` | 1 o 2. |
| `Aciertos`, `Total_Reactivos`, `Calificacion_10` | Por ejemplo 11, 15 y 7.33. |
| `Tiempo_Empleado_Min` | Minutos desde que inició hasta que envió. |
| `P1_ID` … `P15_ID` | Clave del reactivo en el banco (B1-01 a B5-09). |
| `P1_Tema` … `P15_Tema` | Tema de la unidad. |
| `P1_Respuesta_Alumno` … | Letra y texto de la opción elegida, o SIN RESPUESTA. |
| `P1_Respuesta_Correcta` … | Letra y texto de la opción correcta. |
| `P1_Resultado` … | 1 si acertó, 0 si no. |

La letra de una opción cambia de un alumno a otro porque las opciones se barajan; por eso el CSV guarda también el texto.

**Unir muchos CSV en Excel.** Guarda todos los archivos descargados de Teams en una sola carpeta. En Excel usa **Datos → Obtener datos → Desde un archivo → Desde una carpeta**, elige la carpeta y pulsa **Combinar y cargar** (los nombres del menú pueden variar ligeramente según la versión). Obtendrás una tabla con una fila por intento.

**Análisis útil.** Con las columnas `Px_ID` y `Px_Resultado` puedes calcular el porcentaje de aciertos por reactivo y por tema, y detectar qué errores fueron más frecuentes para retroalimentar en clase.

## Banco de reactivos

Cada examen toma 3 de los 9 reactivos de cada tema. La clave del reactivo es la que aparece en el CSV y en la revisión final.

| Clave | Reactivo | Habilidad que evalúa | Errores que usan los distractores |
| --- | --- | --- | --- |
| B1-01 | Elementos de un estudio (población, muestra, unidad, variable, dato) | Conceptual | Confundir dato con variable, muestra con población |
| B1-02 | Clasificación por naturaleza (incluye constantes) | Conceptual | Código postal como cuantitativa; constante como variable |
| B1-03 | Nivel de medición | Conceptual | Confundir «discreta» con un nivel de medición |
| B1-04 | Prueba del cambio de unidades (°C a °F) | Reversibilidad | Afirmar «el doble de calor» |
| B1-05 | Técnica de recolección; censo o muestreo | Conceptual | Toda encuesta es muestreo; observación con experimento |
| B1-06 | Sesgo de muestreo | Juicio crítico | El tamaño corrige el sesgo; respuestas sinceras = sin sesgo |
| B1-07 | Tabla de números aleatorios | Procedimiento | No omitir fuera de rango ni repetidos; leer otros dígitos |
| B1-08 | Inferencia informal prudente | Juicio crítico | Generalizar a todo el CCH; afirmar causas |
| B1-09 | Estadística descriptiva o inferencial | Conceptual | Confundir resumen de la muestra con estimación |
| B2-01 | Mediana de datos sin ordenar | Cálculo | No ordenar; dar la posición |
| B2-02 | Media en tabla por valores | Cálculo | Promediar solo x\_i; dividir entre renglones |
| B2-03 | Mediana en tabla por valores | Cálculo | Valor central de la columna x\_i; dar n/2 |
| B2-04 | Resistencia de la mediana | Flexibilidad | Creer que la mediana es sensible y la media resistente |
| B2-05 | Dato faltante con la media | Reversibilidad | Usar n en vez de n + 1 datos; dar el promedio meta |
| B2-06 | Dato faltante con la mediana | Reversibilidad | Dar la mediana; usar el vecino equivocado |
| B2-07 | Transformación lineal de los datos | Flexibilidad | Aplicar solo la suma o solo el producto |
| B2-08 | Punto de equilibrio Σ(x\_i − c) = 0 | Generalización | Elegir mediana, moda o c = 0 |
| B2-09 | Elegir la medida más representativa | Juicio crítico | «La media siempre es la mejor» |
| B3-01 | Media agrupada | Cálculo | Usar límites en vez de marcas; dividir entre clases |
| B3-02 | Mediana agrupada | Cálculo | Usar F\_i en vez de F\_(i−1); dar la marca de clase |
| B3-03 | Moda agrupada | Cálculo | Intercambiar Δ1 y Δ2; dar la marca de clase |
| B3-04 | Sesgo a partir de un histograma | Lectura de gráficos | Invertir el orden de las tres medidas |
| B3-05 | Forma del histograma a partir de las medidas | Reversibilidad | Elegir el sesgo contrario |
| B3-06 | Frecuencia faltante con la media | Reversibilidad | Olvidar que k aumenta n |
| B3-07 | Datos originales contra agrupados | Conceptual | Creer que ambas medias deben coincidir |
| B3-08 | Diagrama de puntos (mediana y media) | Lectura de gráficos | Intercambiar media y mediana; dar la posición |
| B3-09 | Media de dos grupos (ponderada) | Cálculo | Promediar las dos medias |
| B4-01 | Cuartil sin agrupar | Cálculo | No ordenar; posición como valor; sumar d al dato |
| B4-02 | Deciles y percentiles sin agrupar | Cálculo | Multiplicar d por el dato; sumar al dato equivocado |
| B4-03 | Interpretación de una medida de posición | Conceptual | Percentil como calificación o porcentaje de aciertos |
| B4-04 | Cuantil agrupado | Cálculo | Usar F\_i; usar p(n + 1); olvidar L\_i |
| B4-05 | Percentil inverso agrupado | Reversibilidad | Olvidar F\_(i−1) o el factor 100/n |
| B4-06 | Cercas de Tukey y atípicos | Cálculo | 1 RIC o 3 RIC; todo lo mayor que Q3 |
| B4-07 | Lectura de un diagrama de caja | Lectura de gráficos | Porcentaje según el ancho del tramo; rango por RIC |
| B4-08 | Comparación de dos diagramas de caja | Lectura de gráficos | Confundir 75 % y 50 %; comparar mal el RIC |
| B4-09 | Lectura de una ojiva | Lectura de gráficos | Leer la frecuencia de clase en vez de la acumulada |
| B5-01 | Rango con tabla de frecuencias | Cálculo | Restar frecuencias; incluir valores con f = 0 |
| B5-02 | Varianza poblacional | Cálculo | Dividir entre N − 1; dar σ |
| B5-03 | Desviación estándar muestral | Cálculo | Dividir entre n; olvidar la raíz |
| B5-04 | Desviación estándar agrupada | Cálculo | Olvidar f\_i; dividir entre n |
| B5-05 | Interpretación de x̄ ± s | Conceptual | Sumar y restar s² |
| B5-06 | Homogeneidad de dos conjuntos | Juicio crítico | Decidir por el rango o por la media |
| B5-07 | Transformaciones y dispersión | Flexibilidad | Creer que sumar cambia s; escalar s² por k |
| B5-08 | Efecto de un atípico en s y el rango | Flexibilidad | Creer que s no cambia |
| B5-09 | ¿Población o muestra? | Conceptual | Dividir entre n en una muestra |

## Convenciones matemáticas

El examen usa las mismas convenciones que las secuencias de la unidad; las fórmulas se verificaron contra las claves de respuestas de las secuencias.

- **Formato:** punto decimal, resultados con dos decimales, unidades separadas del número (`15 min`, `6.8 °C`) y porcentajes como `45.00 %`.
- **Cuantiles sin agrupar:** ℓ = p(n + 1) e interpolación lineal q = x\_(e) + d(x\_(e+1) − x\_(e)). Es el método de PERCENTIL.EXC de Excel. La guía institucional usa n·p; por eso, si un alumno usa esa convención, su resultado puede no coincidir con las opciones.
- **Cuantiles agrupados:** lugar p·n y q = L\_i + (p·n − F\_(i−1))/f\_i · A.
- **Mediana agrupada:** n/2. **Moda agrupada:** L\_i + Δ1/(Δ1 + Δ2) · A.
- **Dispersión:** población entre N (σ², σ); muestra entre n − 1 (s², s). Cada reactivo indica si los datos son una población o una muestra.
- **Reactivos con media dada:** cuando se da la media para calcular la desviación estándar, su valor es exacto a dos decimales, de modo que redondearla no altera el resultado.

## Problemas frecuentes

| Problema | Solución |
| --- | --- |
| Aparece «Estás viendo el examen dentro de una vista previa» | El archivo se abrió en el visor de Teams, Classroom u otra página. Pide descargarlo y abrirlo con doble clic en Chrome, Edge o Firefox; en el visor no se guardan las oportunidades y la descarga del CSV puede bloquearse. |
| «La clave de acceso es incorrecta» | Revisa guiones y que la clave coincida con `CLAVE_PROFESOR` del archivo que repartiste. |
| Se cerró la ventana a mitad del examen | El alumno vuelve a ingresar con los mismos datos y continúa el mismo intento. |
| Se apagó la computadora y el alumno tuvo que cambiar de equipo | En el equipo original, usa **Cancelar intento en curso**. En el nuevo equipo empezará desde la oportunidad 1; registra el caso. |
| No se descargó el CSV | En la pantalla de resultados, **Descargar CSV de nuevo**. Si el navegador bloquea la descarga, **Ver CSV como texto** permite copiarlo y guardarlo con el Bloc de notas. |
| El alumno perdió su CSV | Que vuelva a ingresar en la misma computadora: verá sus intentos con botones para descargar el CSV y copiar el código. |
| El CSV muestra símbolos raros en Excel | Ábrelo con doble clic o con Datos → Desde texto/CSV eligiendo UTF-8; el archivo ya trae BOM. |
| Aparece «No se pudo guardar en este navegador» | El navegador está en modo privado o bloquea el almacenamiento: cambia a una ventana normal antes de iniciar. |
| Un alumno ingresó con un número de cuenta equivocado | Con el panel docente, usa **Restablecer todos sus intentos** sobre la cuenta equivocada después de descargar el consolidado. |
| Un código de respaldo es rechazado | Debe copiarse completo, desde `EYP1U1.` hasta el final; si se editó una sola letra, la verificación lo rechaza. |
