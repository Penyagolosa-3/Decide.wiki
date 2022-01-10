## Indicadores del proyecto

https://github.com/Penyagolosa-3/Decide/graphs/contributors

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Bellido Zancarrón, Luis Miguel](https://github.com/luibelzan)  | 67 | 26 | 455 | 2 | 4 | Mostrar gráficas y estudios de datos (Visualización) 
[Díaz Nogales, Daniel](https://github.com/kwertyx)              | 70 | 56 | 567 | 4 | 6 | Mostrar información relevante en tiempo real (Visualización) 
[Escobar Ruesga, José Manuel](https://github.com/Jomer1998)     | 65 | 31 | 331 | 6 | 5 | Algoritmo recuento borda (Postprocesado) 
[Muñiz Valverde, Isaac](https://github.com/isamunbal)           | HH | 34 | 669 | ZZ | 5 | Paridad de resultados (Postprocesado) y Sistema D'Hondt (Postprocesado) 
[Rodríguez Vidosa, Luis](https://github.com/luirodvid)          | 60 | 7 | 154 | 2 | 1 | Implementar visualizaciones para diferentes plataformas (Visualización) 
**TOTAL** | tHH  | tXX | tYY | tZZ | 19 | Incremento 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

## Integración con otros equipos
Decidimos integrarnos con otros dos equipos, debido a que queríamos aspirar la máxima nota posible, y veíamos que podíamos complementar nuestro trabajo con los módulos que implementaban. Los equipos que nos integramos finalmente son los siguientes:
* [decide-part-penyagolosa-1](https://github.com/Decide-Part-Penyagolosa-1/Decide): Autenticación y censo.
* [decide-part-penyagolosa-2](https://github.com/bencrealc/Decide): Votación y cabina.
* [decide-part-penyagolosa-3](https://github.com/Penyagolosa-3/Decide): Postprocesado y visualización.

La integración se ha llevado a cabo en el siguiente [repositorio de GitHub](https://github.com/Decide-part-Penyagolosa/Decide), realizando las comunicaciones más informales mediante un grupo de WhatsApp, y llevando a cabo las reuniones pertinentes a través de un servidor de Discord. Las tareas de integración continua y despliegue se han repartido entre los grupos que nos integrábamos, resultando en el siguiente [despliegue común en Heroku](https://decide-penyagolosa.herokuapp.com/).
El superusuario creado para el despliegue común tiene las siguientes credenciales:

- Usuario: testito
- Correo: zkwertyx@gmail.com
- Contraseña: .Asdasdasd123.

## Resumen ejecutivo
Nuestro trabajo consiste en ofrecer nuevas funcionalidades a los subsistemas de postprocesado de una votación y de visualización. El procedimiento de postprocesado consiste en evaluar los resultados de una votación y asignarle una puntuación a los resultados finales, mientras que el módulo de visualización nos permite visualizar el estado de una votación que no comenzada, en curso o finalizada. El proyecto ha sido dividido en 6 propuestas de cambio principales, una por cada miembro del equipo. Las nuevas implementaciones consisten en lo siguiente:
* Paridad de resultados (Postprocesado): este método se encarga de ordenar los resultados teniendo siempre en cuenta que debe haber una proporción entre el 60% y 40% de representación masculina y femenina.
* Sistema D'Hondt (Postprocesado): Sistema D'Hondt es un método para asignar escaños en las listas electorales. Se caracteriza por dividir sucesivamente los totales de los votos obtenidos por los distintos partidos y asignando los escaños a los promedios más altos.
* Algoritmo recuento borda (Postprocesado): proceso electoral, cuyo algoritmo consiste en elegir un número n igual o inferior al número de candidatos. Cada elector hace una lista de n candidatos por orden de preferencia. Al primero de la lista se le atribuyen n puntos, al segundo n - 1 y así sucesivamente, hasta el n de la lista al que se asigna 1 punto. El resultado de cada candidato es la suma de los puntos que haya obtenido. Será elegido el o los candidatos que obtengan mayor número de puntos.
* Mostrar gráficas y estudios de datos (Visualización): Consiste en mostrar gráficamente los resultados de las votaciones para cada una de las distintas opciones permitidas. También se muestra una gráfica donde se pueden observar los resultados de los votos por franjas horarias.
* Mostrar información relevante en tiempo real (Visualización): A la hora de realizar una votación, se realiza un recuento anónimo  a la opción de la votación y esta información es actualizada en vivo en la interfaz de la visualización de una votación que aún no ha terminado.
* Implementar visualizaciones para diferentes plataformas (Visualización): Mostrar los resultados de las votaciones en las plataformas de Telegram y Discord.

### Descripción del sistema
Los subsistemas mejorados por nuestro equipo de trabajo son los módulos de postprocesado, que se encarga de traducir una lista de números a un resultado coherente con el tipo de votación una vez se ha realizado el recuento, y el de visualización, que es el último módulo del sistema Decide y que se encarga de coger los datos obtenidos tras el postprocesado y representarlos de una manera gráfica y entendible. Nuestros incrementos han consistido en implementar 3 nuevas funciones de postprocesado e implementar 3 nuevos tipos de visualización de resultados.

Para el subsistema de postprocesado tanto como para el de visualización nos hemos enfocado principalmente en los componentes "views.py", "models.py" y "test.py". En "views.py" se han implementado las distintas funciones de postprocesado. En "models.py" se ha creado el modelo de VotingCount que se encargaría de contar los votos anónimamente y asignarle una fecha de creación. Por úlitmo, en "test.py" es donde se han implementado las distintas pruebas para comprobar el correcto funcionamiento tanto de las nuevas funcionalidades como de la propia apliación.

En el framework de Django los views.py llevan a cabo el procesamiento de datos y la lógica de negocio, comúnicandose a su vez con los archivos models.py encargados de funcionar como interfaz entre la aplicación y la base de datos.

Cambios en el proyecto:
* Implementar el algoritmo Ley D'Hondt
* Implementar método de recuento borda
* Implementar método de paridad
* Implementar visualización de información relevante en tiempo real
* Implementar visualización de gráficas con resultado de las votaciones
* Implementar visualización de resultados en diferentes plataformas (Discord y Telegram)

**Algoritmo Ley D'Hondt**
~~~
    def dhondt(self, options, seats):

        """
            * Definicion: Asigna escaños en las listas electorales
            * Entrada: Json de la votación asignando los escaños según corresponda
            * Salida: Lista de la opciones ordenadas según el número de escaños que posean,
            de mayor a menor
        """

        #Para cada opcion se le añaden escaños
        for opt in options:
            opt['postproc'] = 0

        #Para asignar escaños, se realiza la división entre los vosotros que tiene cada opción y los escaños (inicialmente se divide entre 1)
        #El mayor cociente se lleva el escaño
        for i in range(seats):
            max(options, 
                key = lambda x : x['votes'] / (x['postproc'] + 1.0))['postproc'] += 1

        #Se ordenan las opciones según los escaños
        options.sort(key=lambda x: -x['postproc'])
        out = options

        a = len(options)-1
        b = 0
        c = True

        while b < a:
            if(options[b]['votes'] == options[b+1]['votes'] and options[b]['votes'] == 0):
                c = True
            else:
                c=False
                break
            b = b+1
        
        if(seats == 0):
            out = {'message': 'Los escaños son insuficientes'}
        elif(c == True):
            out = {'message': 'No hay votos'}
        elif(len(options) < 2):
            out = {'message': 'No hay opciones suficientes'}

        return out
~~~
* Tests del algoritmo Ley D'Hondt:
~~~
def test_dhondt(self):
        
        data = {
            "type": "DHONDT",
            "seats": 8,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 3 },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1 },
            ]
        }

        expected_result = [
            { "option": "Option 1", "number": 1, "votes": 5, "postproc": 3 },
            { "option": "Option 5", "number": 5, "votes": 5, "postproc": 3 },
            { "option": "Option 3", "number": 3, "votes": 3, "postproc": 1 },
            { "option": "Option 4", "number": 4, "votes": 2, "postproc": 1 },
            { "option": "Option 2", "number": 2, "votes": 0, "postproc": 0 },
            { "option": "Option 6", "number": 6, "votes": 1, "postproc": 0 },
        ]

        data = {
            "type": "DHONDT",
            "seats": 10,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 20 },
                { "option": "Option 2", "number": 2, "votes": 11 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 10 },
                { "option": "Option 5", "number": 5, "votes": 5 },
            ]
        }
        
        expected_result = [
            { "option": "Option 1", "number": 1, "votes": 20, "postproc": 5 },
            { "option": "Option 2", "number": 2, "votes": 11, "postproc": 2 },
            { "option": "Option 4", "number": 4, "votes": 10, "postproc": 2 },
            { "option": "Option 5", "number": 5, "votes": 5, "postproc": 1 },
            { "option": "Option 3", "number": 3, "votes": 0, "postproc": 0 },
        ]
   
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_dhondt_error(self):
        """
            * Definicion: Test negativo que no recibe escaños
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Codigo 200 con mensaje de que no hay escaños suficientes para repartir
        """

        data = {
            "type": "DHONDT",
            "seats": 0,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 1 },
                { "option": "Option 5", "number": 5, "votes": 4 },
                { "option": "Option 6", "number": 6, "votes": 2 },
            ]
        }
         
        expected_result = {
            'message': 'Los escaños son insuficientes'
        }
        
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_dhondt_mal(self):
        """
            * Definicion: Test negativo que no recibe escaños
            * Entrada: Votacion
                - Number: id del partido
                - Option: nombre de la opcion
                - Votes: Numero de votos que recibe en la votación
            * Salida: Codigo 404
        """

        data = {
            "type": "DHONDT",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 1 },
                { "option": "Option 5", "number": 5, "votes": 4 },
                { "option": "Option 6", "number": 6, "votes": 2 },
            ]
        }
           
        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)
