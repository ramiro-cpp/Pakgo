# 📦 PACKGO

Sistema web de gestión logística para una empresa de paquetería con múltiples sucursales. Permite registrar envíos, organizar el transporte de paquetes entre sucursales y controlar la llegada de esos transportes a destino.

Trabajo práctico desarrollado para la materia **Programación Orientada a Objetos**.

## ¿Qué permite hacer?

- **Seleccionar sucursal**: cada operador elige desde qué sucursal está trabajando.
- **Registrar paquetes**: carga de peso, destinatario y dirección de entrega, con generación automática de número de envío.
- **Armar transportes**: selección de una sucursal destino y de los paquetes pendientes que viajarán en ese transporte.
- **Registrar llegadas**: marcar como recibidos los transportes pendientes en una sucursal.
- Mensajes de confirmación/error para cada operación (éxito, sin selección, errores de base de datos).

## Tecnologías

- **Python 3.12** + **Flask** (backend y ruteo)
- **Flask-SQLAlchemy** (ORM)
- **SQLite** (base de datos)
- **Jinja2** (templates HTML)
- HTML/CSS propio para cada vista

## Estructura del proyecto

```
practico/
├── app.py                # Rutas y lógica de la aplicación
├── models.py              # Modelos: Sucursal, Repartidor, Transporte, Paquete
├── config.py               # Configuración de la base de datos
├── database/
│   └── datos.sqlite3       # Base de datos SQLite
├── static/
│   ├── css/                 # Estilos por vista
│   └── img/
└── templates/                # Vistas HTML (Jinja2)
```

## Modelo de datos

- **Sucursal**: número, provincia, localidad, dirección. Relacionada con repartidores, transportes y paquetes.
- **Paquete**: número de envío, peso, destinatario, dirección, estado de entrega, sucursal de origen, transporte y repartidor asignados.
- **Transporte**: número, fecha/hora de salida y llegada, sucursal destino.
- **Repartidor**: número, nombre, DNI, sucursal a la que pertenece.

## Cómo correrlo localmente

1. Clonar el repositorio y entrar a la carpeta del proyecto.
2. Instalar dependencias (usa `Pipfile`, también se puede instalar manualmente):
   ```bash
   pip install flask flask-sqlalchemy
   ```
3. Ajustar la ruta de la base de datos en `config.py` a una ruta local válida.
4. Ejecutar:
   ```bash
   python app.py
   ```
5. Abrir `http://localhost:5000` en el navegador.

## Notas

Este proyecto fue un trabajo académico enfocado en practicar modelado de datos, relaciones entre tablas y manejo de sesiones en Flask. No está pensado como una aplicación en producción (por ejemplo, faltan validaciones de seguridad como manejo de variables de entorno para claves sensibles).
