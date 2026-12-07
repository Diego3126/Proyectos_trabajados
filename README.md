<div align="center">

<img src="https://github.com/Diego3126.png" width="120" alt="Diego3126"/>

# 🚀 Proyectos trabajados

**Diego Fernando España Valderrama**
Estudiante de Ingeniería de Sistemas · UCEVA

![Repositorios](https://img.shields.io/badge/Repositorios-10-FF8C42?style=for-the-badge)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

[Web](#-aplicaciones-web) •
[Móvil](#-aplicaciones-móviles) •
[Microservicios](#-microservicios)

</div>

---

## 🌐 Aplicaciones web

| Proyecto | Descripción | Tecnologías |
|---|---|---|
| 🍽️ [**Menú RAumentada**](https://github.com/Diego3126/Menu_RAumentada) | Menú de restaurante con realidad aumentada, pedidos, vista de cocina y panel de administración | JavaScript · Express · PostgreSQL |
| ♻️ [**EcoUCEVA**](https://github.com/Diego3126/residuos_uceva) | Plataforma institucional de gestión de residuos con gamificación | React · Express · PostgreSQL |

## 📱 Aplicaciones móviles

| Proyecto | Descripción | Tecnologías |
|---|---|---|
| 📚 [**StudyManager**](https://github.com/Diego3126/study_manager) | Agenda académica con prioridades, modo Pomodoro y estadísticas | Flutter · SQLite · Firebase |
| 🚦 [**Accidentes Tuluá**](https://github.com/Diego3126/parcial_2) | Estadísticas de accidentes de tránsito y CRUD de establecimientos | Flutter · Dio · datos.gov.co |
| 🇨🇴 [**Colombia App**](https://github.com/Diego3126/parcial_2_datos_abiertos) | Departamentos, presidentes, atracciones y platos típicos de Colombia | Flutter · API Colombia |

## 🧩 Microservicios

| Proyecto | Descripción | Tecnologías |
|---|---|---|
| 🧭 [**eureka-server**](https://github.com/Diego3126/eureka-server) | Descubrimiento de servicios | Spring Cloud Eureka |
| 🧾 [**pedido-service**](https://github.com/Diego3126/pedido-service) | Consulta productos de forma síncrona | OpenFeign · Eureka |
| 🛒 [**producto-service-async**](https://github.com/Diego3126/producto-service-async) | Publica listas de productos | Spring Boot · RabbitMQ |
| 📦 [**pedido-service-async**](https://github.com/Diego3126/pedido-service-async) | Consume los pedidos de la cola | Spring Boot · RabbitMQ |
| 📖 [**libreria-service**](https://github.com/Diego3126/libreria-service) | Base de un servicio de librerías *(en desarrollo)* | Spring Boot · JPA · PostgreSQL |

### Cómo se relacionan

```mermaid
flowchart LR
    subgraph Síncrona
        PS[pedido-service] -->|se registra| E[eureka-server]
    end
    subgraph Asíncrona
        PRA[producto-service-async] --> MQ[(RabbitMQ)] --> PEA[pedido-service-async]
    end
```

---

<div align="center">

[![GitHub](https://img.shields.io/badge/Ver_mi_perfil-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Diego3126)

</div>