~~~
~~~
    def test_dhondt_noVotes(self):
        """
            * Definición: Test negativo que no recibe votos
            * Entrada: Votación
                - Number: id del partido
                - Option: nombre de la opción
                - Votes: Numero de votos que recibe en la votación
            * Salida: Código 200 con los datos de entrada junto con el postprocesado, de forma
            que ningún partido recibe escaños
        """

        data = {
            "type": "DHONDT",
            "seats": 8,
            "options": [
                { "option": "Option 1", "number": 1, "votes": 0 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 0 },
                { "option": "Option 4", "number": 4, "votes": 0 },
                { "option": "Option 5", "number": 5, "votes": 0 },
                { "option": "Option 6", "number": 6, "votes": 0 },
            ]
        }
         
        expected_result = {
            'message': 'No hay votos'
        }
   
        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~

**Método de recuento borda**
~~~
    def groups(self, options):

        """
            * Definición: Agrupa cada opción segun su grupo de votación
            * Entrada: Json de la votación
            * Salida: Diccionario cuya llave son los grupos de votación y el valor listas de opciones
        """

        groups = set()
        grpOptions = {}

        # Obtención de grupos
        for opt in options:
            groups.add(opt["group"])
        
        # Inicialización de lista de opciones
        for group in groups:
            grpOptions[group] = []
        
        # Categorización de opciones por grupo
        for opt in options:
            grpOptions[opt.get("group")].append(opt)
        
        return grpOptions

    
    def borda(self, options):

        """
            * Definicion: Aplica el algoritmo de recuento Borda
            * Entrada: Json de la votación
            * Salida: Lista de candidatos con un nuevo parámetro que supone el valor de sus votos tras aplicar borda
        """

        # Comprobamos que las opciones tienen el atributo groups, habiendo al menos 2 opciones
        if(len(options) < 2):
            res = {'message': 'No hay opciones suficientes para agrupar'}
        elif not 'group' in options[0]:
            res = {'message': 'Los votos no se pueden agrupar'}
        else:
            for opt in options:
                # Añadimos a todas las opciones el atributo 'total'
                opt['postproc'] = 0
        
            #Agrupamos las opciones según el grupo de votación al que pertenezcan
            grp = self.groups(options)
            res = []

            for g in grp:
                #Ordenamos las opciones según el número de votos
                lista = sorted(grp[g], key = lambda x:x["votes"])
                votosTotales = 0

                #Obtenemos la suma todos los votos
                for lis in lista:
                    votosTotales +=  lis["votes"]
                
                contador = 1

                # Se aplica el algoritmo de borda
                for l in lista:
                    puntuacion = votosTotales * contador
                    l['postproc'] = puntuacion
                    res.append(l)
                    contador += 1
                
            # Tras aplicar el algoritmo, se ordenan las opciones según su puntuación total
            res.sort(key=lambda x:x['postproc'], reverse=True)

        return Response(res) 
~~~
* Tests del método de recuento borda:
~~~
    def test_borda(self):
        """
            * Definición: Test que verifica que el algoritmo borda funciona correctamente
            * Entrada: Votación
                - Number: id de la opción
                - Option: Nombre de la opción
                - Votes: Número de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: Los datos de entrada con un nuevo parámetro llamado postproc
            que supone el valor de esa opción tras aplicar el algoritmo
        """        
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 3, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 26, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 9, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 12, "group":"g2" },
                { "option": "Option 2", "number": 5, "votes": 7, "group":"g2" },
                { "option": "Option 3", "number": 6, "votes": 2, "group":"g2" }
            ]
        }
        expected_result = [
                { "option": "Option 2", "number": 2, "votes": 26, "group":"g1", "postproc": 114},
                { "option": "Option 3", "number": 3, "votes": 9, "group":"g1", "postproc": 76},
                { "option": "Option 1", "number": 4, "votes": 12, "group":"g2", "postproc": 63},
                { "option": "Option 2", "number": 5, "votes": 7, "group":"g2", "postproc": 42},
                { "option": "Option 1", "number": 1, "votes": 3, "group":"g1", "postproc": 38},
                { "option": "Option 3", "number": 6, "votes": 2, "group":"g2", "postproc": 21}
                
            ]

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_bordaWrongPath(self):
        """
            * Definición: Test que verifica que obtenemos un not found al realizar
            un post a una página que no existe
            * Entrada: Votación
                - Number: id del partido
                - Option: Nombre de la opción
                - Votes: Número de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: 404, not found
        """        
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 3, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 26, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 9, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 12, "group":"g2" },
                { "option": "Option 2", "number": 5, "votes": 7, "group":"g2" },
                { "option": "Option 3", "number": 6, "votes": 2, "group":"g2" }  
            ]
        }

        response = self.client.post("/postprocesado/", data, format="json")
        self.assertEqual(response.status_code, 404)
~~~
~~~
    def test_bordaNoType(self):
        """
            * Definición: Test donde no se especifica type en el json de entrada
            * Entrada: Votación
                - Number: id del partido
                - Option: Nombre de la opción
                - Votes: Número de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: Los datos de entrada tras aplicarle el type por defecto
            (es decir, la función identity)
        """        
        data = {	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 7, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 8, "group":"g1" }
                ]
        }

        expected_result = [
            { "option": "Option 1", "number": 1, "votes": 10, "group":"g1", "postproc":10},
            { "option": "Option 3", "number": 3, "votes": 8, "group":"g1" , "postproc":8},
            { "option": "Option 2", "number": 2, "votes": 7, "group":"g1" , "postproc":7} 
            ]

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_bordaGrupoUnico(self):
        """
            * Definición: Test donde solo existe un grupo de votación
            * Entrada: Votación
                - Number: id del partido
                - Option: Nombre de la opcion
                - Votes: Número de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: Los datos de entrada con un nuevo parámetro llamado postproc
            que supone el valor de esa opción tras aplicar el algoritmo
        """        
        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 10, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 7, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 8, "group":"g1" }
                 ]
        }

        expected_result = [

                { "option": "Option 1", "number": 1, "votes": 10, "group":"g1", "postproc":75 },
                { "option": "Option 3", "number": 3, "votes": 8, "group":"g1", "postproc": 50},
                { "option": "Option 2", "number": 2, "votes": 7, "group":"g1", "postproc":25}   
            ]

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_bordaNoGroup(self):
        """
            * Definición: Test donde los votos no están agrupados
            * Entrada: Votación
                - Number: id del partido
                - Option: Nombre de la opción
                - Votes: Número de votos que recibe en la votación
            * Salida: Mensaje de error, indicando que no es posible
            agrupar los votos
        """

        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5},
                { "option": "Option 2", "number": 2, "votes": 10},
                { "option": "Option 3", "number": 3, "votes": 7},
                { "option": "Option 1", "number": 4, "votes": 8},
                { "option": "Option 2", "number": 5, "votes": 3},
                { "option": "Option 3", "number": 6, "votes": 2} 
            ]
        }

        expected_result = {'message': 'Los votos no se pueden agrupar'}

        response = self.client.post("/postproc/", data, format="json")
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def test_bordaPos2(self):
        """
            * Definición: Test que verifica que el algoritmo borda funciona correctamente
            con más opciones y más grupos de votación
            * Entrada: Votación
                - Number: id de la opción
                - Option: Nombre de la opción
                - Votes: Número de votos que recibe en la votación
                - Group: Grupo de votación al que pertenece
            * Salida: Los datos de entrada con un nuevo parámetro llamado postproc
            que supone el valor de esa opción tras aplicar el algoritmo
        """        

        data = {
            "type": "BORDA",	
            "options": [
                { "option": "Option 1", "number": 1, "votes": 105, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 453, "group":"g1" },
                { "option": "Option 3", "number": 3, "votes": 242, "group":"g1" },
                { "option": "Option 1", "number": 4, "votes": 67, "group":"g2" },
                { "option": "Option 2", "number": 5, "votes": 23, "group":"g2" },
                { "option": "Option 3", "number": 6, "votes": 45, "group":"g2" },
                { "option": "Option 1", "number": 7, "votes": 230, "group":"g3" },
                { "option": "Option 2", "number": 8, "votes": 334, "group":"g3" },
                { "option": "Option 3", "number": 9, "votes": 234, "group":"g3" }
                
            ]
        }
        expected_result = [
                { "option": "Option 2", "number": 2, "votes": 453, "group":"g1", "postproc":2400},
                { "option": "Option 2", "number": 8, "votes": 334, "group":"g3", "postproc":2394},
                { "option": "Option 3", "number": 3, "votes": 242, "group":"g1", "postproc":1600},
                { "option": "Option 3", "number": 9, "votes": 234, "group":"g3", "postproc":1596},
                { "option": "Option 1", "number": 1, "votes": 105, "group":"g1", "postproc":800},
                { "option": "Option 1", "number": 7, "votes": 230, "group":"g3", "postproc":798},
                { "option": "Option 1", "number": 4, "votes": 67, "group":"g2","postproc":405},
                { "option": "Option 3", "number": 6, "votes": 45, "group":"g2", "postproc":270},
                { "option": "Option 2", "number": 5, "votes": 23, "group":"g2", "postproc":135}
                
            ]


        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)  
~~~

