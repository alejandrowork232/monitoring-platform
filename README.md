# Monitoring Platform

Plataforma de monitorización inspirada en UptimeRobot desarrollada con Laravel, PostgreSQL, Redis y Python.

## Objetivo

Construir una plataforma capaz de monitorizar servicios HTTP/HTTPS, almacenar métricas históricas y generar alertas automáticas.

## Características principales

* Registro y autenticación de usuarios.
* Gestión de proyectos.
* Monitores HTTP y HTTPS.
* Medición de uptime y latencia.
* Dashboard con métricas históricas.
* Alertas mediante Email, Discord y Telegram.
* Arquitectura basada en colas y workers.

## Stack tecnológico

### Backend

* Laravel
* PHP 8.x

### Base de datos

* PostgreSQL

### Cache y colas

* Redis

### Workers

* Laravel Queues
* Python

### Frontend

* Blade
* Vue.js (futuro)

### Infraestructura

* Docker
* Docker Compose

### CI/CD

* GitHub Actions

## Arquitectura general

* API REST centralizada en Laravel.
* Redis como sistema de colas.
* Workers asíncronos para comprobaciones.
* PostgreSQL para persistencia.
* Docker para contenerización.

## Estructura del proyecto

```text
backend-laravel/
workers-python/
docker/
docs/
```

## Roadmap

### Julio

* Docker
* PostgreSQL
* Redis
* Laravel
* Auth
* CRUD de monitores

### Agosto

* Queues
* Workers
* Dashboard
* Métricas históricas

### Septiembre

* Alertas
* Deploy
* CI/CD
* Producción

## Estado actual

🚧 Proyecto en desarrollo.
