# Vacaciones

### Según LTC:

Vacaciones       |Antigüedad
-----------------|-------------
14 días corridos |Que no exceda de 5 años
21 días corridos |Mayor a 5 años y que no exceda los 10 años
28 días corridos |Mayor a 10 años y que no exceda los 20 años
35 días corridos |Mayor a 20 años

Menos de un año:
Sólo si el cálculo de la antigüedad (con fecha de inicio el día de ingreso y fecha de fin la fecha actual) da al menos 0.5, le corresponde 1 días por cada 20 días trabajados efectivamente.

El cálculo de la antigüedad se realiza utilizando la fecha de ingreso, y el 31 de diciembre del año en que le corresponde vacaciones.
Por ejemplo: si el empleado cumple 5 años el 16 de diciembre, pero tiene sus vacaciones en octubre, le corresponden 21 días (5 años de antigüedad) debido a que se toma el 31 de diciembre como fecha final para el cálculo. 

## Planilla vigente

En la planilla actualmente empleada para realizar estos cálculos, tenemos:

Antigüedad     Días

* 00,50 - 05 --> 14
* 05,01 - 10 --> 21
* 10,01 - 20 --> 28
* 20,01 - 40 --> 35

### Pantalla `Vacaciones y Francos...` en Operario

![Pantallazo de la ventana](http://i.imgur.com/j1aj2hP.png)

* Ajuste de francos: valor fijo que se resta en el cálculo de francos (francos correspondientes - parte diario de franco - ajuste de franco - pagados). Sirve para ajustar el valor por francos no manejados por el sistema.

* Ajuste de licencias: similar a Ajuste de francos. Utilizado para ajustar el valor de la formula por licencias no manejadas por el sistema. Fórmula: Licencias correspondientes por antigüedad de cada año trabajado - parte diario de licencia anual - ajuste de licencias.

* Pagados: ajuste de francos pagados. Ajusta el valor de francos restantes.

* Días Solicitados: utilizado para saber cuando las empleados entran en las próximas vacaciones.

* Días de licencia por año según antigüedad: cantidad de días de licencia según la antigüedad del empleado.

* Pendientes de años anteriores: Cantidad de días de vacaciones adeudados de años anteriores.

* Francos acumulados: resultado de la fórmula de francos acumulados.

* Licencias restantes: sumatoria de los días de licencia del año actual y licencias de otros años.

* Días a favor: sumatoria de francos acumulados y licencias restantes, menos los días solicitados.
