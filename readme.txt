===============================
     README - PRUEBA DE CARGA
===============================

AUTOR- Christian Bonilla

1. Descripción del Ejercicio de Pruebas de Carga
--------------
1. Para la resolución del ejercicio, se debe utilizar una de las siguientes herramientas:
K6 o JMeter.
2. Al finalizar el ejercicio se debe subir en un repositorio github público. El ejercicio
debe contener archivos, scripts, reportes y cualquier otro insumo que sustente su
implementación para que pueda ser reproducido por la persona a revisar.
Adicional debe contener:
Un archivo readme.txt con las instrucciones paso a paso de ejecución (debe
especificar las versiones de las tecnologías a usar).
Un archivo conclusiones.txt con los hallazgos y conclusiones del ejercicio
EJERCICIO:
Realizar una prueba de carga del servicio de login, para efectos del ejercicio, se
brindará el siguiente CURL:

Los datos de entrada que se deben parametrizar desde un archivo &#39;.csv&#39; son:
user,passwd
donero,ewedon
kevinryan,kev02937@
johnd,m38rmF$
derek,jklg*_56
mor_2314,83r5^_
El escenario de la prueba al menos debe alcanzar los 20 TPS y debe tener las
siguientes validaciones:
• El tiempo de respuesta permitido es de máximo 1,5 segundos.
• Tasa de error aceptable, menor al 3% del total de peticiones.

2. Tecnologías utilizadas
-------------------------
- Apache JMeter versión 5.6.3
- Java JDK 17+

3. Instrucciones para ejecutar
------------------------------
1) Clonar o descargar el repo:
   git clone https://github.com/Cbonilla78/JETMETER.git

2) Abrir JMeter:
   - Ir a File -->Open--> Carpeta JETMETER-->Test Plan_Logueo_CB.jmx

3) Verificar que el CSV Data Set Config tenga la ruta correcta al archivo:
   users_test.csv

4) Ejecutar el test presionando "Start"

5) Consultar resultados en los listeners:
   - Summary Report
   - View Results Tree

--------------------------------