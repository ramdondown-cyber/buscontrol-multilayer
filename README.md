# BusControl (Multilayer)

Proyecto: Sistema de Control de Autobuses (Arquitectura multicapa)

Descripción

Esta solución contiene tres proyectos:

- BusControl.Data: Modelos, Repositorios y Singleton de conexión a SQL Server.
- BusControl.Business: Servicios de negocio (validaciones, reglas de asignación y autenticación).
- BusControl.Presentation: Aplicación Windows Forms (Login, Gestión de Choferes, Autobuses, Rutas y Asignaciones).

Este repo fue inicializado automáticamente por un asistente.

Instrucciones rápidas

1. Clona el repositorio:
   git clone https://github.com/ramdondown-cyber/buscontrol-multilayer.git
2. Abre la solución BusControl.sln en Visual Studio 2022/2023.
3. Configura la cadena de conexión en BusControl.Presentation\App.config (DefaultConnection).
4. Ejecuta el script SQL BusControlDB_Script.sql para crear las tablas y procedimientos.
5. Compila y ejecuta la aplicación.

Licencia: MIT
