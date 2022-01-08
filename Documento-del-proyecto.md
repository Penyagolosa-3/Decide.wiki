El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases. 

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este [[modelo de portada]] para el documento del proyecto y alójelo en su repositorio o en una página del [wiki](https://1984.lsi.us.es/wiki-egc/) de la asignatura.  

Debe ser un documento elaborado en formato [wiki]. 

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el [wiki de la asignatura](https://1984.lsi.us.es/wiki-egc/) o bien en el repositorio del proyecto usando para ello el lenguaje de [markdown](https://guides.github.com/features/mastering-markdown/) que ofrece github. 

Tenga en cuenta los siguientes comentarios generales: 

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo _markdown_

# Apartados del documento 

El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Bellido Zancarrón, Luis Miguel](https://github.com/luibelzan)  | HH | XX | YY | ZZ | II | Descripción breve 
[Díaz Nogales, Daniel](https://github.com/kwertyx)              | HH | XX | YY | ZZ | II | Descripción breve 
[Escobar Ruesga, José Manuel](https://github.com/Jomer1998)     | HH | XX | YY | ZZ | II | Descripción breve 
[Muñiz Valverde, Isaac](https://github.com/isamunbal)           | HH | XX | YY | ZZ | II | Descripción breve 
[Rodríguez Vidosa, Luis](https://github.com/luirodvid)          | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [decide-part-penyagolosa-1](https://github.com/Decide-Part-Penyagolosa-1/Decide): Autenticación y censo
* [decide-part-penyagolosa-2](https://github.com/bencrealc/Decide): Votación y cabina 
* [decide-part-penyagolosa-3](https://github.com/Penyagolosa-3/Decide): Postprocesado y visualización

## Resumen ejecutivo (800 palabras aproximadamente)
Nuestro trabajo consiste en ofrecer nuevas funcionalidades a los subsistemas de postprocesado de una votación y de visualización. El procedimiento de postprocesado consiste en evaluar los resultados de una votación y asignarle una puntuación a los resultados finales, mientras que el módulo de visualización nos permite visualizar el estado de una votación que no comenzada, en curso o finalizada. El proyecto ha sido dividido en 6 propuestas de cambio principales, una por cada miembro del equipo. Las nuevas implementaciones consisten en lo siguiente:
* Paridad de resultados (Postprocesado): este método se encarga de ordenar los resultados teniendo siempre en cuenta que debe haber una proporción entre el 60% y 40% de representación masculina y femenina.
* Sistema d'Hondt (Postprocesado): Sistema d'Hondt es un método para asignar escaños en las listas electorales. Se caracteriza por dividir sucesivamente los totales de los votos obtenidos por los distintos partidos y asignando los escaños a los promedios más altos.
* Algoritmo recuento borda (Postprocesado): proceso electoral, cuyo algoritmo consiste en elegir un número n igual o inferior al número de candidatos. Cada elector hace una lista de n candidatos por orden de preferencia. Al primero de la lista se le atribuyen n puntos, al segundo n - 1 y así sucesivamente, hasta el n de la lista al que se asigna 1 punto. El resultado de cada candidato es la suma de los puntos que haya obtenido. Será elegido el o los candidatos que obtengan mayor número de puntos.
* Mostrar gráficas y estudios de datos (Visualización): Consiste en mostrar gráficamente los resultados de las votaciones para cada una de las distintas opciones permitidas. También se muestra una gráfica donde se pueden observar los resultados de los votos por franjas horarias.
* Mostrar información relevante en tiempo real (Visualización): A la hora de realizar una votación, se realiza un recuento anónimo  a la opción de la votación y esta información es actualizada en vivo en la interfaz de la visualización de una votación que aún no ha terminado.
* Implementar visualizaciones para diferentes plataformas (Visualización): Mostrar los resultados de las votaciones en las plataformas de Telegram y Discord.

### Descripción del sistema (1.500 palabras aproximadamente)
Los subsistemas mejorados por nuestro equipo de trabajo son los módulos de postprocesado, que se encarga de traducir una lista de números a un resultado coherente con el tipo de votación una vez se ha realizado el recuento, y el de visualización, que es el último módulo del sistema Decide y que se encarga de coger los datos obtenidos tras el postprocesado y representarlos de una manera gráfica y entendible. Nuestros incrementos han consistido en implementar 3 nuevas funciones de postprocesado e implementar 3 nuevos tipos de visualización de resultados.

Para el subsistema de postprocesado tanto como para el de visualización nos hemos enfocado principalmente en los componentes "views.py", "models.py" y "test.py". En "views.py" se han implementado las distintas funciones de postprocesado. En "models.py" se ha creado el modelo de VotingCount que se encargaría de contar los votos anónimamente y asignarle una fecha de creación. Por úlitmo, en "test.py" es donde se han implementado las distintas pruebas para comprobar el correcto funcionamiento tanto de las nuevas funcionalidades como de la propia apliación.

En el framework de Django los views.py llevan a cabo el procesamiento de datos y la lógica de negocio, comúnicandose a su vez con los archivos models.py encargados de funcionar como interfaz entre la aplicación y la base de datos.

Cambios en el proyecto:
* Implementar el algoritmo Ley D'Hont
* Implementar método de recuento borda
* Implementar método de paridad
* Implementar visualización de información relevante en tiempo real
* Implementar visualización de gráficas con resultado de las votaciones
* Implementar visualización de resultados en diferentes plataformas (Discord y Telegram)

**Algoritmo Ley D'Hont**
`    def dhondt(self, options, seats):`

        `"""`
            `* Definicion: Asigna escaños en las listas electorales`
            `* Entrada: Json de la votación asignando los escaños según corresponda`
            `* Salida: Lista de la opciones ordenadas según el número de escaños que posean,`
            `de mayor a menor`
        `"""`

        `#Para cada opcion se le añaden escaños`
        `for opt in options:`
            `opt['postproc'] = 0`

        `#Para asignar escaños, se realiza la división entre los vosotros que tiene cada opción y los escaños (inicialmente se divide entre 1)`
        `#El mayor cociente se lleva el escaño`
        `for i in range(seats):`
            `max(options, `
                `key = lambda x : x['votes'] / (x['postproc'] + 1.0))['postproc'] += 1`

        `#Se ordenan las opciones según los escaños`
        `options.sort(key=lambda x: -x['postproc'])`
        `out = options`

        `a = len(options)-1`
        `b = 0`
        `c = True`

        `while b < a:`
            `if(options[b]['votes'] == options[b+1]['votes'] and options[b]['votes'] == 0):`
                `c = True`
            `else:`
                `c=False`
                `break`
            `b = b+1`
        
        `if(seats == 0):`
            `out = {'message': 'Los escaños son insuficientes'}`
        `elif(c == True):`
            `out = {'message': 'No hay votos'}`
        `elif(len(options) < 2):`
            `out = {'message': 'No hay opciones suficientes'}`

        `return out`

**Método de recuento borda**

**Método de paridad**

**Visualización de información en tiempo real**

**Visualización de gráficas con resultado de las votaciones**

**Visualización de resultados en diferentes plataformas**

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 


### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega