## Proceso de integración continua
Los integrantes del subsistema utilizan este repositorio, el cual es un fork del principal. Cada miembro trabaja con ramas propias en las que van incluyendo e incrementando las funcionalidades y desde la cual realizan un pull request, esta una vez aceptada mostrará unos indicadores que provienen de GitHub Actions, estos son el resultado de los tests que han pasado (en dicha herramienta) y pueden tener resultado positivo (passed) o negativo (failed).

Los commits tienen un apartado indicando cuales han sido los tests que GitHub Actions ha pasado y cuales no. Si todos los tests tienen un resultado satisfactorio, se procede a realizar una build en GitHub Actions para el despliegue en Heroku.

[**Nota:** Dentro del workflow de GitHub Actions no es posible ejecutar las pruebas del módulo de visualización, debido a que se produce error en uno de los tests al intentar abrir el navegador Chrome (al cual intenta acceder en una carpeta local). Por lo tanto, solo se podrán probar los tests de postprocesado en dicho workflow.]


## Herramientas usadas

* [Heroku (actualizar al desplegar la app)](heroku.com) para desplegar al aplicación.
* GitHub Actions para pasar pruebas a la rama y comprobar que todo funciona correctamente.
* [Codacy](https://app.codacy.com/) para garantizar unos mínimos de calidad respecto al código.

## Indicadores de calidad
Los indicadores que este equipo ha usado para la calidad de los build son:
**En GitHub Actions**
* Tener las pruebas pasadas.

**En Codacy**

* Que los tests tengan un porcentaje alto de cobertura.
* Que los tests estén pasados con un porcentaje elevado.
* El código duplicado sea ínfimo
* Igual para el código sin usar.