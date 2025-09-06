# Logo de la aplicación 

<img width="1024" height="1024" alt="Logo PETZY para tu mascota" src="https://github.com/user-attachments/assets/10f0e3ca-9c65-4fa3-b05e-9cf6e2b10563" />

En este logo quisimos resaltar nuestro amor por los animales, poniendo una patita como logo principal, además, tiene el slogan "Todo para tu mascota en un solo lugar", ya que ese es nuestra fin, que nuestros usuarios encuentren todo para su mascota en nuestro sitio.


# Descripción de la aplicación

**Petzy** es un marketplace en línea para productos y servicios dirigidos a mascotas (perros y gatos).  
Ofrece desde alimentos, juguetes y medicinas hasta servicios veterinarios, baño y peluquería.  

La plataforma busca ser **amigable, centralizada y segura**, permitiendo a los dueños de mascotas:
- Comprar productos de forma rápida.
- Reservar servicios especializados.
- Pagar directamente en la aplicación.
- Recibir los pedidos de forma eficiente.


# Integrantes del equipo

- Sara Pineda  
- Samuel Valencia  
- Juan Fernando Romero  


# Funcionalidades interesantes

Además de las operaciones básicas (CRUD), nuestra aplicación implementa:

1. **Búsqueda avanzada de productos y servicios**  
   - Archivo: `products/views.py`  

2. **Top 3 productos más vendidos**  
   - Archivo: `reports/views.py`  

3. **Generación de factura en PDF**  
   - Archivo: `orders/views.py`  

4. **Top 4 servicios más reservados**  
   - Archivo: `reports/views.py`  


# Estilo de programación y buenas prácticas

En este proyecto seguimos la guía PEP8 y las buenas prácticas de Django: el código debe estar en inglés, indentado con 4 espacios, con longitud máxima de línea de 100 caracteres, nombres claros y consistentes, evitando duplicación de código (principio DRY). Los modelos deben heredar de models.Model, tener nombres en singular, usar verbose_name y help_text, definir relaciones explícitas (ForeignKey, ManyToManyField), y métodos personalizados en snake_case. Las vistas deben implementarse preferiblemente como Class-Based Views, con nombres en CamelCase si son clases o en snake_case si son funciones, evitando lógica de negocio en las vistas y usando try/except para manejar errores. Los templates deben ser .html, usar herencia ({% extends "base.html" %}), estar organizados por app y contener solo presentación, sin lógica compleja. Las URLs deben declararse en cada urls.py, con rutas claras y usando name para su identificación. Los formularios deben construirse con forms.ModelForm, validando datos con clean_<campo>(). Cada archivo debe incluir en la cabecera autor, fecha y descripción, y las funciones o clases deben documentarse con docstrings. Se recomienda escribir pruebas en tests.py con pytest o unittest, y mantener configuraciones sensibles (como claves y contraseñas) en variables de entorno, nunca en el repositorio.

# Diagrama de clases

<img width="716" height="1600" alt="image" src="https://github.com/user-attachments/assets/0a11eb88-3cb1-4d84-9891-61936c599d91" />


# Diagrama de arquitectura

<img width="2210" height="3840" alt="Untitled diagram _ Mermaid Chart-2025-09-06-035440" src="https://github.com/user-attachments/assets/ba2415ac-e858-4ff3-9f29-42df9de970bd" />


# Modelo verbal

El proyecto **Petzy** consiste en el desarrollo de un marketplace web para mascotas que centralice productos (alimentos, juguetes, medicinas) y servicios (consultas veterinarias, baño, peluquería).  

- **Alcance**: permitir a los usuarios acceder a todos los productos y servicios necesarios para sus mascotas en un solo lugar, realizar compras y pagos en línea, y gestionar pedidos de manera eficiente.  
- **Actores principales**:  
  - **Usuario Final**: dueño de mascotas que compra productos y agenda servicios.  
  - **Administrador**: gestiona productos, servicios, usuarios y pedidos.  
  - **Proveedores/Veterinarios**: ofrecen productos y servicios dentro de la plataforma.  
- **Beneficios**: mejorar la experiencia de los dueños de mascotas centralizando la oferta, reduciendo tiempos de búsqueda y compra, y garantizando seguridad en las transacciones.