**Método de paridad**
~~~
    def paridad(self, options):
        """
            * Definicion: Devuelve la lista candidatos intercalando hombres y mujeres si se cumple la paridad
            * Entrada: Json de la votacion
            * Salida: Lista de candidatos ordenada si hay paridad, mensaje de error si no hay paridad
        """

        out = []

        for opt in options:
            out.append({
                **opt,
                'paridad': [],
            })

        for i in out:
            escanios = i['postproc']
            candidatos = i['candidatos']
            listaH = []
            listaM = []
            h = 0
            m = 0
            paridad = True

            # Almacenamos en dos listas los hombres y las mujeres
            for candi in candidatos:
                if candi['sexo'] == 'hombre':
                    listaH.append(candi)
                elif candi['sexo'] == 'mujer':
                    listaM.append(candi)

            check = self.checkPorcentajeParidad(listaH, listaM)

            if not check:
                out = {'message': 'No se cumplen los ratios de paridad 60%-40%'}
                break

            # Recorremos todos los escanios disponibles
            while escanios > 0:
                # Si existe paridad en ese momento
                if paridad:
                    # Si la cantidad de mujeres incluidas es menor que la cantidad de mujeres
                    if m < len(listaM):
                        i['paridad'].append(listaM[m])
                        m = m + 1
                    # Si no, se aniade un hombre y se pone la paridad a False
                    else:
                        i['paridad'].append(listaH[h])
                        h = h + 1
                    paridad = False

                # Si no existe paridad en ese momento
                else:
                    # Si el numero de hombres es menor que el numero de hombres en la lista, se aniade un hombre
                    if h < len(listaH):
                        i['paridad'].append(listaH[h])
                        h = h + 1
                    # En caso contrario, se aniade una mujer y vuelve a existir paridad en la lista
                    else:
                        i['paridad'].append(listaM[m])
                        m = m + 1
                    paridad = True

                # Cuenta regresiva de los escanios
                escanios -= 1
        return out

    def checkPorcentajeParidad(self, hombres, mujeres):
        """
            * Definicion: Comprueba si se cumplen los porcentajes minimos de hombres y mujeres
            * Entrada: Lista de hombres y de mujeres en la votacion
            * Salida: True si se cumple la paridad, False si no se cumple
        """
        total = len(hombres)+len(mujeres)

        porcentajeHombres = len(hombres)/total
        porcentajeMujeres = len(mujeres)/total

        return not (porcentajeMujeres < 0.4 or porcentajeHombres < 0.4)
