EXAMEN EXTRAORDINARIO Francisco Gabriel Martínez Soriano

Iniciar la plantilla Shooter

Para poder realizar nuestro proyecto en Unreal Engine debemos iniciar un nuevo proyecto y elegir el tipo de plantilla o en su caso, crear uno desde una carpeta vacía. En este caso usaremos la plantilla de Shooter ya creada por Unreal y la abriremos.

Abrir Unreal Engine

Abrir Epic Game Store.
Iniciar sesión.
Elegir la pestaña de Unreal Engine.
Elegir o instalar la versión de Unreal Engine.
Iniciar Unreal Engine.

Ejecutar la plantilla Shooter

Nuevo Proyecto
First Person
Elegir la sección de variante
Arena Shooter
Elegir un nombre para el proyecto
Crear

Editar plantilla Shooter

Una vez abierta la plantilla, nosotros queremos editar la escena en la cual se encuentran la mayoría de recursos visuales y recursos de gameplay. Nuestra misión es añadir las siguientes características: Nuevo diseño de arma, Nuevo diseño de enemigos y Nueva arma al juego.

Para lograrlo seguiremos los siguientes pasos:

Abrir la escena Arena Shooter

Elegir el siguiente orden de carpetas:
Contenido
Variant Shooter
Lvl Arena Shooter

Editar al NPC 

Elegir la carpeta: Contenido
Elegir la pestaña de búsqueda
Escribir la palabra: NPC
Dar doble clic sobre el BP_ShooterNPC
En la pestaña: Detalles
Buscar la palabra: Controller
En la sección: Peón
AI Controller Class
Elegir BP_ShooterAIController
Cerramos la pestaña
Usar el comando: Alt + P o dar clic al botón de Play

Cambiar el modelo al Enemigo

Tener ya descargados y añadidos a la carpeta de contenido modelos permitidos por Unreal
En su defecto
Sección FAB
Buscar cualquier tipo de asset con un skeletal humanoide
Dentro del Blueprint del BP_Shooter_NPC
Ir a la pestaña Visor
Dar clic al personaje del centro
Pestaña Detalles
Malla
Skeletal Mesh Asset
Cambiar el modelo predeterminado por el modelo de tu enemigo
En la pestaña Animación 
Anim Class 
Dar clic en la búsqueda manual del recurso
Clic derecho sobre AB_TP_RIFLE
Reposicionar animaciones
Destino
Seleccionar el modelo de tu personaje
Nombre
AB_TP_RIFLE
Exportar animaciones
Seleccionar la carpeta donde deseas guardarlos
Pestaña Animación 
Elegir la animación de tu modelo
Guardar
Podemos hacer los mismos pasos para el tipo de arma que sea

Modificar esqueleto del Enemigo
	
Ir a la carpeta donde se encuentra tu enemigo
Mesh
Elegir el esqueleto del enemigo que has usado
Doble clic
Una vez dentro
Previsualizar animación
AO_Rifle o AO_Pistol
Pestaña Árbol de esqueleto
Escribir: Hand
Añadir acople
Volvamos al esqueleto del NPC original
Contenido
Characters
Mannequins
SK Mannequin
Doble clic
Buscamos Hand
Y copiamos el nombre del acople
Volvemos al modelo de nuestro enemigo
Y renombramos el acople pegando el original
Ahora añadimos un recurso de previsualización
clic derecho
Recurso de previsualización 
SMK Pistol
Acomoda el arma a tu enemigo

Modificar el modelo de arma y añadirla a un Spawn

Seleccionar las siguientes carpetas:
Contenido 
Variant Shooter
Blueprints
Pickups
Weapons
BP_ShooterWeapon_Pistol o Rifle
Abrir editor de Blueprints completo
Visor seleccionamos el modelo
Detalles
Malla
Skeletal Mesh Asset
Cambiarlo al Asset de tu arma
(Yo no pude cambiar de forma exacta el modelo del arma ya que requería un SMK para ser cambiado. Pero pude eliminar los skeletal mesh y añadir el del modelo del arma)

Cambiar los modelos en los pawns
Contenido 
Variant Shooter
Blueprints
Pickups
DT_Weaponslist
Seleccionar el arma
Static Mesh cambiarla al modelo de tu arma

Integrar un arma nueva

Seleccionar y arrastrar al visor de la escena el arma de tu paquete de amras
	
