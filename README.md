# 📘 Plantilla de Documentación Técnica (README.md)
> **Materia:** Implementación de Aplicaciones Web  
> **Semana 14:** Documentación Técnica, Estructura y Proceso de Despliegue  
> **Instrucciones:** `[Este documento tiene como finalidad describir los aspectos de mi proyecto web Prevencion del bullying, incluyendo el proposito, describiendo todo tipo de archivo incluyendo asi la estructura, la configuracion de la base de datos, las medidas de sanitizacion y limpieza para filtrar datos]`

---

## 📌 1. Información General del Proyecto

* **Nombre del Proyecto:** `[Hablemos del bullying]`
* **Institución:** `[Centro de Bachillerato Tecnologico industrial y de servicios No.49]`
* **Equipo de Desarrollo / Autores:**
  * `[Kenia Sánchez - Desarrollo del sitio web, diseño, programación, conexiones de base de datos y documentación tecnica.]`
* **Grupo y Turno:** `[5º Semestre - Grupo E]`
* **Profesor(a):** `[Dunia Luna Martínez]`
* **Enlace al Repositorio en GitHub:** `[https://github.com/keniiiiaasanchez/prevencion-bullying-web]`
* **Enlace al Sitio Web Publicado:** `[https://prevencionbullyingsmk.infinityfreeapp.com/]`

---

## 🎯 2. Descripción General y Propósito del Sitio

### 2.1 ¿Qué es este sitio web?
`[Hablemos del bullying es un sitio web creado con fines educativos, se hizo con el fin de informar y crear conciencia sobre el acoso escolar. En este se explica lo que es el bullying, cuales son sus diferentes tipos, las consecuencias y las formas de como prevenirlo. Además, cuenta con distintos espacios interactivos en los que los usuarios pueden contestar un formulario , enviar sugerencias, compartir experiencias y expresar sus sentimientos. Este proyecto busca formentar el respeto, la empatía y una convivencia escolar con cero violencia.]`

### 2.2 Problema que resuelve
* `[Falta de informacion sobre el bullying: El sitio web ofrece informacion sobre que es el acoso escolar, sus tipos, consecuencias y las formas de prevenirlo, ayudando a que los estudiantes puedan reconocer estas situaciones.]`
* `[Falta de espacios para experesarse: El sitio cuenta con un formulario y secciones donde los usuarios pueden compartir sus experiencias, enviar sugerenicas y expresar sus opiniones.]`

### 2.3 Público Objetivo
1. **Estudiantes:** Para informarse sobre el bullying, y que de esta manera identifiquen como prevenirlo. Asimismo se den cuenta de que no todo lo que hacen esta bien
2. **Maestros, Autoridades, Padres y Expertos:** Se usa como un recurso educativo para que sepan como abordar un tema, para que al momento de que una situacion se presente, no esten en completa ignorancia.
3. **Comunidad escolar:**Con el fin de promover una convivencia basada en el respeto y la empatia.

---

## 💻 3. Requisitos del Sistema y Stack Tecnológico

|   Capa / Herramienta     | Tecnología / Programa | Versión Recomendada | Función en el Proyecto |
| :--- | :--- | :--- | :--- |
| **Frontend**             | HTML5 y CSS3 | Estándares HTML5 y CSS3 | Estructura, contenido y diseño visual del sitio web. |
| **Backend**              | PHP | Compatible con InfinityFree | Procesamiento de formularios y conexión con la base de datos. |
| **Base de Datos**        | MySQL | Compatible con el hosting | Almacenamiento de mensajes, respuestas y sugerencias. |
| **Servidor Local**       | XAMPP | Versión compatible con PHP y MySQL | Ejecución y pruebas del proyecto en un entorno local. |
| **Hosting Remoto**       | InfinityFree | Servicio de hosting | Publicación del sitio web en Internet. |
| **Gestión BD Remota**    | phpMyAdmin | Proporcionado por InfinityFree | Administración de la base de datos y sus tablas. |
| **Transferencia FTP**    | FileZilla | Versión instalada | Transferencia de archivos al servidor remoto. |
| **Control de Versiones** | Git y GitHub | Versiones instaladas | Registro de cambios y almacenamiento del código fuente. |
| **Editor de Código**     | [Nombre del editor] | [Versión] | Edición de los archivos HTML, CSS, PHP y JavaScript. |

---

