<Punto de Venta: iTunes >
Use-Case Specification: <Modificar Empleado>

Version <1.0>



 
Revision History
Date	        Version	 Description	                                                         Author
<11/Sep/16>	<1.0>	<Aquí se detallara información del caso de uso, modificar empleado>	<Adriana Ortiz>
			
			
			

 
Table of Contents
1.	Use-Case Name	4
1.1	Brief Description	4
2.	Flow of Events	4
2.1	Basic Flow	4
2.2	Alternative Flows	4
2.2.1	< First Alternative Flow >	4
2.2.2	< Second Alternative Flow >	4
3.	Special Requirements	4
3.1	< First Special Requirement >	4
4.	Preconditions	4
4.1	< Precondition One >	4
5.	Postconditions	4
5.1	< Postcondition One >	4
6.	Extension Points	4
6.1	<Name of Extension Point>	4
 
Use-Case Specification: <Use-Case Name> 

1.	Use-Case Name: Modificar Empleado 
1.1	Brief Description
El propósito de este caso de uso es para que una vez que tengamos registro de nuestros empleados, podamos hacer modificaciones a su información.
2.	Flow of Events
2.1	Basic Flow 
En este caso de uso el actor es el administrador, ya que al contar con más privilegios que un empleado, podrá hacer modificaciones a la información. Primeramente el actor se va a dirigir a la opción de empleados y buscara por medio del id al empleado que hará modificaciones, una vez que se haya hecho la búsqueda, se reflejara la información actual del empleado y el actor podrá hacer modificaciones de cualquier campo, tal como nombre, apellidos, RFC, domicilio, etc. Cuando haya terminado, presionara el botón para guardar las modificaciones y el sistema le pedirá confirmar si está seguro de los cambios, una vez confirmado no se podrá deshacer dicho cambio y el sistema mandara un mensaje para confirmar.

2.2	Alternative Flows
2.2.1	< First Alternative Flow >
No se encontraron flujos alternativos que se puedan describir.
2.2.1.1	< An Alternative Subflow >
No se encontraron flujos alternativos que se puedan describir.
2.2.2	< Second Alternative Flow >
No se encontraron flujos alternativos que se puedan describir.
3.	Special Requirements
3.1	< First Special Requirement >
Como requisito especial, el software debe de contar con su respectivo aviso de privacidad para mantener protegida la información de los usuarios.

4.	Preconditions
4.1	< Precondition One >
Antes de dar de hacer modificaciones al empleado, el usuario que hará cambios, deberá haberse logueado previamente en el sistema. 
4.2	< Precondition Two >
Antes de hacer modificaciones, se require que ya existan los datos del empleado a modificar.
5.	Postconditions
5.1	< Postcondition One >
Cuando este caso de uso haya sido terminado, los datos del empleado ya estarán actualizados y con ello se pueden hacer consultas de su información, eliminarlo y que el empleado ya puede comenzar a registrar sus ventas.
6.	Extension Points
6.1	<Name of Extension Point>
Para este caso de uso, si cuenta con una extensión, puesto que antes de modificar información, se debe hacer una búsqueda.
