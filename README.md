
---

# Desafío de Desarrollo: Sistema de Gestión Académica de Hogwarts

**Objetivo:** Desarrollar un panel administrativo tipo "Dashboard" que permita visualizar la totalidad de la población de Hogwarts en formato tabular y consultar expedientes detallados bajo demanda. Finalmente, el proyecto debe ser puesto en producción utilizando GitHub Pages.

**Tecnologías:** HTML5, Bootstrap 5, JavaScript (Fetch API), Git/GitHub.

---

## 1. Fuentes de Datos (API)

Deberás conectar tu aplicación a la **HP-API** utilizando los siguientes endpoints:

* **Listado Completo:** `https://hp-api.onrender.com/api/characters`
* **Búsqueda por ID:** `https://hp-api.onrender.com/api/character/{ID_DEL_PERSONAJE}`

---

## 2. Requerimientos de Estructura (HTML & UI)

No se te proporcionará código base. Debes construir un archivo `index.html` que cumpla con las siguientes especificaciones:

### A. Configuración Inicial

* Estructura básica de HTML5.
* Vinculación correcta de la librería **Bootstrap 5** (CSS y JS Bundle) vía CDN.

### B. Tabla de Resultados

Dentro de un contenedor principal, implementa una tabla de Bootstrap (`table`) que cumpla con lo siguiente:

* **Estilos:** Debe ser responsiva, tener filas con efecto "hover" y bordes.
* **Encabezados (`<thead>`):** Debe contener las columnas: "Nombre", "Casa", "Especie" y "Acciones".
* **Cuerpo (`<tbody>`):** Este elemento debe estar vacío inicialmente y tener un identificador (ID) único para poder ser manipulado desde JavaScript.

### C. Ventana Modal de Detalle

Implementa un componente **Modal de Bootstrap** que permanezca oculto por defecto.

* Debe tener un título dinámico (para el nombre del personaje).
* El cuerpo del modal debe estar maquetado para mostrar una imagen grande a la izquierda y una lista de datos a la derecha (Actor, Fecha de nacimiento, Patronus, etc.).
* Asegúrate de asignar IDs a los elementos HTML donde inyectarás la información (ej: `<img id="modal-img">`).

---

## 3. Requerimientos de Lógica (JavaScript)

Crea un archivo `app.js` vinculado a tu HTML y desarrolla las siguientes funcionalidades:

### Funcionalidad 1: Carga del Listado

Al cargar la página, la aplicación debe solicitar automáticamente el listado de personajes al endpoint correspondiente.

1. **Recuperación de datos:** Usa `fetch` para obtener los personajes.
2. **Renderizado en Tabla:**
* Recorre **todos** los objetos recibidos (sin límites de cantidad).
* Por cada personaje, genera una fila de tabla (`<tr>`) e inyéctala en el `<tbody>`.
* **Columna Foto:** Muestra la imagen del personaje en formato pequeño (avatar). Si el personaje no tiene imagen, muestra una imagen genérica por defecto.
* **Columna Acciones:** Debe contener un botón con el texto **"Ver"**. Este botón debe tener algún atributo de datos (ej: `data-id="..."` o un evento `onclick`) que almacene o envíe el ID único del personaje.



### Funcionalidad 2: Consulta de Expediente (Detalle)

Al hacer clic en el botón "Ver" de cualquier fila:

1. **Captura del ID:** Identifica qué personaje fue seleccionado.
2. **Petición de Detalle:** Realiza una nueva petición `fetch` al endpoint de búsqueda por ID.
3. **Poblado del Modal:**
* Con la información recibida, actualiza el contenido del Modal (título, imagen `src` y textos).
* Si algún dato viene vacío (null/string vacío), muestra el texto "Desconocido".


4. **Despliegue:** Utiliza la instancia de Bootstrap en JavaScript para mostrar el modal programáticamente.

---

## 4. Versionamiento y Despliegue (Nuevo)

Una vez finalizado el desarrollo local, deberás publicar tu aplicación en internet:

1. **Repositorio:** Crea un nuevo repositorio público en tu cuenta de **GitHub** con el nombre `hogwarts-admin-dashboard`.
2. **Carga de Código:** Sube tus archivos (`index.html`, `app.js`, etc.) a la rama principal (`main` o `master`). Asegúrate de no subir archivos basura o de sistema.
3. **GitHub Pages:**
* Ve a la configuración (*Settings*) del repositorio.
* Busca la sección **Pages**.
* Configura la fuente (*Source*) desde la rama principal (*main/root*) y guarda los cambios.


4. **Verificación:** Espera unos minutos y verifica que el enlace generado por GitHub Pages muestre tu aplicación funcionando correctamente.

---

## 5. Criterios de Aceptación

Para dar el ejercicio por finalizado, tu entrega debe cumplir:

* [ ] **Repositorio Correcto:** El código está alojado en GitHub y se puede leer claramente.
* [ ] **Despliegue Funcional:** La aplicación es accesible desde una URL pública (GitHub Pages) y no presenta errores de "404 Not Found" en la consola al cargar recursos.
* [ ] **Visualización Masiva:** La tabla muestra el listado completo de personajes.
* [ ] **Interactividad:** Los botones "Ver" abren el modal con la información correcta del personaje seleccionado.
* [ ] **Manejo de Imágenes:** No deben verse iconos de "imagen rota"; existen reemplazos para imágenes faltantes.