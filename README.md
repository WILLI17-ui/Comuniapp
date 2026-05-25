# ComuniApp

Directorio digital de servicios y emprendimientos para comunidades residenciales.

---

## Descripcion general

ComuniApp es una aplicacion web disenada para centralizar y organizar los servicios, productos
y emprendimientos ofrecidos por los residentes de un conjunto residencial. La plataforma surge
como respuesta a una problematica real identificada en la ciudadela Ciudad La Salle Galet,
ubicada al norte de Bogota, donde la comunicacion sobre servicios locales se realizaba
exclusivamente a traves de grupos de WhatsApp, generando desorden, perdida de informacion
y baja visibilidad para los emprendedores.

La aplicacion funciona como un directorio estructurado que conecta a los residentes con los
emprendedores de la comunidad, sin depender de canales informales de mensajeria.

---

## Objetivo del proyecto

Disenar e implementar una aplicacion web que permita organizar y visualizar los servicios y
emprendimientos locales disponibles dentro de una comunidad residencial, facilitando la
comunicacion entre residentes y proveedores mediante una interfaz clara, accesible y funcional.

---

## Funcionalidades principales

### Para residentes (sin necesidad de registro)
- Consultar el directorio completo de emprendimientos organizados por categoria.
- Buscar servicios por palabras clave desde cualquier pantalla.
- Filtrar emprendimientos por categoria desde la barra lateral del directorio.
- Ver el perfil detallado de cada emprendimiento: descripcion, horario y ubicacion.
- Contactar al proveedor directamente por WhatsApp con un solo clic.

### Para emprendedores (requiere registro)
- Crear una cuenta con nombre, correo y contrasena.
- Acceder al panel de gestion personal (dashboard).
- Publicar nuevos emprendimientos con informacion completa: nombre, categoria, descripcion,
  horario, torre de ubicacion y numero de WhatsApp.
- Consultar el listado de emprendimientos registrados en la plataforma.

---

## Tecnologias utilizadas

| Capa | Tecnologia |
|------|-----------|
| Estructura | HTML5 semantico |
| Estilos | CSS3 con variables personalizadas (Design Tokens) |
| Logica | JavaScript ES6+ (Vanilla, sin frameworks) |
| Tipografia | Google Fonts: Fraunces (display) + DM Sans (cuerpo) |
| Persistencia | localStorage del navegador (simulacion de base de datos) |
| Despliegue | GitHub Pages |

No se utilizaron frameworks de JavaScript ni librerias externas de componentes, con el objetivo
de mantener el proyecto ligero, independiente y completamente entendible desde el codigo fuente.

---

## Estructura del proyecto

```
comuniapp/
|
|-- index.html                  Pagina principal (Home)
|
|-- css/
|   |-- styles.css              Sistema de diseno: tokens, tipografia, componentes base
|   |-- pages.css               Estilos especificos por pagina
|
|-- js/
|   |-- app.js                  Logica completa de la aplicacion
|
|-- pages/
|   |-- directorio.html         Directorio de servicios con filtros y busqueda
|   |-- emprendimiento.html     Perfil detallado de un emprendimiento
|   |-- login.html              Inicio de sesion para emprendedores
|   |-- registro.html           Creacion de cuenta para nuevos emprendedores
|   |-- dashboard.html          Panel de gestion del emprendedor
|
|-- README.md                   Documentacion del proyecto
|-- .gitignore                  Archivos excluidos del repositorio
```

### Descripcion de archivos clave

**`css/styles.css`**
Contiene el sistema de diseno completo mediante variables CSS (Design Tokens):
paleta de colores, escala tipografica, espaciado, sombras, radios de borde y
transiciones. Incluye tambien todos los componentes reutilizables: navbar, botones,
tarjetas, formularios, categorias, footer y utilidades.

**`css/pages.css`**
Estilos complementarios especificos para cada pagina: layout del directorio con
sidebar, layout del dashboard, perfil de emprendimiento, seccion de pasos y
adaptaciones responsivas.