~~~
* Tests del método de paridad:
~~~
    def testParidadError(self):
        """
            * Definicion: Test negativo por URL errónea
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 404
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}
            ]
        }

        response = self.client.post('/postproci/', data, format='json')
        self.assertEqual(response.status_code, 404)
~~~
~~~
    def testParidadCorrecto(self):
        """
            * Definicion: Test positivo para una votacion que cumple la paridad
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}

            ]
        }


        expected_result = [
            {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                    'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
            ],
                'paridad': [
                {'sexo': 'mujer', 'id': '2'}, {'sexo': 'hombre', 'id': '1'}, {
                    'sexo': 'mujer', 'id': '4'}, {'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '5'}
            ]}
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def testParidad1Elemento(self):
        """
            * Definicion: Test positivo con solo un candidato de todos los posibles
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 1, 'candidatos': [
                 {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                     'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
                 ]}
            ]
        }

        expected_result = [
            {'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 1, 'candidatos': [
                {'sexo': 'hombre', 'id': '1'}, {'sexo': 'mujer', 'id': '2'}, {
                    'sexo': 'hombre', 'id': '3'}, {'sexo': 'mujer', 'id': '4'}, {'sexo': 'mujer', 'id': '5'}
            ],
                'paridad': [
                {'sexo': 'mujer', 'id': '2'}
            ]}
        ]

        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def testParidadCorrecto2(self):
        """
            * Definicion: Test positivo con 2 hombres y 3 mujeres
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido Unico', 'number': 1, 'votes': 5 , 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'2'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ],
                'paridad': [
                 {'sexo':'mujer','id':'2'}
                ,{'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'5'}
                ]}
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
~~~
    def testParidadCorrecto3(self):
        """
            * Definicion: Test positivo con 3 hombres y 2 mujeres
            * Entrada: Votacion (Json)
                - Option: Nombre del partido
                - Number: Id de la opcion
                - Votes: Numero de votos de esa votacion
                - PostProc: Numero de personas que van a ir en la lista una vez aplicada la paridad
                - Candidatos: Sexo e ID de los candidatos
            * Salida: Codigo 200 y json de la paridad
        """
        data = {
            'type': 'PARIDAD',
            'options': [
                { 'option': 'Partido Unico', 'number': 1, 'votes': 5 , 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ]}
            ]
        }

        expected_result = [
            { 'option': 'Partido Unico', 'number': 1, 'votes': 5, 'postproc': 5, 'candidatos': [
                 {'sexo':'hombre','id':'1'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ,{'sexo':'mujer','id':'4'}
                ,{'sexo':'mujer','id':'5'}
                ],
                'paridad': [
                 {'sexo':'mujer','id':'4'}
                ,{'sexo':'hombre','id':'1'}
                ,{'sexo':'mujer','id':'5'}
                ,{'sexo':'hombre','id':'2'}
                ,{'sexo':'hombre','id':'3'}
                ]}
        ]
        
        response = self.client.post('/postproc/', data, format='json')
        self.assertEqual(response.status_code, 200)

        values = response.json()
        self.assertEqual(values, expected_result)
~~~
**Visualización de información en tiempo real**

Modelo VotingCount para recuento de votos:
~~~
class VotingCount(models.Model):
    voting = models.ForeignKey(Voting, on_delete=models.CASCADE)
    option = models.ForeignKey(QuestionOption, on_delete=models.CASCADE)
    created_at = models.DateTimeField(default=timezone.now)
~~~

Controladores con cambios para el recuento de votos:
~~~
class BoothVotingCountView(APIView):
    # Descripción: endpoint que inserta un voto en el recuento de votos en vivo de una votación
    # HTTP method: POST
    # Entrada:
    ## option: id de la opción votada
    ## voting: id de la votación
    # Salida: ninguna
    def post(self, request):
        for data in ['option', 'voting']:
            if not data in request.data:
                return Response({}, status=status.HTTP_400_BAD_REQUEST)

        voting_id = int(request.data.get('voting'))

        # Comprobamos que no exista una votación anterior del mismo usuario
        votes = Vote.objects.filter(voting_id=voting_id, voter_id=request.user.id)

        if len(votes)==0:
            voting = Voting.objects.get(id=voting_id)
            option = QuestionOption.objects.get(id=int(request.data.get('option')))

            votingCount = VotingCount(voting = voting, option = option)
            votingCount.save()
        else:
            print('El usuario ya ha votado antes. Omitiendo voto')

        return Response({})

    # Descripción: endpoint que devuelve el recuento de votos en vivo para una votación
    # HTTP method: GET
    # Entrada:
    ## id: id de la votación
    # Salida: matriz con el fetch de los votos realizados a una votación
    def get(self, request, voting_id):
        votingCount = VotingCount.objects.filter(voting_id=voting_id)

        census = Census.objects.filter(voting_id=voting_id)

        votingCount.census = len(census)

        return Response({'votingCount': VotingCountSerializer(votingCount, many=True).data, 'census': len(census)})
~~~

Serializer
~~~
class VotingCountSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = VotingCount
        fields = ('id', 'voting_id', 'option_id', 'created_at')
~~~

Vistas
Registro de recuento de voto en módulo de votación
~~~
this.postData('{% url "gateway" "booth" "/votingCount/" %}', {
                        option: this.selected.toString(),
                        voting: data.voting
                    }).then(() => { ... });
~~~

Visualización en vivo de recuento de votos
~~~
            <h2 v-if="!voting.start_date">Votación no comenzada</h2>
            <div v-else-if="!voting.end_date">
                Votación en curso: Información en vivo de votos realizados
                <ul>
                    <li v-for="opt in voting.question.options" :key="opt.number">[[ opt.option ]]: [[ opt.votingCount ]]</li>
                </ul>

                Votos totales: <span>[[ totalVotes ]]</span>
                Censo: <span>[[ census ]]</span>
                Restante: <span>[[ census - totalVotes ]]</span>

                <table class="table table-bordered table-striped">
                    <thead>
                        <tr>
                            <th>Opción</th>
                            <th>Porcentaje</th>
                            <th>Votos</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="opt in voting.question.options" :key="opt.number" :key="opt.number">
                            <th>[[opt.option]]</th>
                            <td>[[ (((opt.votingCount ?? 0) * 100)/census) ]]%</td>
                            <td class="text-muted">[[opt.votingCount ?? 0]]</td>
                        </tr>
                    </tbody>
                    <tfoot>
                        <tr>
                            <th>Votos realizados: [[ totalVotes ]]</th>
                            <th>Censo: [[ census ]]</th>
                            <th>Votos restantes: [[ census - totalVotes ]]</th>
                        </tr>
                    </tfoot>
                </table>
            </div>
~~~

Tests
Recuento en vivo
~~~
class BoothTestCase(APITestCase):

    def setUp(self):
        self.client = APIClient()
        mods.mock_query(self.client)

        question = Question(desc='qwerty')
        question.save()

        for i in range(5):
            self.questionOption = QuestionOption(question=question, option='option {}'.format(i+1))
            self.questionOption.save()

        self.voting = Voting(name='test voting', question=question)
        self.voting.save()

        self.votingCount = VotingCount(voting=self.voting, option=self.questionOption)
        self.votingCount.save()

    def tearDown(self):
        self.client = None

    # Descripción: Añade una nueva votación a la tabla de Recuento de votaciones
    # Entrada:
    ## option: id de la opción votada
    ## voting: id de la votación
    # Salida: ninguna
    def test_addVotingCount(self):
        # Información que se debe insertar vía POST para una opción y votación
        data = {
            'option': self.questionOption.id,
            'voting': self.voting.id
        }

        response = self.client.post('/booth/votingCount/', data, format='json')

        # Si en el endpoint se recibe id de opción válido, e id de votación, la respuesta http debería ser 200
        self.assertEqual(response.status_code, 200)

    # Descripción: Prueba la recolección de recuentos de votos en vivo a través de endpoint
    # Entrada:
    ## id: id de la votación
    # Salida: Matriz con todos los votos realizados a una votación y su opción
    def test_getVotingCount(self):
        expected_result = [
            {
                'id': self.votingCount.id,
                'voting_id': self.voting.id,
                'option_id': self.questionOption.id
            }
        ]

        # Se solicita el recuento de votos a la url añadiendo el id de la votación
        response = self.client.get('/booth/votingCount/'+str(self.voting.id)+'/', format='json')        


        # Si en el endpoint se recibe id de opción y de votación, la respuesta http debería ser 200
        self.assertEqual(response.status_code, 200)

        # Pasamos la respuesta a json y comparamos con la esperada
        values = response.json()['votingCount']
        for val in values:
            val.pop('created_at')
            
        self.assertEqual(values, expected_result)
~~~

Interfaz de votación y recuento en vivo
~~~
class LiveVotingCountTestCase(StaticLiveServerTestCase):
    def setUp(self):
        self.base = BaseTestCase()
        self.base.setUp()

        self.voter = User(username='testitoValiente')
        self.voter.set_password('qwerty')
        self.voter.is_active = True
        self.voter.save()

        options = webdriver.ChromeOptions()
        options.headless = True

        super().setUp()

    def scena(self):
        voting = self.create_voting()

        c = Census(voter_id=self.voter.id, voting_id=voting.id)
        c.save()

        return voting

    def tearDown(self):          
        super().tearDown()

        self.base.tearDown()

    def create_voting(self):
        q = Question.objects.create(desc='test question')
        
        for i in range(5):
            opt = QuestionOption(question=q, option='option {}'.format(i+1))
            opt.save()
        v = Voting(name='test voting', question=q)
        v.save()

        a, _ = Auth.objects.get_or_create(url=self.live_server_url, defaults={'me': True, 'name': 'test auth'})
        a.save()
        v.auths.add(a)
        v.save()

        v.create_pubkey()
        v.start_date = timezone.now()
        v.save()

        return v

    def test_registerVoteCount(self):
        voting = self.scena()

        votingCount = VotingCount.objects.filter(voting_id=voting.id)
        first = len(votingCount)

        voter = webdriver.Chrome()
        voter.get(self.live_server_url+'/booth/'+str(voting.id)+'/')
        voter.find_element_by_id("username").clear()
        voter.find_element_by_id("username").send_keys(self.voter.username)
        voter.find_element_by_id("password").clear()
        voter.find_element_by_id("password").send_keys("qwerty")
        voter.find_element_by_xpath("//button[@type='submit']").click()
        time.sleep(2)

        voter.find_element(by=By.XPATH, value="/html/body/div/div/div/fieldset[1]/div/div/input").click()
        voter.find_element_by_xpath("//button[@type='button']").click()
        time.sleep(1)
        voter.quit()
        time.sleep(2)

        votingCount = VotingCount.objects.filter(voting_id=voting.id)
        after = len(votingCount)

        self.assertEqual(first+1, after)

    def test_showLiveVotingCount(self):

        voting = self.scena()

        visualizer = webdriver.Chrome()

        visualizer.get(self.live_server_url+'/visualizer/'+str(voting.id)+'/')

        voter = webdriver.Chrome()
        voter.get(self.live_server_url+'/booth/'+str(voting.id)+'/')
        voter.find_element_by_id("username").clear()
        voter.find_element_by_id("username").send_keys(self.voter.username)
        voter.find_element_by_id("password").clear()
        voter.find_element_by_id("password").send_keys("qwerty")
        voter.find_element_by_xpath("//button[@type='submit']").click()
        time.sleep(2)

        firstVal = visualizer.find_element(by=By.XPATH, value="//div[@id='app-visualizer']/div/div/table/tbody/tr/td[2]").text

        voter.find_element(by=By.XPATH, value="/html/body/div/div/div/fieldset[1]/div/div/input").click()
        voter.find_element_by_xpath("//button[@type='button']").click()
        time.sleep(1)
        voter.quit()
        time.sleep(2)

        secondVal = visualizer.find_element(by=By.XPATH, value="//div[@id='app-visualizer']/div/div/table/tbody/tr/td[2]").text

        visualizer.quit()

        self.assertEqual(int(firstVal)+1, int(secondVal))
~~~

**Visualización de gráficas con resultado de las votaciones**

Para la visualización de datos se ha optado por la biblioteca JavaScript Chart.ja que admite 8 tipos de gráificos. Para generarlos lo primero que hay que hacer es declarar un canvas con un id asociado que posteriormente usaremos para generar el gráfico. Podemos configurar el aspecto y tamaño de los gráficos con la variable options que hemos configurado para que el tamaño de las etiquetas del gráfico y todas las fuentes en general sea mayor y el gráfico sea responsive. 
~~~
<canvas id="myChart" width="100" height="100"></canvas>
    <canvas id="myChart2" width="100" height="100"></canvas>
    <canvas id="myChart3" width="100" height="100"></canvas>

    <div id="dateCharts">

    </div>
    <style>
        #myChart {
            width:1800px !important;
            height:500px !important;
        }
        #myChart2 {
            width:500px !important;
            height:500px !important;
        }
        #myChart3 {
            width:1000px !important;
            height:500px !important;
        }
    </style>