## 📂 4. Estructura de Directorios del Proyecto
El proyecto esta organizado dentro de la carpeta htdocs y los principales archivos se encuentran en esta carpeta, mientras que javascript esta separado en su propia carpeta y las imagenes se guardaron en un formato webp.

```text
mi_proyecto_web/
├── css/ 
│   ├── index.css               # Estilos de la página principal
│   ├── botonayuda.css          # Estilos del formulario de ayuda
│   ├── saladesahogo.css        # Estilos de la sala de desahogo
│   └── reflexion.css           # Estilos de la sección de reflexión
│
├── js/
│   └── botonayuda.js           # Validaciones e interacciones del formulario
│
├── img/
│   ├── logotipo.webp           # Logotipo del sitio web
│   ├── bullying1.webp          # Imagen informativa sobre el bullying
│   ├── bullying2.webp          # Imagen informativa sobre el bullying
│   ├── bullying5.webp          # Imagen informativa sobre el bullying
│   ├── bullying6.webp          # Imagen informativa sobre el bullying
│   └── bullying7.webp          # Imagen informativa sobre el bullying
│
├── index.html                 # Página principal del sitio web
├── botonayuda.php             # Formulario de ayuda sobre el bullying
├── formulariog.php            # Procesamiento de respuestas del formulario
├── sugerenciag.php            # Procesamiento de sugerencias
├── saladesahogo.php           # Sala de desahogo y almacenamiento de experiencias
├── reflexion.php              # Procesamiento de mensajes y sugerencias
├── db.php                     # Conexión PDO a la base de datos MySQL                
└── README.md                  # Documentación técnica del proyecto
```

### Descripción de Archivos Clave:
* **index.html:** Página principal del proyecto. Contiene información educativa sobre el bullying y enlaces a las diferentes secciones del sitio.
* **index.css:** Hoja de estilos de la página principal. Define los colores, tamaños, distribución y adaptación del contenido a computadoras y celulares.
* **botonayuda.php:** Contiene el formulario de preguntas relacionadas con situaciones de bullying.
* **botonayuda.css:** Define el diseño visual del formulario de ayuda.
* **formulariog.php:** Recibe, valida y procesa las respuestas del formulario para almacenarlas en la base de datos.
* **sugerenciag.php:** Procesa las sugerencias enviadas por los usuarios, incluyendo el correo electrónico.
* **saladesahogo.php:** Contiene el espacio para compartir experiencias y procesa su almacenamiento en la base de datos.
* **saladesahogo.css:** Define los estilos de la sala de desahogo.
* **reflexion.php:** Gestiona los mensajes y sugerencias enviados desde la sección de reflexión.
* **reflexion.css:** Contiene los estilos de la sección de reflexión.
* **db.php:** Establece la conexión con la base de datos MySQL mediante PDO.
* **botonayuda.js:** Contiene las validaciones e interacciones del formulario de ayuda.
* **README.md:** Archivo que contiene la documentación técnica del proyecto.

---

## 🛠️ 5. Guía de Instalación y Configuración Local (XAMPP)

1. **Obtener el proyecto:**Descargar los archivos del proyecto o clonar el repositorio de github
git clone https://github.com/keniiiiaasanchez/prevencion-bullying-web
2. **Preparar el servidor local:** Instalar Xampp y abrir Xampp control panel. Iniciar los servicios de apache y mysql.
3. **Colocar los archivos:**Copar la carpeta del proyecto dentro de la carpeta htdocs de Xampp.
4. **Crear la base de datos:** Entrar a https://localhost/phpmyadmin y crear una base de datos local.
5. **Importar las tablas:** Utilizar una exportacion de SQL de la base de datos original para importar las tablas necesarias en la base de datos local. 
6. **Configurar db.php:** Adaptar los datos de conexion al entorno local.
7. **Probar el proyecto:** Abrir el navegador y acceder a la direccion local correspondiente.
---

## 🚀 6. Guía de Despliegue en Producción (InfinityFree + FileZilla)
El sitio web se encuentra publicado mediante el servicio de hosting InfinityFree. Para realizar el despliegue se llevaron a cabo los siguientes pasos.
1. **Crear Base de Datos Remota:** Desde el panel de infinityfree se creo una base de datos mysql 
2. **Administrar la base de datos:** Se accedio a phpmyadmin  desde el panel del hostin para crear y administrar las tablas utilizadas por el proyecto.
3. **Configurar la conexion:** El archivo db.php contiene la conexion PDO con los datos que infinityfree proporciona.
   *Servidor mysql
   *Nombre de la base de datos
   *Usuario de la base de datos 
   *Contraseña asignada
