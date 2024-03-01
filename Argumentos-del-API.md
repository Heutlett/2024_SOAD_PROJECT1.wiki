En la siguiente imagen se puede visualizar como es la estructura que se envía al API en el método GET, así como la estructura del resultado que se obtendría por parte del API. 


![image](https://github.com/Heutlett/2024_SOAD_PROJECT1/assets/48971793/e9da246d-2993-49f8-b214-f44af582baa7)
![image](https://github.com/Heutlett/2024_SOAD_PROJECT1/assets/48971793/42627dd8-12ba-45af-b71d-15e3b8204c51)


Como se puede observar, la consulta de las comidas que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:

* SourceType:
* MealName1:
* CourseType1:
* MealName2:
* CourseType2:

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