~~~
~~~
var postproc = voting.postproc;
        var question = voting.question.desc;
        var labels = [];
        var votes = [];
        var colours = ['rgba(46, 204, 113,1.0)', 'rgba(230, 126, 34,1.0)', 'rgba(155, 89, 182,1.0)',
         'rgba(241, 196, 15,1.0)', 'rgba(52, 152, 219,1.0)', 'rgba(127, 140, 141,1.0)']

        for(let p of postproc){
            labels.push(p.option);
            votes.push(p.votes);
        }
        var options = {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
                y: {
                    ticks:{
                        font:{
                            size:20
                        }
                    }
                },
                x:{
                    ticks:{
                        font:{
                            size:30
                        }
                    }
                }
            },
            plugins: {
                legend:{
                    labels: {
                        font:{
                            size: 30
                        }
                    }
                }
            }
        }


        var options2 = {
            responsive: true,
            maintainAspectRatio: true,
            plugins: {
                legend: {
                    labels: {
                        font: {
                            size: 40
                        }
                    }
                }
            }
   }

        var ctx = document.getElementById("myChart").getContext("2d");
        var myChart = new Chart(ctx, {
        type:"bar",
        data:{
            labels:labels,
            datasets:[{
                    label: question,
                    data:votes,
                    backgroundColor: colours,
                    borderColor: colours,
                    borderWidth: 1
            }]
        },
        options
       });

       var ctx = document.getElementById("myChart2").getContext("2d");
        var myChart2 = new Chart(ctx, {
        type:"pie",
        data:{
            labels:labels,
            datasets:[{
                    label: question,
                    data:votes,
                    backgroundColor: colours,
            }]
        },
        options:{
            responsive: true,
            maintainAspectRatio: false,
            
            plugins: {
                legend:{
                    labels: {
                        font:{
                            size: 40
                        }
                    }
                }
            }
        }
       });
~~~
* Tests de visualizer:
~~~
def test_visualizer(self):

        self.voting = self.create_voting()

        c = Census(voter_id=self.voter.id, voting_id=self.voting.id)
        c.save()

        voter = webdriver.Chrome()
        voter.get(self.live_server_url)
        voter.get(self.live_server_url+'/booth/'+str(self.voting.id)+'/')
        voter.find_element_by_id("username").clear()
        voter.find_element_by_id("username").send_keys(self.voter.username)
        voter.find_element_by_id("password").clear()
        voter.find_element_by_id("password").send_keys("qwerty")
        voter.find_element_by_xpath("//button[@type='submit']").click()
        time.sleep(2)

        
        voter.find_element(by=By.XPATH, value="/html/body/div/div/div/fieldset[1]/div/div/input").click()
        time.sleep(2)
        voter.find_element_by_xpath("//button[@type='button']").click()
        time.sleep(2)
        #voter.quit()

        visualizer = webdriver.Chrome()
        visualizer.get(self.live_server_url+'/visualizer/'+str(self.voting.id)+'/')
        time.sleep(2)
        visualizer.quit()

        voter.get(self.live_server_url+'/admin')
        voter.find_element_by_id('id_username').send_keys("admin")
        voter.find_element_by_id('id_password').send_keys("qwerty",Keys.ENTER)
        time.sleep(2)

        voter.find_element_by_xpath('/html/body/div/div[2]/div[1]/div[10]/table/tbody/tr[2]/th/a').click()
        time.sleep(2)
        #Selecciono la votación
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[2]/table/tbody/tr[1]/td[1]/input').click()
        time.sleep(1)
        #La detengo
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[1]/label/select/option[4]').click()
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[1]/button').click()
        time.sleep(3)
        #Selecciono la votacion y tally
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[2]/table/tbody/tr[1]/td[1]/input').click()
        time.sleep(1)
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[1]/label/select/option[5]').click()
        time.sleep(1)
        voter.find_element_by_xpath('/html/body/div/div[3]/div/div/form/div[1]/button').click()
        time.sleep(4)
        voter.quit()
~~~

**Visualización de resultados en diferentes plataformas**