4. **Conectar mediante FileZilla:** Se uso fillezilla para establecer una conexion ftp con el servidor de infinityfree mediante los datos proporciodanod por el servicio de hosting
5. **Transferir los archivos:** Se subieron los archivos del proyecto a la carpeta publica htdocs.
6. **Verificar la publicación:**  Se abrio la dirección del sitio para comprobar que las páginas, imágnes, formularios y conexiones funcionaran correctamente. 

Direccion:https://prevencionbullyingsmk.infinityfreeapp.com/
---

## 🛡️ 7. Arquitectura de Datos y Seguridad Web

### 7.1 Esquema de la Tabla `mensajes`
**Tabla: `mensajes`**

| Campo | Tipo de dato | Llave | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | INT(11) | PRIMARY KEY, AUTO_INCREMENT | Identificador único de cada mensaje. |
| `mensaje` | TEXT | NOT NULL | Contenido del mensaje enviado por el usuario. |
| `fecha` | TIMESTAMP | — | Fecha y hora del registro. Su valor predeterminado es CURRENT_TIMESTAMP. |

**Tabla: `formulario`**

| Campo | Tipo de dato | Llave | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | INT(11) | PRIMARY KEY, AUTO_INCREMENT | Identificador único de cada registro. |
| `pregunta1` | ENUM('si', 'no') | — | Respuesta a la pregunta 1. |
| `pregunta2` | ENUM('si', 'no') | — | Respuesta a la pregunta 2. |
| `pregunta3` | ENUM('si', 'no') | — | Respuesta a la pregunta 3. |
| `pregunta4` | ENUM('si', 'no') | — | Respuesta a la pregunta 4. |
| `pregunta5` | ENUM('si', 'no') | — | Respuesta a la pregunta 5. |
| `pregunta6` | ENUM('si', 'no') | — | Respuesta a la pregunta 6. |
| `pregunta7` | ENUM('si', 'no') | — | Respuesta a la pregunta 7. |
| `pregunta8` | ENUM('si', 'no') | — | Respuesta a la pregunta 8. |
| `pregunta9` | ENUM('si', 'no') | — | Respuesta a la pregunta 9. |
| `pregunta10` | ENUM('si', 'no') | — | Respuesta a la pregunta 10. |
| `pregunta11` | ENUM('si', 'no') | — | Respuesta a la pregunta 11. |
| `pregunta12` | ENUM('si', 'no') | — | Respuesta a la pregunta 12. |
| `pregunta13` | ENUM('si', 'no') | — | Respuesta a la pregunta 13. |
| `pregunta14` | ENUM('si', 'no') | — | Respuesta a la pregunta 14. |
| `pregunta15` | ENUM('si', 'no') | — | Respuesta a la pregunta 15. |
| `pregunta16` | ENUM('si', 'no') | — | Respuesta a la pregunta 16. |
| `pregunta17` | ENUM('si', 'no') | — | Respuesta a la pregunta 17. |
| `pregunta18` | ENUM('si', 'no') | — | Respuesta a la pregunta 18. |
| `pregunta19` | ENUM('si', 'no') | — | Respuesta a la pregunta 19. |
| `pregunta20` | ENUM('si', 'no') | — | Respuesta a la pregunta 20. |
| `pregunta21` | ENUM('si', 'no') | — | Respuesta a la pregunta 21. |
| `pregunta22` | ENUM('si', 'no') | — | Respuesta a la pregunta 22. |
| `pregunta23` | ENUM('si', 'no') | — | Respuesta a la pregunta 23. |
| `pregunta24` | ENUM('si', 'no') | — | Respuesta a la pregunta 24. |
| `pregunta25` | ENUM('si', 'no') | — | Respuesta a la pregunta 25. |
| `pregunta26` | ENUM('si', 'no') | — | Respuesta a la pregunta 26. |
| `pregunta27` | ENUM('si', 'no') | — | Respuesta a la pregunta 27. |
| `pregunta28` | ENUM('si', 'no') | — | Respuesta a la pregunta 28. |
| `pregunta29` | ENUM('si', 'no') | — | Respuesta a la pregunta 29. |
| `pregunta30` | ENUM('si', 'no') | — | Respuesta a la pregunta 30. |
| `fecha` | TIMESTAMP | — | Fecha y hora del registro. Su valor predeterminado es CURRENT_TIMESTAMP. |
| `genero` | ENUM('hombre', 'mujer') | — | Género seleccionado por el usuario. |
| `edad` | TINYINT(3) UNSIGNED | — | Edad del usuario en años. |

