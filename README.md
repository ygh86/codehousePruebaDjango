# proyectoFinal_Hermida

## Playground Final Project: Blog de Eventos
Este proyecto implementa todos los requisitos base de la consigna:

Modelo Principal: `Evento` (título, subtítulo, contenido enriquecido (CKEditor), imagen, fecha).
Autenticación: Vistas de Login, Registro, Logout y Perfil.
Vistas: Uso de mínimo 2 CBV y Mixins para gestión del Blog.

### Tecnologías Aplicadas
- Python 3
- Django Framework
- SQLite3
- HTML5 (Herencia de Templates)
- CSS3 / Bootstrap 5
- Git/GitHub (con .gitignore)

`Proyecto desarrollado en Septiembre 2025 con Pyhton, Django + Bootstrap`

# Proyecto Final – Blog/Eventos en Django

## Descripción
Aplicación web desarrollada en **Python/Django** como proyecto final.  
La app permite a los usuarios registrarse, iniciar sesión, crear y administrar eventos (con título, descripción enriquecida, imagen y fechas), así como editar su perfil personal.

## Funcionalidades principales
- **Home** con acceso a secciones principales.
- **About** en `/about/`, con información sobre el autor del proyecto.
- **Eventos (Pages)**:
  - Listado de eventos en `/pages/`.
  - Detalle de cada evento con botón “Leer más”.
  - Mensaje “No hay eventos aún” cuando la lista está vacía.
  - CRUD completo (crear, editar, eliminar) solo disponible para usuarios logueados.
- **Ubicaciones (Ubicacion)**
  - Listado de Ubicaciones en `/ubicacion/`.
  - Mensaje “No hay ubicaciones aún” cuando la lista está vacía.
  - CRUD completo (crear, editar, eliminar) solo disponible para usuarios logueados.
- **Usuarios (Accounts)**:
  - Registro de usuario (`username`, `email`, `password`).
  - Login y Logout.
  - Perfil con nombre, apellido, email, avatar y bio.
  - Edición de perfil y cambio de contraseña.
- **Admin Django** con gestión de todos los modelos.

## Tecnologías usadas
- **Python 3.10.10**
- **Django 5.2.6**
- **django-ckeditor-5** (para texto enriquecido)
- **Pillow 11.3.0** (para manejo de imágenes)
- **Bootstrap 5** (para estilos en templates)

## Estructura del proyecto
```
proyecto_final/
├── accounts/ # Gestión de usuarios, perfiles, login/register
├── blogeventos/ # App principal: eventos (modelo Evento)
├── templates/ # Templates con herencia desde base.html
├── static/ # Archivos estáticos (CSS, imágenes fijas)
├── media/ # Archivos subidos por usuarios
├── db.sqlite3 # Base de datos local
├── requirements.txt
└── README.md
```

## Instalación y ejecución
1. Clonar el repositorio:
```
   git clone https://github.com/tu_usuario/tu_repo.git
   cd tu_repo
```
2. Crear y activar entorno virtual:
```
python -m venv venv
source venv/bin/activate    # Linux/Mac
venv\Scripts\activate       # Windows
```

3. Instalar dependencias:
```
pip install -r requirements.txt
```

4. Crear la base de datos y aplicar migraciones:
```
python manage.py migrate
python manage.py createsuperuser  # crear usuario admin
```

5. Ejecutar el servidor:
```
python manage.py runserver
```

6. Acceder a la app en:
```
http://127.0.0.1:8000/
```

## Usuario de prueba
Podés registrarte directamente en /accounts/signup/ O usar el admin en /admin/ para crear usuarios.

## Video de demostración
👉 Enlace al video (YouTube/Drive)

## Licencia
Proyecto académico – uso educativo.