Se ha decidido desarrollar visualizaciones en las plataformas de Telegram y Discord. Para ello, en el caso de Telegram se ha utilizado un bot, creado mediante el bot de telegram BotFather y vinculandose mediante webhook a una vista de la propia plataforma de decide, y recibiendo las peticiones get y procesando las diferentes opciones de texto que le envien por el chat de Telegram. En el caso del Discord se ha utilizado un bot creado mediante Discord Developement Portal y que funciona mediante invitación a un canal de discord y con un gestor de mensajes utilizando las librerias de Discord que funciona similar al bot de Telegram.
~~~
lass VisualizerView(TemplateView):
    template_name = 'visualizer/visualizer.html'

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        vid = kwargs.get('voting_id', 0)

        try:
            r = mods.get('voting', params={'id': vid})
            context['voting'] = json.dumps(r[0])
        except:
            raise Http404

        return context

class TelegramBot(View):
    def post(self, request, *args, **kwargs):
        t_data = json.loads(request.body)
        t_message = t_data["message"]
        t_chat = t_message["chat"]

        try:
            text = t_message["text"].strip().lower()
        except Exception as e:
            return JsonResponse({"ok": "POST request processed"})

        command = text.lstrip("/").split()[0]
        if command=="start":
            rtext = "Usa el comando /visualizer <id> - para consultar una votación"
            self.send_message(rtext, t_chat["id"])
        if command=="visualizer":
            votingid = text.lstrip("/").split()[1]
            if votingid.isnumeric():
                rtext = self.returndb(votingid)
            else:
                rtext = "Por favor introduzca un número valido"
            self.send_message(rtext, t_chat["id"])



        return JsonResponse({"ok": "POST request processed"})

    @staticmethod
    def send_message(message, chat_id):
        data = {
            "chat_id": chat_id,
            "text": message,
            "parse_mode": "Markdown",
        }
        response = requests.post(
            f"{TELEGRAM_URL}{TELEGRAM_BOT_TOKEN}/sendMessage", data=data
        )

    @staticmethod
    def returndb(voting_id):
        try:
            r = mods.get('voting', params={'id': voting_id})
            voting = json.dumps(r[0])
        except:
            return "Voto no finalizado"
        voting = json.loads(voting)
        text=' La votación "{}" ha tenido los siguientes resultados:\n\n'.format(voting["name"])
        if voting["postproc"]== None:
            return ' La votación "{}" no ha hecho el tally.'.format(voting["name"])
        else:
            for option in voting["postproc"]:
                text+= "La opción {} ha recibido {} votos\n".format(option["option"],option["postproc"])        
        return text
~~~
~~~

load_dotenv()
client = discord.Client()
@client.event
async def on_message(message):
    if message.author == client.user:
        return

    if "!visualizer" == message.content.lower().split()[0]:
        voting_id = message.content.lower().split()[1]
        if voting_id.isnumeric():
            rtext = devuelveBaseDeDatos(voting_id)
        else:
            rtext = "Por favor introduzca un número valido"
        await message.channel.send(rtext)
    
def devuelveBaseDeDatos(voting_id):
    try:
        r = mods.get('voting', params={'id': voting_id})
        voting = json.dumps(r[0])
    except:
        return "Voto no finalizado"
    voting = json.loads(voting)
    text= "El voto {} ha tenido los siguientes resultados:\n\n".format(voting["name"])
    if voting["postproc"]== None:
        return ' La votación "{}" no ha hecho el tally.'.format(voting["name"])
    for option in voting["postproc"]:
        text+= "La opcion {} ha recibido {} votos\n".format(option["option"],option["postproc"])        
    return text

client.run(TOKEN)
~~~
* Tests de visualizer:
~~~
class VisualizerTestCase(VotingTestCase):

    def setUp(self):
        super().setUp()

    def tearDown(self):
        super().tearDown()

    def voteTallied(self):
        voting = self.create_voting()
        self.login()
        for action in ['start','stop', 'tally']:
            data = {'action': action}
            response = self.client.put('/voting/{}/'.format(voting.pk), data, format='json')
        return voting.pk
    
    def test_recibir_votos(self):
        votingpk = self.voteTallied()

        data = {'update_id': 339892899, 'message': {'message_id': 285, 'from': {'id': 2004953283, 'is_bot': False, 'first_name': 'Lui', 'language_code': 'es'}, 'chat': {'id': 0, 'first_name': 'Lui', 'type': 'private'}, 'date': 1640018166, 'text': '/start', 'entities': [{'offset': 0, 'length': 6, 'type': 'bot_command'}]}}
        response = self.client.put('/webhooks', data, format='json')
        self.assertEqual(response.status_code, 301)
        data2 = {'update_id': 339892900, 'message': {'message_id': 287, 'from': {'id': 2004953283, 'is_bot': False, 'first_name': 'Lui', 'language_code': 'es'}, 'chat': {'id': 0, 'first_name': 'Lui', 'type': 'private'}, 'date': 1640018174, 'text': '/visualizer {}'.format(votingpk), 'entities': [{'offset': 0, 'length': 11, 'type': 'bot_command'}]}}
        response = self.client.post('/webhooks', data2, format='json')
        self.assertEqual(response.status_code, 301)


~~~


### Visión global del proceso de desarrollo
La herramienta encargada de llevar a cabo el servicio de integración contínua de este proyecto es GitHub Actions, que permite reducir la cadena de acciones necesaria para la ejecución de código. Por lo tanto permite crear workflows que se puede utilizar para compilar, testear y desplegar código, además de darnos la posibilidad de crear flujos de integración y despliegue continuo dentro de nuestro repositorio.

Para poder llevar a cabo un análisis continuo de código y del estado de las pruebas, usaremos la herramienta Codacy, que previamente vinculamos a nuestro repositorio de GitHub y que analizará cada una de las ramas cada vez que se realice una pull request.

Una vez que GitHub actions ha ejecutado todos los jobs correctamente, el proceso de continúa para desplegar el código en la herramienta Heroku.

Para el seguimiento de las horas invertidas en el trabajo se ha usado la herramienta Clockify, que es una aplicación simple de seguimiento del tiempo y plantilla de horarios que permite realizar el seguimiento de las horas trabajadas en los proyectos.

Para la comunicación con nuestro propio grupo de trabajo como con los grupos externos se ha utilizado Discord, ques un servicio de mensajería instantánea con chat de voz y video, principalmente por la complicación que tiene hacer una reunión presencial con todos los equipos de trabajo. En esta plataforma hemos realizado varios tipos de reuiniones para abordar el proyecto:
* Reuniones de planificación: se planifn las tareas a abordar en ese milestone.
* Reuniones de seguimiento: se expone el trabajo realizado por cada miembro del equipo y lo que falta por hacer, así como se comentan dudas y dificultades encontradas a la hora de realizar una tarea.
* Reuniones de revisión e integración: se revisa el trabajo realizado en ese milestone y se integra con el trabajo realizado por los otros grupos.
Además, se ha usado Whatsapp para acordar las fechas de las reuniones a través de Discord y para comentar pequeños cambios o advertencias.