**Tabla: `saladesahogo`**

| Campo | Tipo de dato | Llave | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | INT(11) | PRIMARY KEY, AUTO_INCREMENT | Identificador único de cada historia. |
| `historia` | TEXT | — | Contenido de la historia o experiencia compartida por el usuario. |
| `fecha` | TIMESTAMP | — | Fecha y hora del registro. Su valor predeterminado es CURRENT_TIMESTAMP. |

**Tabla: `sugerencias`**

| Campo | Tipo de dato | Llave | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | INT(11) | PRIMARY KEY, AUTO_INCREMENT | Identificador único de cada sugerencia. |
| `sugerencia` | TEXT | — | Contenido de la sugerencia enviada por el usuario. |
| `fecha` | TIMESTAMP | — | Fecha y hora del registro. Su valor predeterminado es CURRENT_TIMESTAMP. |
| `correo` | VARCHAR(200) | — | Correo electrónico del usuario que envía la sugerencia. |

### 7.2 Medidas de Seguridad

Durante el desarrollo del proyecto se implementaron diferentes medidas para proteger la información y garantizar un manejo adecuado de los datos enviados por los usuarios:

1. **Consultas Preparadas PDO:** Se utilizan consultas preparadas mediante PDO para evitar que los datos ingresados por los usuarios se interpreten como instrucciones SQL, reduciendo el riesgo de inyección SQL.

2. **Sanitización XSS:** Se utiliza la función `htmlspecialchars()` para convertir caracteres especiales en las salidas de texto y evitar que contenido HTML o JavaScript ingresado por los usuarios se ejecute en el navegador.

3. **Validación de Doble Capa:** Se implementan validaciones en HTML5 del lado del cliente y comprobaciones en PHP del lado del servidor. Esto permite verificar campos obligatorios, formatos, longitudes y rangos de edad antes de almacenar la información.

4. **Protección de Credenciales:** Los datos de conexión a la base de datos se mantienen en el archivo `db.php` y no deben publicarse en repositorios públicos.

5. **Manejo de Errores:** Se utilizan excepciones y mensajes de respuesta para controlar posibles fallos durante la conexión y el procesamiento de los formularios.
---

## 📊 8. Control de Calidad: Pruebas y Rendimiento

* **Pruebas Funcionales:** Se hizo la verificacion de envios de respuestas como lo es el formulario, sugerencia, mensaje de reflexion y las experiencias propias.
* **Auditoría Lighthouse:** Las auditorias se ejecutaron desde el navegador chrome
 utilizando la emulación móvil Moto G Power y conexión 4G lenta, se obtuvieron los siguientes resultados: Rendimiento **99**, Accesibilidad **100**, Buenas prácticas **100** y SEO **91**. Los indicadores FCP, LCP y Speed Index fueron de **1.6 segundos**, el TBT fue de **0 ms** y el CLS de **0**.

---

## 🔄 9. Flujo de Trabajo con Git y GitHub

```bash
El proyecto se encuentra en proceso de publicación en GitHub para mantener una copia de los archivos y facilitar el seguimiento de los cambios realizados durante su desarrollo.

* **Repositorio:** '[https://github.com/keniiiiaasanchez/prevencion-bullying-web].'
* **Control de versiones:** Se utilizará GitHub para almacenar los archivos del proyecto y conservar sus actualizaciones.
* **Documentación:** El archivo README.md contiene la información técnica, estructura, instalación y despliegue del sitio web.
```

---

## 📝 10. Conclusiones

En conclusion, con este proyecto pude poner en práctica lo que he aprendido durante la materia de Implementación de Aplicaciones Web. Al principio fue un trabajo totalmente dificil, hasta que poco a poco fui logrando que cada parte de la página funcionara correctamente.
Aprendí a trabajar con HTML, CSS, JavaScript, PHP y MySQL, además de conectar los formularios con la base de datos y solucionar problemas que fueron apareciendo durante el desarrollo.
También pude mejorar el diseño de la página, hacer que se adaptara a computadoras y celulares y revisar su funcionamiento mediante pruebas y auditorías.
Me siento satisfecha con el resultado porque logré terminar y publicar mi página web. Espero que pueda servir para informar y crear conciencia sobre el bullying, y que las personas comprendan la importancia de no quedarse calladas ante este problema.


