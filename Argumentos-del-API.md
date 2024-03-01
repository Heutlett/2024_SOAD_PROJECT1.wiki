En la siguiente imagen se puede visualizar como es la estructura que se envía al API en el método GET, así como la estructura del resultado que se obtendría por parte del API. 


![image](https://github.com/Heutlett/2024_SOAD_PROJECT1/assets/48971793/42627dd8-12ba-45af-b71d-15e3b8204c51)

## Parámetros
Como se puede observar, la consulta de las comidas que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
### Parámetros Requeridos
* SourceType: acepta únicamente alguno de los valores **AI, Local o Dynamic**. Es el tipo de fuente de recomendación que se desea obtener.
* MealName1: es el alimento para la recomendación.
* CourseType1: acepta únicamente alguno de los valores **MainCourse, Drink o Dessert**. Es el tipo de recomendación que se desea obtener.
### Parámetros Opcionales
* MealName2: es el alimento para la recomendación.
* CourseType2: acepta únicamente alguno de los valores **MainCourse, Drink o Dessert**. Es el tipo de recomendación que se desea obtener.

## Resultado
El resultado retornado viene en una estructura como la siguiente: 

***

{

    "data": {

        "RecommendenMeals": [

            {

                "Name":"string",

                "CourseType":"string"

            }

          ]

     },

    "success": bool,

    "message": string

}


***