Para realizar la documentación, se ha utilizado la propia wiki del repositorio de GitHub, de forma que cualquier miembro del equipo pueda verla y editarla cuando considere oportuno.

Se ha usado GitHub como sistema de control de versiones para albergar el repositorio y registrar los cambios que se hacían al código. Así, tenemos un control de los commits que nos permite saber el avance de cada miembro en el proyecto y además trabajar de forma simultánea. Para tener una correcta organización, se ha creado una rama por cada miembro del equipo a partir de la rama develop, siendo esta una copia de la rama master. Una vez que el trabajo de todos los miembros del equipo es revisado y unificado en la rama develop, se comprueba que la aplicación funciona correctamente, no se localicen errores y posteriormente, se fusiona con la rama master.

A continuación se mostrará un ejemplo de proceso llevado a cabo para realizar uno de los incrementos funcionales:
* Primero se crea la incidencia en el tablero de GitHub, se le asignan las etiquetas correspondientes, la asignación a la persona que tratará la incidencia y el milestone al que pertenece
* Una vez se empieza a trabajar en la incidencia, se coloca esa incidencia en la columna In Progress del tablero. Una vez finalizado el desarrollo de la incidencia, ésta pasará a la columna Closed. En caso de haber realizado una incidencia de tipo 'documentation', se deberá pasar a la columna Review/QA y la revisará otro miembro del equipo. Una vez que la incidencia haya sido revisada y aprobada por dicho miembro, la tarea se deberá pasar a la columna Closed.
* Se repiten los pasos 1 y 2 para la realización de los tests asociados a los incrementos funcionales.

Por último, una vez implementados todos los cambios y comprobando el correcto funcionamiento en conjunto, se fusiona la rama develop a la rama master para cerrar el proyecto.

### Entorno de desarrollo
Para desarrollar este proyecto, todos los miembros han empleado el entorno de desarrollo Visual Studio Code, gestionando el despliegue y el desarrollo del proyecto utilizando el sistema operativo Ubuntu 20.04 a través de distintas vías: máquinas virtuales, instalación nativa, o mediante la característica del Subsistema de Windows para Linux (WSL). Para poder trabajar con el sistema totalmente funcional y realizar el despliegue local de la aplicación, deberemos de llevar a cabo una serie de pasos.
A contiuación, pueden encontrarse los enlaces de descarga:

[Visual Studio Code](https://code.visualstudio.com/)

[Ubuntu](https://ubuntu.com/download/desktop)

[WSL](https://docs.microsoft.com/es-es/windows/wsl/install)

**Inicio**
1º) Clonar el repositorio remoto en el equipo.
~~~
git clone https://github.com/Penyagolosa-3/Decide.git
~~~
2º) Crear un entorno virtual que nos permita desplegar la aplicación de forma local, y activar dicho entorno.
~~~
python3 -m venv Entorno
source Entorno/bin/activate
~~~
3º) Abrir la consola de PostgreSQL para crear un usuario y una base de datos.
~~~
sudo su - postgres
$ psql -c "create user decide with password 'decide'"
$ psql -c "create database decide owner decide"
$ psql -c "ALTER USER decide CREATEDB;"   # Esto se podrá hacer para otorgar al usuario creado permisos para crear bases de datos
~~~
4º) Situados dentro de la carpeta del repositorio local, instalar los paquetes necesarios para correr la aplicación.
~~~
pip install -r requirements.txt
~~~
5º) Crear un superusuario administrador (situados dentro de la carpeta "decide" del repositorio).
~~~
./manage.py createsuperuser
~~~

**Instalación del ChromeDriver y Selenium**
~~~
sudo apt install chromium-browser chromium-chromedriver
pip install selenium
~~~

**Instalación de coverage (para la cobertura de los tests)**
~~~
pip install coverage
~~~

**Instalación de Locust (para las pruebas de carga)**
~~~
pip install locust
~~~

**Configuración local de la cuenta de GitHub**

1º) Crear un par de clave pública y privada SSH, y cargar la clave pública en tu cuenta de GitHub.
~~~
ssh-keygen
# La clave pública se generará en el archivo "/home/usuario/.ssh/id_rsa.pub"
~~~
2º) Configurar el nombre de usuario y la dirección de correo de la cuenta de GitHub en el equipo.
~~~
git config --global user.name "Your Name"
git config --global user.email you@example.com
git commit --amend --reset-author   # Puede ser necesario para guardar esta configuración dentro del repositorio (tras esto, hacer push)
~~~

**Instalación de Docker**
~~~
#Desinstalamos versiones antiguas:
sudo apt-get remove docker docker-engine docker.io containerd runc

#Instalamos dependencias
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Instalamos llave de cifrado
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg


# Añadimos el repositorio
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalamos docker
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

# Instalamos docker-compose
sudo apt-get install docker-compose

# Añadimos nuestro usuario al grupo docker
sudo usermod -aG docker $USER
newgrp docker

# Tenemos que salir de la sesión y volver a entrar para que los cambios tomen efecto
~~~

**Instalación de Heroku**
~~~
curl https://cli-assets.heroku.com/install.sh | sh

# A continución, hacer login
heroku login -i    # Pedirá datos de login en la consola

heroku login       # Pedirá datos de login en el navegador
~~~


### Conclusiones y trabajo futuro
Trabajar con decide nos ha ayudado a poner en práctica las técnicas para gestionar la configuración del proyecto que vemos en teoría. Además al no haber trabajado antes con el framework Django, la realización de las tareas ha implicado un mayor esfuerzo de lo normal, ya que se ha tenido que invertir parte del tiempo en aprender como funciona la aplicación y el framework. Todo esto ha provocado que además de aprender las técnicas de gestión y configuración vistas en clase se haya aprendido mucho sobre programación con Django en Python.

**Mejoras para Decide**

La aplicación actualmente tiene una gran funcionalidad, sin embargo si tuvieramos que realizar alguna mejora en el futuro nos centraríamos en los siguientes aspectos:
* Mostrar las gráficas de los resultados de las votaciones en los bots de Discord y Telegram
* En la parte de votación, que no se puedan seleccionar múltiples opciones dentro de un mismo grupo de votación dentro del recuento borda
* Al crear una votación añadir todos los usuarios al censo automaticamente