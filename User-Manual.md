# maXsport

## Índice

- [Introducción](#introducción)
  - [Descripción](#descripción)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Guía de Uso](#guía-de-uso)
  - [Iniciar sesión](#iniciar-sesión)
  - [Gestionar entrenos](#gestionar-entrenos)
    - [Visualizar entrenos](#visualizar-entrenos)
    - [Crear entreno](#crear-entreno)
    - [Eliminar entreno](#eliminar-entreno)
  - [Gestión de ejercicios](#gestión-de-ejercicios)
    - [Añadir o elimianr ejercicio](#añadir-o-eliminar-ejercicio)
    - [Mostrar ejercicios](#mostrar-ejercicios)
  - [Gestión de usuarios](#gestión-de-usuarios)
    - [Mostrar usuarios](#mostrar-usuarios)
    - [Crear usuario](#crear-usuario)
  - [Funciones adicionales](#funciones-adicionales)
    - [Cambiar el tema](#cambiar-el-tema)
    - [Buscar usuario](#buscar-usuario)
  - [Cerrar sesión / Salir de la aplicación](#cerrar-sesión--salir-de-la-aplicación) 
- [Acerca de la aplicación](#acerca-de-la-aplicación)
- [FAQ y Problemas Comunes](#faq-y-problemas-comunes)
  - [No puedo iniciar sesión](#no-puedo-iniciar-sesión)
  - [No se muestran los entrenos en el calendario](#no-se-muestran-los-entrenos-en-el-calendario)
  - [¿Cómo puedo cambiar la apariencia de la aplicación?](#cómo-puedo-cambiar-la-apariencia-de-la-aplicación)
  - [La aplicación no se conecta con la base de datos](#la-aplicación-no-se-conecta-con-la-base-de-datos)
  - [No puedo eliminar un entreno o ejercicio](#no-puedo-eliminar-un-entreno-o-ejercicio)
  - [La aplicación no se ejecuta correctamente](#la-aplicación-no-se-ejecuta-correctamente)
  - [¿Todavía tienes problemas?](#todavía-tienes-problemas)
- [Contacto](#contacto)

---



## Introducción  
maXsport es una aplicación diseñada para gestionar los entrenamientos de los usuarios de un gimnasio. Su objetivo es facilitar el seguimiento del progreso y la planificación de rutinas personalizadas en las que un entrenador puede elegir que rutinas y ejercicios asigna a cada usuario.


#### Descripción 
La aplicación permite a los usuarios registrar sus entrenamientos, monitorear y consultar sus ejercicios y ajustar sus planes de ejercicio según sus objetivos conforme a las rutinas que su entrenador decida. Cada entrenador puede ir variando la rutina de ejercicios por ususarios segun su desempeño.



## Requisitos previos  
Antes de usar la aplicación, asegúrate de tener:

- Software necesario:

  - Java JDK (Java 17 o superior)
  - Un IDE compatible como NetBeans, Eclipse o IntelliJ IDEA (si es necesario para compilar o modificar el código)
  - Maven 

- Requisitos de hardware:

  - Memoria RAM mínima de 4GB 
  - Espacio en disco al menos 20MB

- Dependencias adicionales:

  - Microsoft SQL Server (versión 2017 o superior recomendada). La base de datos de la aplicación se gestiona en un servidor MS SQL Server.
  - Azure Data Studio (opcional) – Herramienta recomendada para gestionar y consultar la base de datos.



## Instalación  

#### 1. Clonar el repositorio

Existen dos formas de clonar el repositorio:


**Opción 1: Desde la terminal**
Ejecuta los siguientes comandos en la terminal:
  - `git clone https://github.com/J0hn23/maXsport.git`
  - `cd maXsport`

Esto descargará el proyecto en tu máquina, pero no lo abrirá en NetBeans. Para abrirlo en NetBeans:
  - Abre NetBeans
  - Ve a File → Open Project
  - Navega a la carpeta donde clonaste el repositorio
  - Selecciona la carpeta del proyecto y presiona Open Project

Esto abrirá el proyecto en NetBeans, donde podrás trabajar en él y compilarlo.


**Opción 2: Desde un IDE**
Si prefieres usar NetBeans, sigue estos pasos:
  - Abre NetBeans
  - Ve a Team → Remote → Clone
  - En Repository URL, ingresa la dirección del repositorio: https://github.com/J0hn23/maXsport
  - Presiona Next y selecciona la rama main
  - En la siguiente pantalla, elige la ubicación donde se clonará el proyecto en tu computadora.
  - Finalmente, presiona Finish y el proyecto aparecerá en la ventana Projects.


#### 2. Descargar y agregar la dependencia del Calendario
La aplicación requiere un componente externo llamado calendarioEntrenosBeans. Para agregarlo al proyecto:

  - Descarga el .jar del componente desde la sección Releases del repositorio de GitHub del componente: https://github.com/J0hn23/Beans_de_calendario_entrenos/releases/tag/componentes
  - Guarda el archivo en una ubicación accesible dentro de tu equipo
  - Agrégalo a las dependencias del proyecto en NetBeans:
    - Abre NetBeans y carga el proyecto
    - En la ventana Projects, busca la carpeta Dependencies
    - Dentro de Dependencies, haz clic derecho sobre calendarioEntrenosBeans
    - Selecciona Manually Install Artifact
    - En la ventana que aparece selecciona el archivo .jar descargado y haz clic en Install Locally


#### 3. Ejecutar la aplicación
Una vez agregada la dependencia, en NetBeans:

  - Abre la pestaña "Projects"
  - Haz clic derecho sobre el nombre del proyecto y selecciona "Build with Dependencies"
  - Haz clic derecho sobre el proyecto y selecciona Run



## Guía de Uso

### Iniciar sesión  
Para acceder a la aplicación, sigue estos pasos:

  - Haz clic en el botón "Entrar"
  - En la ventana emergente, completa los campos obligatorios:
    - Correo electrónico: introduce el correo con el que accedes a la aplicación
    - Contraseña: escribe tu contraseña de acceso
  - Haz clic en el botón "Loguear"

Ejemplo de cómo rellenar los campos:

<img src="https://github.com/user-attachments/assets/8181f9d4-ca25-4e8a-9670-96cfa33c9916" width="450"/>


### Gestionar entrenos


#### Visualizar entrenos 

Para visualizar los entrenos asignados al usuario, en la pantalla principal, selecciona un usuario de la lista y haz clic en el campo correspondiente 

<img src="https://github.com/user-attachments/assets/b8148ff0-6350-40c8-88f7-aba810b5aa0b" width="450"/>  

Se abrirá una nueva ventana donde podrás ver todos los entrenamientos del usuario seleccionado

<img src="https://github.com/user-attachments/assets/07bb718f-f6c9-4088-a70c-f0ef239478fd" width="450"/>  



#### Crear entreno
Para crear un nuevo entreno, en la pantalla principal, haz clic en el botón "Crear entreno"

En la ventana emergente:
1. Introduce la fecha y la hora del entreno
2. En el menú desplegable, selecciona el nombre del usuario para quien deseas crear el entreno
3. Escribe un comentario
4. En el menú desplegable, elíge uno por uno los ejercicios que deseas incluir en el entreno
5. Haz clic en el botón "Añadir ejercicio"

<img src="https://github.com/user-attachments/assets/0fed0ae0-f085-4f53-8ff0-5b77cd923cfe" height="350"/>



#### Eliminar entreno
Para eliminar un entreno de un usuario, sigue estos pasos:
  - En la pantalla principal, haz clic en el botón "Gestion entrenos"
  - En la ventana emergente:
    - Selecciona el usuario
    - Selecciona el entreno que deseas eliminar
    - Haz clic en el botón "Eliminar"

<img src="https://github.com/user-attachments/assets/55e9c0c8-8714-4af8-9f75-e12cfad4ccdc" width="450"/> 

  

### Gestión de ejercicios  


#### Añadir o eliminar ejercicio 
Para modificar los ejercicios de un entreno, en la pantalla principal, selecciona un usuario de la lista y haz clic en el campo correspondiente

En la ventana emergente:
1. Selecciona el entreno que quieres editar
2. En el menú desplegable, elige el ejercicio que deseas añadir o eliminar
3. Haz clic en el botón correspondiente:
  - "Añadir ejercicio" para agregar el ejercicio seleccionado al entreno 
  - "Eliminar ejercicio" para quitar el ejercicio seleccionado del entreno

<img src="https://github.com/user-attachments/assets/d18f72be-8114-4228-b637-5d4ae9f29370" width="450"/> 


#### Mostrar ejercicios
Para mostrar todos los ejercicios creados, en la pantalla principal, haz clic en el botón "Mostrar ejercicios"

En la ventana emergente se muestran todos los ejercicios

<img src="https://github.com/user-attachments/assets/11949585-be88-484b-b40f-42d5928c67c4" height="350"/>


### Gestión de usuarios  


#### Mostrar usuarios
Para mostrar todos los usuarios, en la pantalla principal, haz clic en el botón "Mostrar usuarios"

En la ventana emergente se muestran todos los usuarios. De cada usuario aparece su identificador, nombre, correo electrónico y foto

<img src="https://github.com/user-attachments/assets/dd9fa966-8506-4937-b11d-d44cdc0db291" width="450"/> 


#### Crear usuario
Para crear un usuario nuevo, en la pantalla principal, haz clic en el botón "Nuevo usuario"

En la ventana emergente, completa los campos obligatorios:
1. Nombre: escribe tu nombre
2. Correo: introduce tu correo electrónico, que utilizarás posteriormente para acceder a la aplicación.
3. Pass: establece la contraseña con la que accederás a la aplicación
4. Asg.Instructor: introduce el identificador de tu instructor
5. Instructor: marca esta casilla solo si eres un instructor
6. Haz clic en el botón "Añadir"

Ejemplo de como rellenar los campos:

<img src="https://github.com/user-attachments/assets/2e9ab293-c43e-4f07-84e7-84be57a5d555" width="450"/> 


### Cerrar sesión / Salir de la aplicación
Para cerrar sesión del usuario:
  - 1\. En la pantalla principal, haz clic en en botón "Sign out"

Para salir de al aplicación:
  - 2\. En el menú de la cabecera, selecciona la opción "Exit"
  - 3\. O bien, haz clic en el botón de cierre (❌) en la esquina superior derecha de la ventana

<img src="https://github.com/user-attachments/assets/007849b1-7580-4488-a0f1-a6e057081486" width="450"/> 



### Funciones adicionales


#### Cambiar el tema
Para cambiar el tema de la aplicación entre oscuro y claro, en la pantalla principal, haz clic en el botón ubicado a la derecha del título "Cambia Skin"

<img src="https://github.com/user-attachments/assets/afc3dff5-bb51-43b6-b423-ef1d937f1939" width="450"/> 


#### Buscar usuario
Para buscar un usuario, en la pantalla principal: 
  - En el campo debajo de la lista de usuarios escribe el nombre del usuario que deseas buscar
  - Haz clic en el botón "Buscar"

Si el usuario existe, en la ventana emergente se mostrarán su identificador y su correo electrónico

<img src="https://github.com/user-attachments/assets/1d8bb08f-26f7-47ec-ab7e-34d59a45cace" width="450"/> 



## Acerca de la aplicación  

Para conocer más detalles sobre la arquitectura de la aplicación, las tecnologías utilizadas y las mejoras implementadas, selecciona la opción "About" en el menú de la cabecera. Se mostrará una ventana emergente con información detallada.

Esta sección es útil para conocer la estructura interna del programa, el modelo de desarrollo utilizado (MVC), las bases de datos empleadas, así como los cambios y optimizaciones realizadas en cada versión.  



## FAQ y Problemas Comunes  


### No puedo iniciar sesión  
1. Verifica que estás ingresando el correo y la contraseña correctamente 
2. Asegúrate de que el usuario está registrado en la base de datos
3. Si olvidaste tu contraseña, contacta con el [administrador](https://github.com/J0hn23) para restablecerla 


### No se muestran los entrenos en el calendario  
- Asegúrate de que hay entrenos asignados al usuario 
- Verifica que la conexión con la base de datos está funcionando correctamente 
- Prueba reiniciar la aplicación 


### ¿Cómo puedo cambiar la apariencia de la aplicación?  
- Para cambiar entre el modo oscuro y claro, haz clic en el botón **"Cambia Skin"** en la pantalla principal


### La aplicación no se conecta con la base de datos  
1. Revisa que los datos de conexión en el archivo `properties` sean correctos
2. Verifica que Microsoft SQL Server está en ejecución 
3. Si usas Azure Data Studio, asegúrate de que el servidor está accesible y no hay bloqueos de firewall 


### No puedo eliminar un entreno o ejercicio  
- Solo los entrenadores pueden eliminar entrenos o ejercicios, verifica que tienes los permisos adecuados  
- Asegúrate de seleccionar correctamente el entreno o ejercicio antes de presionar el botón de eliminación 


### La aplicación no se ejecuta correctamente  
- Asegúrate de haber seguido los pasos de instalación correctamente  
- Verifica que tienes instalado **Java JDK 17 o superior** y que NetBeans reconoce el proyecto  
- Si el problema persiste, revisa la consola para obtener más detalles sobre el error  

### ¿Todavía tienes problemas?  
Si tu problema no está en esta lista, revisa la documentación o contacta con el [administrador](https://github.com/J0hn23)   



## Contacto  

Para consultas o soporte, contacta a:

  - Correo: [soporte@maxsport.com](https://github.com/J0hn23)
  - GitHub: [Repositorio del proyecto](https://github.com/J0hn23/maXsport)

