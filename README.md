# BPSM (Buscador de procesos/subprocesos maliciosos)
Es un programa que controla los procesos y subprocesos que estan funcionando y estan siendo
ejecutados en un momento determinado, en busqueda de procesos y subprocesos que podrian ser 
maliciosos.
Esto lo hace teniendo en cuenta que:
- Las tareas que se ejecutan al arrancar el sistema sean propios del mismo.
- O sean de terceros pero que tengan los permisos del usuario para funcionar.
- Y que al ejecutarse nuevas tareas las reconozca automaticamente para que no
se generen falsos positivos.

El analisis se realiza automaticamente al ejecutar el programa, mediante una lectura de ...
Luego corrobora la informacion en una base de datos de VirusTotal y en ...
Recibe los resultados (positivos y negativos), los analiza y notifica al usuario (a traves de
las notificaciones nativas de Windows) para que el usuario pueda decidir que hacer con ese
programa. 

Es importante aclarar que el programa **no borra ni modifica** el programa/archivo malicioso, 
solamente notifica al usuario:
- El nombre del archivo.
- La ruta de acceso al mismo.
- Su PID.
- ...