**`js/app.js`**
Archivo JavaScript unico que contiene cuatro modulos principales:
- `Store`: capa de datos con emprendimientos de ejemplo y gestion de sesion en localStorage.
- `Nav`: componente de navegacion con scroll, menu movil y actualizacion de enlaces segun sesion.
- `HomePage`, `DirectoryPage`, `BusinessPage`, `AuthPage`, `DashboardPage`: modulos de pagina
  que se inicializan automaticamente segun la URL activa.

---

## Instrucciones para instalacion y ejecucion local

### Requisitos previos

- Navegador web moderno (Chrome, Firefox, Edge o Safari en versiones recientes).
- Git instalado en el sistema.
- No se requiere Node.js, servidor local ni ninguna instalacion adicional.

### Pasos

**1. Clonar el repositorio**

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
cd TU_REPOSITORIO
```

**2. Abrir la aplicacion**

Abre el archivo `index.html` directamente en tu navegador. No requiere servidor.

En sistemas con Visual Studio Code puedes usar la extension **Live Server** para
una experiencia de recarga automatica:

```
Clic derecho sobre index.html > Open with Live Server
```

**3. Navegar la aplicacion**

- La pagina de inicio carga automaticamente emprendimientos de ejemplo desde
  el almacenamiento local del navegador.
- Para explorar el flujo de emprendedor: ve a `pages/registro.html`, crea una cuenta
  y accede al panel de gestion.
- Puedes publicar nuevos emprendimientos desde el dashboard y verlos reflejados
  inmediatamente en el directorio.

---

## Pantallas principales

### Inicio (index.html)
Banner principal con buscador integrado, estadisticas del conjunto, categorias
disponibles con filtro directo al directorio, emprendimientos destacados en formato
de tarjetas, seccion de pasos de uso y llamada a la accion para emprendedores.

### Directorio (pages/directorio.html)
Layout de dos columnas con barra lateral de categorias y grilla de emprendimientos.
Filtra en tiempo real por categoria (desde la sidebar) o por texto (desde el buscador).
Muestra el conteo dinamico de resultados y estado vacio con opcion de reseteo.

### Perfil de emprendimiento (pages/emprendimiento.html)
Vista detallada con nombre, categoria, descripcion completa, horario de atencion,
torre del conjunto y boton de contacto por WhatsApp que abre una conversacion
predefinida con el numero del proveedor.

### Inicio de sesion (pages/login.html)
Formulario centrado con validacion de campos en el cliente. Redirige al dashboard
al autenticarse correctamente.

### Registro (pages/registro.html)
Formulario de creacion de cuenta con validacion de todos los campos, incluyendo
coincidencia de contrasenas. Redirige al dashboard tras el registro exitoso.

### Panel de gestion (pages/dashboard.html)
Vista protegida que redirige al login si no hay sesion activa. Incluye estadisticas
del conjunto, listado de emprendimientos existentes y formulario para publicar
nuevos servicios en el directorio.

---

## Estado del proyecto

El proyecto se encuentra en estado de prototipo funcional (MVP - Producto Minimo Viable),
desarrollado como entrega academica para la asignatura Diseno de Aplicaciones Web de la
Corporacion Universitaria Iberoamericana.

Las siguientes funcionalidades estan operativas:

- Navegacion completa entre todas las pantallas.
- Busqueda y filtrado de emprendimientos en tiempo real.
- Sistema de autenticacion simulado con sesion persistente.
- Publicacion de nuevos emprendimientos desde el dashboard.
- Contacto por WhatsApp con mensaje predefinido.

Funcionalidades excluidas del MVP (posibles mejoras futuras):

- Backend real con base de datos persistente.
- Sistema de carga de imagenes.
- Calificaciones y resenas de emprendimientos.
- Chat interno entre residentes y emprendedores.
- Geolocalización dentro del conjunto.
- Panel de administracion del conjunto.

---

## Informacion del desarrollador

**Nombre:** William Fabian Parra

**Institucion:** Corporacion Universitaria Iberoamericana

**Programa:** Ingenieria de Software

**Asignatura:** Diseno de Aplicaciones Web

**Docente:** Diana Toquica

**Periodo:** Mayo 2026

---

## Licencia

Este proyecto fue desarrollado exclusivamente con fines academicos. No esta autorizado su
uso comercial sin consentimiento expreso del autor.
