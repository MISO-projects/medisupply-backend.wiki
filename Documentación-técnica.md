# Documentación Técnica Integral - MediSupply

## 1. Introducción

### 1.1 Visión General
MediSupply es una plataforma integral de gestión logística y comercial diseñada para optimizar la cadena de suministro de insumos médicos. El sistema conecta las operaciones administrativas, la fuerza de ventas en campo y la gestión logística a través de tres componentes principales interconectados.

### 1.2 Componentes del Sistema
El ecosistema MediSupply se compone de tres proyectos principales:

1.  **MediSupply Backend**: Conjunto de microservicios que orquestan la lógica de negocio, persistencia de datos y comunicación asíncrona.
2.  **MediSupply Web (SmartStock)**: Portal administrativo para gestión de inventarios, proveedores, productos y planificación logística.
3.  **MediSupply Android**: Aplicativo móvil para la fuerza de ventas y conductores, permitiendo gestión de visitas, pedidos y entregas en campo.

## 2. Visión de Arquitectura

### 2.1 Principios Arquitectónicos

La plataforma MediSupply está diseñada siguiendo los siguientes principios fundamentales:

1.  **Separación de Responsabilidades**: Cada microservicio es autónomo y responsable de un dominio específico del negocio.
2.  **Escalabilidad Horizontal**: Los servicios pueden escalar independientemente según la demanda.
3.  **Resiliencia**: Fallos en un servicio no afectan la disponibilidad de otros componentes.
4.  **Event-Driven Architecture**: Comunicación asíncrona para operaciones críticas que requieren consistencia eventual.
5.  **API-First**: Todas las funcionalidades se exponen mediante APIs REST bien documentadas (OpenAPI/Swagger).
6.  **Cloud-Native**: Diseñado para ejecutarse en contenedores y orquestadores (Kubernetes).

### 2.2 Patrones Arquitectónicos Implementados

#### 2.2.1 Backend for Frontend (BFF)
Se implementan dos BFFs especializados:
*   **BFF Web**: Optimizado para el portal administrativo, agrega datos de múltiples servicios para reducir llamadas desde el navegador.
*   **BFF Móvil**: Optimizado para la app Android, minimiza el tamaño de payloads y maneja lógica específica de dispositivos móviles.

**Ventajas**:
- Reducción de latencia (menos round-trips)
- Payloads optimizados por cliente
- Versionado independiente de APIs por frontend

#### 2.2.2 CQRS (Command Query Responsibility Segregation)
Implementado en el módulo de **Órdenes** para separar:
*   **Comandos (Escritura)**: Validación, creación y modificación de órdenes.
*   **Consultas (Lectura)**: Proyecciones optimizadas para dashboards y reportes.

**Ventajas**:
- Optimización independiente de lectura y escritura
- Escalado diferenciado según carga
- Modelos de datos especializados

#### 2.2.3 Event Sourcing (Parcial)
Los eventos críticos se publican en **Google Pub/Sub** para:
*   Auditoría inmutable de operaciones
*   Sincronización entre servicios
*   Generación de alertas en tiempo real

### 2.3 Diagrama de Arquitectura de Alto Nivel

```mermaid
graph TB
    subgraph "CAPA DE PRESENTACIÓN"
        subgraph "Frontend Web - Angular 20"
            WebPortal[Portal Administrativo]
            WebGestion[Gestión Operativa]
            WebReportes[Reportes y Dashboards]
        end
        
        subgraph "App Móvil Android - Kotlin"
            MobileFuerza[Fuerza de Ventas]
            MobileConductores[Conductores]
            MobileOffline[Modo Offline - Room DB]
        end
    end
    
    subgraph "CAPA DE GATEWAY - BFF"
        subgraph "BFF Web - FastAPI"
            BFFWebAgg[Agregación de Datos]
            BFFWebDTO[Transformación DTOs]
        end
        
        subgraph "BFF Móvil - FastAPI"
            BFFMobileOpt[Payloads Optimizados]
            BFFMobileLogic[Lógica Móvil Específica]
        end
    end
    
    subgraph "CAPA DE SERVICIOS DE NEGOCIO - Microservicios FastAPI"
        subgraph "Servicios Core"
            Auth[Autenticación<br/>JWT/Sessions]
            Productos[Productos<br/>Catálogo]
            Inventario[Inventario<br/>Stock Control]
            Logistica[Logística<br/>Rutas/Vehículos]
            Ordenes[Órdenes<br/>CQRS Pattern]
        end
        
        subgraph "Servicios de Soporte"
            Proveedores[Proveedores]
            Clientes[Clientes<br/>CRM]
            Ventas[Ventas<br/>Planes]
            Visitas[Visitas<br/>Geolocalización]
            Auditoria[Auditoría<br/>Alertas/Logs]
        end
        
        subgraph "Analítica"
            Reportes[Reportes<br/>Business Intelligence]
        end
    end
    
    subgraph "CAPA DE PERSISTENCIA"
        PostgreSQL[(PostgreSQL 17.6<br/>- Base de datos relacional<br/>- Schemas por servicio<br/>- Transacciones ACID)]
        Redis[(Redis<br/>- Caché de consultas<br/>- Sesiones de usuario<br/>- Rate limiting)]
    end
    
    subgraph "MENSAJERÍA Y EVENTOS"
        PubSub[Google Cloud Pub/Sub<br/>Emulador local / GCP producción]
        Topics[Topics:<br/>• create-order-command<br/>• order-created<br/>• inventory-events<br/>• audit-events]
    end
    
    WebPortal -->|HTTPS/REST| BFFWebAgg
    WebGestion -->|HTTPS/REST| BFFWebAgg
    WebReportes -->|HTTPS/REST| BFFWebAgg
    
    MobileFuerza -->|HTTPS/REST| BFFMobileOpt
    MobileConductores -->|HTTPS/REST| BFFMobileOpt
    
    BFFWebAgg --> Auth
    BFFWebAgg --> Productos
    BFFWebAgg --> Inventario
    BFFWebAgg --> Logistica
    BFFWebAgg --> Ordenes
    BFFWebAgg --> Reportes
    BFFWebAgg --> Auditoria
    
    BFFMobileOpt --> Auth
    BFFMobileOpt --> Clientes
    BFFMobileOpt --> Ventas
    BFFMobileOpt --> Visitas
    BFFMobileOpt --> Ordenes
    
    Auth -->|SQL/ORM| PostgreSQL
    Auth -->|Cache| Redis
    Productos -->|SQL/ORM| PostgreSQL
    Inventario -->|SQL/ORM| PostgreSQL
    Logistica -->|SQL/ORM| PostgreSQL
    Ordenes -->|SQL/ORM| PostgreSQL
    Ordenes -->|Cache| Redis
    Proveedores -->|SQL/ORM| PostgreSQL
    Clientes -->|SQL/ORM| PostgreSQL
    Ventas -->|SQL/ORM| PostgreSQL
    Visitas -->|SQL/ORM| PostgreSQL
    Auditoria -->|SQL/ORM| PostgreSQL
    Reportes -->|SQL/ORM| PostgreSQL
    
    Ordenes -->|Publish Events| PubSub
    Inventario -->|Publish Events| PubSub
    PubSub -->|Subscribe Events| Auditoria
    PubSub -->|Subscribe Events| Ordenes
    PubSub --> Topics
    
    style WebPortal fill:#4A90E2
    style WebGestion fill:#4A90E2
    style WebReportes fill:#4A90E2
    style MobileFuerza fill:#50C878
    style MobileConductores fill:#50C878
    style MobileOffline fill:#50C878
    
    style BFFWebAgg fill:#9B59B6
    style BFFWebDTO fill:#9B59B6
    style BFFMobileOpt fill:#9B59B6
    style BFFMobileLogic fill:#9B59B6
    
    style Auth fill:#E74C3C
    style Productos fill:#3498DB
    style Inventario fill:#F39C12
    style Logistica fill:#1ABC9C
    style Ordenes fill:#E67E22
    style Proveedores fill:#95A5A6
    style Clientes fill:#34495E
    style Ventas fill:#16A085
    style Visitas fill:#27AE60
    style Auditoria fill:#C0392B
    style Reportes fill:#8E44AD
    
    style PostgreSQL fill:#336791
    style Redis fill:#DC382D
    style PubSub fill:#4285F4
    style Topics fill:#4285F4
```

**Características de cada Capa:**

| Capa | Tecnología | Responsabilidad | Escalabilidad |
|------|------------|-----------------|---------------|
| **Presentación** | Angular 20 / Kotlin | Interfaz de usuario, experiencia | Horizontal (CDN) |
| **Gateway (BFF)** | FastAPI (Python) | Agregación, transformación, seguridad | Horizontal (Pods) |
| **Servicios** | FastAPI (Python) | Lógica de negocio, validaciones | Horizontal (Pods) |
| **Persistencia** | PostgreSQL / Redis | Almacenamiento de datos | Vertical + Read Replicas |
| **Mensajería** | Google Pub/Sub | Comunicación asíncrona, eventos | Gestionado por GCP |

**Patrones de Comunicación:**

- **Síncrona**: HTTP/REST entre capas superiores (latencia baja, respuesta inmediata)
- **Asíncrona**: Pub/Sub para eventos críticos (desacoplamiento, resiliencia)
- **Caché**: Redis para optimización de lecturas frecuentes (reducción de carga en BD)

### 2.4 Flujo de Datos: Ejemplo de Creación de Pedido

```mermaid
sequenceDiagram
    actor Vendedor as 👤 Vendedor<br/>(App Móvil)
    participant BFFMobile as BFF Móvil
    participant Auth as Autenticación<br/>Service
    participant OrderCmd as Order Command<br/>API (CQRS)
    participant PubSub as Google<br/>Pub/Sub
    participant OrderHandler as Order<br/>Handler
    participant Inventario as Inventario<br/>Service
    participant OrderProjection as Order Query<br/>Projection
    participant Auditoria as Auditoría<br/>Service
    participant DB as PostgreSQL
    participant Redis as Redis Cache
    
    Note over Vendedor,Redis: Flujo de Creación de Pedido (CQRS + Event-Driven)
    
    Vendedor->>+BFFMobile: 1. POST /pedidos<br/>{cliente, productos[], cantidades}<br/>Header: Authorization: Bearer JWT
    
    BFFMobile->>+Auth: 2. Validar JWT Token
    Auth->>Redis: Verificar token en caché
    Redis-->>Auth: Token válido
    Auth-->>-BFFMobile: Usuario autenticado<br/>{user_id, rol: "vendedor"}
    
    BFFMobile->>BFFMobile: 3. Enriquecer datos<br/>- Validar cliente existe<br/>- Validar productos existen<br/>- Calcular totales
    
    BFFMobile->>+OrderCmd: 4. POST /commands/create-order<br/>{order_data, user_id}
    
    OrderCmd->>OrderCmd: 5. Validar reglas de negocio<br/>- Stock disponible<br/>- Límite de crédito cliente<br/>- Precios vigentes
    
    OrderCmd->>+PubSub: 6. Publish Event<br/>Topic: create-order-command<br/>{order_id, data, timestamp}
    PubSub-->>-OrderCmd: Event published
    
    OrderCmd-->>-BFFMobile: 7. Response 202 Accepted<br/>{order_id, status: "processing"}
    BFFMobile-->>-Vendedor: ✅ Pedido recibido<br/>ID: #12345
    
    Note over PubSub,Auditoria: Procesamiento Asíncrono (Event-Driven)
    
    PubSub->>+OrderHandler: 8. Subscribe: create-order-command
    OrderHandler->>OrderHandler: Procesar comando
    OrderHandler->>+DB: 9. INSERT INTO orders<br/>BEGIN TRANSACTION
    DB-->>-OrderHandler: Order persisted
    
    OrderHandler->>+PubSub: 10. Publish Event<br/>Topic: order-created<br/>{order_id, items[], total}
    PubSub-->>-OrderHandler: Event published
    OrderHandler-->>-PubSub: ACK
    
    par Procesamiento Paralelo de Eventos
        PubSub->>+Inventario: 11. Subscribe: order-created
        Inventario->>Inventario: Reservar stock por producto
        Inventario->>+DB: UPDATE inventory<br/>SET cantidad = cantidad - reserved
        DB-->>-Inventario: Stock actualizado
        
        Inventario->>+PubSub: 12. Publish Event<br/>Topic: inventory-events<br/>{type: "stock_reserved"}
        PubSub-->>-Inventario: Event published
        Inventario-->>-PubSub: ACK
    and
        PubSub->>+OrderProjection: 13. Subscribe: order-created
        OrderProjection->>OrderProjection: Construir modelo de lectura
        OrderProjection->>+Redis: SET order:{id}<br/>{order_summary}
        Redis-->>-OrderProjection: Cached
        OrderProjection->>+DB: INSERT INTO order_read_model
        DB-->>-OrderProjection: Projection updated
        OrderProjection-->>-PubSub: ACK
    end
    
    PubSub->>+Auditoria: 14. Subscribe: inventory-events
    Auditoria->>Auditoria: Evaluar alertas<br/>(stock bajo, etc.)
    Auditoria->>+DB: INSERT INTO audit_log
    DB-->>-Auditoria: Event logged
    
    alt Stock Bajo Detectado
        Auditoria->>Auditoria: 15. Generar alerta
        Auditoria->>Auditoria: Enviar email a admin
        Note over Auditoria: 📧 Email: "Stock bajo<br/>Producto X: 5 unidades"
    end
    Auditoria-->>-PubSub: ACK
    
    Note over Vendedor,Redis: ✅ Pedido procesado completamente<br/>Consistencia Eventual alcanzada
```

**Descripción del Flujo:**

| Paso | Componente | Acción | Tipo | Tiempo Aprox. |
|------|------------|--------|------|---------------|
| 1-2 | BFF + Auth | Validación de JWT | Síncrono | ~50ms |
| 3-7 | BFF + Order Command | Validación y publicación de comando | Síncrono | ~100ms |
| **Total Respuesta al Usuario** | | | | **~150ms** |
| 8-10 | Order Handler | Persistencia de orden | Asíncrono | ~200ms |
| 11-12 | Inventario | Reserva de stock | Asíncrono | ~150ms |
| 13 | Order Projection | Actualización de modelo de lectura | Asíncrono | ~100ms |
| 14-15 | Auditoría | Logging y alertas | Asíncrono | ~50ms |
| **Total Procesamiento Completo** | | | | **~500ms** |

**Ventajas del Patrón CQRS + Event-Driven:**

✅ **Respuesta Rápida**: El usuario recibe confirmación en ~150ms sin esperar el procesamiento completo  
✅ **Escalabilidad**: Cada servicio procesa eventos de forma independiente  
✅ **Resiliencia**: Si un servicio falla, los eventos se reintentarán automáticamente  
✅ **Auditoría Completa**: Todos los eventos quedan registrados en Pub/Sub  
✅ **Consistencia Eventual**: Los datos se sincronizan de forma asíncrona  
✅ **Desacoplamiento**: Los servicios no se comunican directamente entre sí

### 2.5 Estrategia de Datos

#### 2.5.1 Base de Datos por Servicio
Cada microservicio tiene su propio **schema lógico** en PostgreSQL, garantizando:
- Independencia de datos
- Evolución independiente de esquemas
- Aislamiento de fallos

#### 2.5.2 Caché Distribuido (Redis)
Utilizado para:
- Sesiones de usuario (tokens JWT)
- Caché de consultas frecuentes (catálogo de productos)
- Rate limiting
- Datos temporales de proyecciones CQRS

#### 2.5.3 Consistencia de Datos
*   **Consistencia Fuerte**: Operaciones CRUD dentro de un mismo servicio (transacciones ACID).
*   **Consistencia Eventual**: Operaciones entre servicios mediante eventos (Pub/Sub).

### 2.6 Seguridad en Capas

```mermaid
graph TB
    Internet[Internet/Usuarios]
    
    subgraph "Capa 1: Perimetral - Ingress/Load Balancer"
        LB[Load Balancer]
        TLS[TLS/SSL Termination<br/>Certificados válidos]
        RateLimit[Rate Limiting<br/>Protección contra abuso]
        DDoS[DDoS Protection<br/>Cloud Armor]
    end
    
    subgraph "Capa 2: Gateway - BFF"
        JWTValidation[Validación de JWT<br/>Tokens firmados]
        CORS[CORS Policy<br/>Orígenes autorizados]
        Sanitization[Request Sanitization<br/>Prevención XSS/Injection]
        APIGateway[API Gateway Logic]
    end
    
    subgraph "Capa 3: Aplicación - Microservicios"
        Authorization[Autorización por Roles<br/>RBAC - Admin/Vendedor/Conductor]
        InputValidation[Validación de Entrada<br/>Pydantic Schemas]
        AuditLog[Logging de Auditoría<br/>Registro de operaciones críticas]
        BusinessLogic[Lógica de Negocio]
    end
    
    subgraph "Capa 4: Datos - Persistencia"
        Encryption[Encriptación en Reposo<br/>AES-256]
        Backups[Backups Automáticos<br/>Point-in-time Recovery]
        NetworkAccess[Acceso Restringido<br/>Private VPC/Firewall Rules]
        Database[(PostgreSQL/Redis)]
    end
    
    Internet -->|HTTPS| LB
    LB --> TLS
    TLS --> RateLimit
    RateLimit --> DDoS
    DDoS -->|Request Filtrado| JWTValidation
    
    JWTValidation --> CORS
    CORS --> Sanitization
    Sanitization --> APIGateway
    APIGateway -->|Request Autorizado| Authorization
    
    Authorization --> InputValidation
    InputValidation --> AuditLog
    AuditLog --> BusinessLogic
    BusinessLogic -->|Query/Command| Encryption
    
    Encryption --> Backups
    Backups --> NetworkAccess
    NetworkAccess --> Database
    
    style LB fill:#E74C3C
    style TLS fill:#E74C3C
    style RateLimit fill:#E74C3C
    style DDoS fill:#E74C3C
    style JWTValidation fill:#F39C12
    style CORS fill:#F39C12
    style Sanitization fill:#F39C12
    style APIGateway fill:#F39C12
    style Authorization fill:#3498DB
    style InputValidation fill:#3498DB
    style AuditLog fill:#3498DB
    style BusinessLogic fill:#3498DB
    style Encryption fill:#27AE60
    style Backups fill:#27AE60
    style NetworkAccess fill:#27AE60
    style Database fill:#27AE60
```

**Descripción de Controles de Seguridad por Capa:**

| Capa | Control | Descripción | Tecnología |
|------|---------|-------------|------------|
| **1. Perimetral** | TLS/SSL | Encriptación de datos en tránsito | Let's Encrypt / GCP Certificates |
| | Rate Limiting | Límite de requests por IP/usuario | NGINX Ingress / Cloud Armor |
| | DDoS Protection | Mitigación de ataques distribuidos | Google Cloud Armor |
| **2. Gateway** | JWT Validation | Verificación de tokens de autenticación | PyJWT / FastAPI Security |
| | CORS | Control de orígenes permitidos | FastAPI Middleware |
| | Request Sanitization | Limpieza de inputs maliciosos | Pydantic / Custom Validators |
| **3. Aplicación** | RBAC | Control de acceso basado en roles | Custom Decorators |
| | Input Validation | Validación estricta de schemas | Pydantic Models |
| | Audit Logging | Registro de acciones críticas | Python Logging / Auditoria Service |
| **4. Datos** | Encryption at Rest | Encriptación de datos almacenados | Cloud SQL Encryption |
| | Automated Backups | Respaldo automático diario | Cloud SQL Backups |
| | Network Isolation | Acceso solo desde VPC privada | VPC Peering / Private IP |


## 3. Diagramas de Arquitectura

### 3.1 Diagrama de Contexto (C4 Model - Nivel 1)

```mermaid
graph TB
    subgraph "Usuarios Externos"
        Admin[Administrador/Gerente]
        Vendedor[Vendedor en Campo]
        Conductor[Conductor/Logística]
    end
    
    subgraph "Sistema MediSupply"
        WebApp[Aplicación Web<br/>SmartStock]
        MobileApp[Aplicación Móvil<br/>Android]
        Backend[Backend MediSupply<br/>Microservicios]
    end
    
    subgraph "Sistemas Externos"
        Email[Sistema de Email<br/>SMTP]
        Maps[Google Maps API]
        Storage[Google Cloud Storage]
    end
    
    Admin -->|Gestiona inventarios,<br/>productos, reportes| WebApp
    Vendedor -->|Registra visitas,<br/>crea pedidos| MobileApp
    Conductor -->|Consulta rutas,<br/>entregas| MobileApp
    
    WebApp -->|API REST/HTTPS| Backend
    MobileApp -->|API REST/HTTPS| Backend
    
    Backend -->|Envía alertas| Email
    Backend -->|Geocodificación| Maps
    Backend -->|Almacena archivos| Storage
    
    style WebApp fill:#4A90E2
    style MobileApp fill:#50C878
    style Backend fill:#F39C12
    style Email fill:#E8E8E8
    style Maps fill:#E8E8E8
    style Storage fill:#E8E8E8
```

### 3.2 Modelo de Dominio (Domain Model)

```mermaid
classDiagram
    class Usuario {
        +String id
        +String email
        +String password_hash
        +String rol
        +DateTime created_at
        +login()
        +logout()
    }
    
    class Cliente {
        +String id
        +String nombre
        +String documento
        +String direccion
        +Coordenadas ubicacion
        +String telefono
        +DateTime created_at
        +actualizarDatos()
    }
    
    class Producto {
        +String id
        +String nombre
        +String codigo
        +String descripcion
        +Decimal precio
        +String categoria
        +Proveedor proveedor
        +actualizarPrecio()
    }
    
    class Inventario {
        +String id
        +Producto producto
        +Integer cantidad
        +Integer stock_minimo
        +Integer stock_maximo
        +DateTime ultima_actualizacion
        +ajustarStock()
        +verificarAlerta()
    }
    
    class Orden {
        +String id
        +Cliente cliente
        +Usuario vendedor
        +List~ItemOrden~ items
        +Decimal total
        +String estado
        +DateTime fecha_creacion
        +calcularTotal()
        +cambiarEstado()
    }
    
    class ItemOrden {
        +String id
        +Producto producto
        +Integer cantidad
        +Decimal precio_unitario
        +Decimal subtotal
        +calcularSubtotal()
    }
    
    class Visita {
        +String id
        +Cliente cliente
        +Usuario vendedor
        +DateTime fecha_hora
        +Coordenadas ubicacion
        +String observaciones
        +Boolean realizada
        +registrar()
    }
    
    class Ruta {
        +String id
        +String nombre
        +List~Cliente~ clientes
        +Vehiculo vehiculo
        +Conductor conductor
        +DateTime fecha
        +String estado
        +optimizar()
    }
    
    class Vehiculo {
        +String id
        +String placa
        +String marca
        +String modelo
        +Decimal capacidad_carga
        +String estado
    }
    
    class Conductor {
        +String id
        +String nombre
        +String licencia
        +String telefono
        +asignarRuta()
    }
    
    class Proveedor {
        +String id
        +String nombre
        +String contacto
        +String telefono
        +String email
        +List~Producto~ productos
    }
    
    class Alerta {
        +String id
        +String tipo
        +String mensaje
        +DateTime fecha
        +Boolean leida
        +enviarNotificacion()
    }
    
    Usuario "1" --> "*" Orden : crea
    Usuario "1" --> "*" Visita : realiza
    Cliente "1" --> "*" Orden : solicita
    Cliente "1" --> "*" Visita : recibe
    Orden "1" --> "*" ItemOrden : contiene
    ItemOrden "*" --> "1" Producto : referencia
    Producto "*" --> "1" Proveedor : suministrado_por
    Producto "1" --> "1" Inventario : tiene
    Ruta "*" --> "*" Cliente : incluye
    Ruta "1" --> "1" Vehiculo : usa
    Ruta "1" --> "1" Conductor : asignada_a
    Inventario "1" --> "*" Alerta : genera
```

### 3.3 Diagrama de Componentes (C4 Model - Nivel 3)

```mermaid
graph TB
    subgraph "Frontend Layer"
        WebUI[Web UI - Angular]
        MobileUI[Mobile UI - Android]
    end
    
    subgraph "API Gateway Layer"
        BFFWeb[BFF Web Service<br/>FastAPI]
        BFFMobile[BFF Mobile Service<br/>FastAPI]
    end
    
    subgraph "Business Services Layer"
        Auth[Authentication Service<br/>JWT/Sessions]
        Productos[Products Service<br/>Catalog Management]
        Inventario[Inventory Service<br/>Stock Control]
        Ordenes[Orders Service<br/>CQRS Pattern]
        Logistica[Logistics Service<br/>Routes/Vehicles]
        Clientes[Clients Service<br/>CRM]
        Visitas[Visits Service<br/>Geolocation]
        Ventas[Sales Service<br/>Plans/Metrics]
        Proveedores[Suppliers Service]
        Reportes[Reports Service<br/>Analytics]
        Auditoria[Audit Service<br/>Events/Alerts]
    end
    
    subgraph "Orders CQRS"
        OrderCmd[Order Command API<br/>Write Model]
        OrderQuery[Order Query API<br/>Read Model]
        OrderHandler[Command Handler]
        OrderProjection[Query Projection]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL<br/>Relational DB)]
        Redis[(Redis<br/>Cache/Sessions)]
        PubSub[Google Pub/Sub<br/>Event Bus]
    end
    
    WebUI -->|HTTPS/REST| BFFWeb
    MobileUI -->|HTTPS/REST| BFFMobile
    
    BFFWeb --> Auth
    BFFWeb --> Productos
    BFFWeb --> Inventario
    BFFWeb --> Ordenes
    BFFWeb --> Logistica
    BFFWeb --> Reportes
    BFFWeb --> Auditoria
    
    BFFMobile --> Auth
    BFFMobile --> Clientes
    BFFMobile --> Visitas
    BFFMobile --> Ventas
    BFFMobile --> Ordenes
    
    Ordenes --> OrderCmd
    Ordenes --> OrderQuery
    
    OrderCmd --> OrderHandler
    OrderHandler -->|Publish Events| PubSub
    PubSub -->|Subscribe| OrderProjection
    OrderProjection --> OrderQuery
    
    Auth --> PostgreSQL
    Auth --> Redis
    Productos --> PostgreSQL
    Inventario --> PostgreSQL
    Inventario -->|Publish Events| PubSub
    PubSub -->|Subscribe| Auditoria
    Logistica --> PostgreSQL
    Clientes --> PostgreSQL
    Visitas --> PostgreSQL
    Ventas --> PostgreSQL
    Proveedores --> PostgreSQL
    Reportes --> PostgreSQL
    Auditoria --> PostgreSQL
    
    OrderCmd --> PostgreSQL
    OrderQuery --> Redis
    OrderQuery --> PostgreSQL
    
    style WebUI fill:#4A90E2
    style MobileUI fill:#50C878
    style BFFWeb fill:#9B59B6
    style BFFMobile fill:#9B59B6
    style Auth fill:#E74C3C
    style Ordenes fill:#F39C12
    style OrderCmd fill:#F39C12
    style OrderQuery fill:#F39C12
    style PostgreSQL fill:#336791
    style Redis fill:#DC382D
    style PubSub fill:#4285F4
```

### 3.4 Diagrama de Despliegue (Kubernetes en GCP)

```mermaid
graph TB
    subgraph "Internet"
        Users[Usuarios<br/>Web/Móvil]
    end
    
    subgraph "Google Cloud Platform - GKE Cluster"
        subgraph "Ingress Layer"
            LB[Cloud Load Balancer<br/>External IP]
            Ingress[Ingress Controller<br/>NGINX]
        end
        
        subgraph "Frontend Pods"
            FrontendPod1[Frontend Web Pod<br/>Nginx + Angular<br/>Replicas: 1-3]
        end
        
        subgraph "BFF Pods"
            BFFWebPod[BFF Web Pod<br/>FastAPI<br/>Replicas: 1-3]
            BFFMobilePod[BFF Mobile Pod<br/>FastAPI<br/>Replicas: 1-3]
        end
        
        subgraph "Business Service Pods"
            AuthPod[Auth Service Pod<br/>Replicas: 1-2]
            ProductosPod[Products Service Pod<br/>Replicas: 1-2]
            InventarioPod[Inventory Service Pod<br/>Replicas: 1-2]
            OrdenesPod[Orders Services Pods<br/>Command/Query/Handler<br/>Replicas: 1-2 each]
            LogisticaPod[Logistics Service Pod<br/>Replicas: 1-2]
            OthersPod[Other Services Pods<br/>Clientes/Visitas/Ventas<br/>Replicas: 1 each]
        end
        
        subgraph "Data Tier"
            subgraph "Cloud SQL"
                PostgreSQLCloud[(Cloud SQL<br/>PostgreSQL 17<br/>HA Configuration)]
            end
            
            subgraph "Memory Store"
                RedisCloud[(Cloud Memorystore<br/>Redis<br/>HA Configuration)]
            end
            
            subgraph "Messaging"
                PubSubCloud[Cloud Pub/Sub<br/>Topics & Subscriptions]
            end
        end
        
        subgraph "Storage & Monitoring"
            GCS[Cloud Storage<br/>Backups/Logs]
            Monitoring[Cloud Monitoring<br/>Logging/Metrics]
        end
        
        subgraph "CI/CD"
            ArtifactRegistry[Artifact Registry<br/>Docker Images]
            GithubActions[GitHub Actions<br/>Pipeline]
        end
    end
    
    Users -->|HTTPS| LB
    LB --> Ingress
    Ingress --> FrontendPod1
    Ingress --> BFFWebPod
    Ingress --> BFFMobilePod
    
    FrontendPod1 --> BFFWebPod
    
    BFFWebPod --> AuthPod
    BFFWebPod --> ProductosPod
    BFFWebPod --> InventarioPod
    BFFWebPod --> OrdenesPod
    BFFWebPod --> LogisticaPod
    
    BFFMobilePod --> AuthPod
    BFFMobilePod --> OthersPod
    BFFMobilePod --> OrdenesPod
    
    AuthPod --> PostgreSQLCloud
    AuthPod --> RedisCloud
    ProductosPod --> PostgreSQLCloud
    InventarioPod --> PostgreSQLCloud
    InventarioPod --> PubSubCloud
    OrdenesPod --> PostgreSQLCloud
    OrdenesPod --> RedisCloud
    OrdenesPod --> PubSubCloud
    LogisticaPod --> PostgreSQLCloud
    OthersPod --> PostgreSQLCloud
    
    PostgreSQLCloud --> GCS
    
    GithubActions -->|Push Images| ArtifactRegistry
    ArtifactRegistry -->|Pull Images| BFFWebPod
    ArtifactRegistry -->|Pull Images| BFFMobilePod
    ArtifactRegistry -->|Pull Images| AuthPod
    ArtifactRegistry -->|Pull Images| ProductosPod
    
    AuthPod -.->|Metrics/Logs| Monitoring
    ProductosPod -.->|Metrics/Logs| Monitoring
    InventarioPod -.->|Metrics/Logs| Monitoring
    OrdenesPod -.->|Metrics/Logs| Monitoring
    
    style LB fill:#4285F4
    style Ingress fill:#4285F4
    style FrontendPod1 fill:#4A90E2
    style BFFWebPod fill:#9B59B6
    style BFFMobilePod fill:#9B59B6
    style PostgreSQLCloud fill:#336791
    style RedisCloud fill:#DC382D
    style PubSubCloud fill:#4285F4
    style GCS fill:#FBBC04
    style Monitoring fill:#34A853
    style ArtifactRegistry fill:#4285F4
```

**Notas del Diagrama de Despliegue:**

1.  **Auto-escalado**: Los pods pueden escalar automáticamente según CPU/Memoria (HPA).
2.  **Alta Disponibilidad**: Cloud SQL y Memorystore configurados en modo HA.
3.  **Reducción de Costos**: CronJob reduce réplicas a 0 a las 11 PM (4 AM UTC).
4.  **Monitoreo**: Todos los servicios envían métricas y logs a Cloud Monitoring.
5.  **CI/CD**: GitHub Actions automatiza build, test y deploy de imágenes.
6.  **Networking**: Comunicación interna entre pods mediante ClusterIP Services.
7.  **Seguridad**: 
    - TLS/SSL en Load Balancer
    - Secrets de Kubernetes para credenciales
    - Network Policies para aislamiento

## 4. Backend (MediSupply Services)

### 3.1 Stack Tecnológico
*   **Lenguaje**: Python 3.x
*   **Framework**: FastAPI (Alto rendimiento, asíncrono)
*   **Base de Datos**: PostgreSQL 17.6
*   **Caché**: Redis (para sesiones y datos frecuentes)
*   **Mensajería**: Google Cloud Pub/Sub (Comunicación asíncrona entre servicios)
*   **Contenedores**: Docker & Kubernetes

### 3.2 Estructura de Microservicios
El backend se organiza en dominios funcionales independientes. Cada servicio cuenta con su propia base de datos lógica (schemas en PostgreSQL) y API REST.

| Servicio | Responsabilidad | Patrones Clave |
|----------|-----------------|----------------|
| **Autenticación** | Gestión de usuarios, tokens JWT y seguridad. | JWT, Redis |
| **BFF Web** | Gateway para el frontend web. Agrega datos para vistas administrativas. | API Gateway, Aggregation |
| **BFF Móvil** | Gateway para la app Android. Optimiza payloads para red móvil. | API Gateway |
| **Ordenes** | Gestión del ciclo de vida de pedidos. | **CQRS** (Command Query Responsibility Segregation) |
| **Logística** | Gestión de rutas, vehículos y conductores. | - |
| **Inventario** | Control de stock y movimientos. | Event-Driven (Pub/Sub) |
| **Auditoría** | Registro inmutable de eventos críticos y alertas. | Event-Driven |

### 3.3 Patrón CQRS (Módulo de Órdenes)
El servicio de órdenes implementa CQRS para separar las operaciones de escritura (Commands) de las de lectura (Queries), optimizando el rendimiento y la escalabilidad.
*   **Commands API**: Procesa creaciones y actualizaciones de estado. Publica eventos en Pub/Sub (`order-created`).
*   **Queries API**: Lectura optimizada de datos, posiblemente proyectados en bases de datos de lectura o caché.
*   **Handlers & Projections**: Workers que consumen eventos para actualizar modelos de lectura.

### 3.4 Microservicios Disponibles
El sistema cuenta con los siguientes microservicios independientes:

| Microservicio | Puerto Local | Responsabilidad |
|---------------|--------------|-----------------|
| **autenticacion-service** | 3012 | Gestión de usuarios, JWT, sesiones |
| **productos-service** | 3004 | CRUD de productos y catálogos |
| **proveedores-service** | 3005 | Gestión de proveedores |
| **inventario-service** | 3008 | Control de stock, movimientos, alertas |
| **logistica-service** | 3007 | Rutas, vehículos, conductores |
| **ventas-service** | 3009 | Planes de venta y métricas comerciales |
| **clientes-service** | 3010 | Gestión de clientes y cartera |
| **visitas-service** | 3015 | Registro de visitas geolocalizadas |
| **reportes-service** | 3006 | Generación de reportes analíticos |
| **auditoria-service** | 3011 | Registro de eventos, alertas por email |
| **order-command-api** | 3000 | API de comandos (CQRS - Escritura) |
| **order-query-api** | 3002 | API de consultas (CQRS - Lectura) |
| **bff-web** | 3013 | Gateway para frontend web |
| **bff-movil** | 3014 | Gateway para app móvil |

### 3.5 Comunicación entre Servicios
*   **Síncrona**: HTTP/REST entre servicios (ej. `inventario-service` consulta `productos-service`).
*   **Asíncrona**: Google Pub/Sub para eventos críticos:
    *   `create-order-command`: Comandos de creación de órdenes.
    *   `order-created`: Evento publicado tras crear una orden.
    *   `inventory-events`: Cambios en inventario (consumido por auditoría).


## 4. Frontend Web (MediSupply Web)

Aplicación SPA desarrollada en **Angular 20**, enfocada en la eficiencia operativa para administradores.

### 4.1 Tecnologías
*   **Framework**: Angular 20.3.2
*   **Lenguaje**: TypeScript 5.9
*   **Estado**: Angular Signals (Reactividad granular)
*   **UI**: Angular Material, Google Maps integration

### 4.2 Módulos Principales
*   **Gestión de Catálogos**: Proveedores, Productos (Carga masiva).
*   **Logística**: Visualización de rutas en mapas, asignación de recursos.
*   **Inventario**: Auditoría y ajustes de stock en tiempo real.
*   **Reportes**: Dashboards de ventas y KPIs operativos.

### 4.3 Infraestructura Web
Empaquetado en contenedores **Nginx** optimizados, desplegados en Kubernetes con estrategias de caché para assets estáticos.


## 5. Frontend Móvil (MediSupply Android)

Aplicación nativa para Android, diseñada para operar en condiciones de conectividad variable (Offline-first).

### 5.1 Tecnologías
*   **Lenguaje**: Kotlin
*   **SDK**: Android SDK 35 (Soporte desde Android 7.0+)
*   **Arquitectura**: MVVM (Model-View-ViewModel)
*   **Networking**: Retrofit + OkHttp
*   **Persistencia Local**: Room Database
*   **UI**: XML Layouts con DataBinding

### 5.2 Funcionalidades Clave
*   **Modo Offline**: Sincronización de datos (clientes, productos) para operar sin internet usando Room Database.
*   **Rutas y Visitas**: Integración con Google Maps SDK para navegación y registro de visitas geolocalizadas.
*   **Toma de Pedidos**: Interfaz optimizada para captura rápida de pedidos en campo.
*   **Gestión de Clientes**: Visualización de cartera, historial de pedidos y entregas programadas.
*   **Inventario Móvil**: Consulta de disponibilidad de productos en tiempo real.

### 5.3 Arquitectura de la App Android
La aplicación sigue el patrón **MVVM (Model-View-ViewModel)** con las siguientes capas:

*   **UI Layer** (`ui/`):
    *   **Fragments**: Pantallas principales (Login, Home, Clientes, Pedidos, Visitas, Inventario).
    *   **Adapters**: RecyclerView adapters para listas de datos.
    *   **ViewModels**: Lógica de presentación y gestión de estado reactivo con LiveData.

*   **Data Layer** (`data/`):
    *   **Repositories**: Abstracción de fuentes de datos (red + caché local).
    *   **Network**: Retrofit + OkHttp para consumo de APIs (BFF Móvil).
    *   **Database**: Room para persistencia local (modo offline).
    *   **Models/DTOs**: Clases de datos (Kotlin Data Classes).

*   **Session Management** (`session/`):
    *   `SessionManager`: Gestión de tokens JWT y estado de autenticación.

### 5.4 Flujos Principales
1.  **Autenticación**: Login → Almacenamiento de token JWT → Interceptor HTTP automático.
2.  **Sincronización**: Descarga de clientes y productos al iniciar sesión → Almacenamiento en Room.
3.  **Visita a Cliente**: Selección de cliente → Navegación con Google Maps → Registro de visita con geolocalización.
4.  **Creación de Pedido**: Selección de productos → Carrito → Confirmación → Envío al backend (online) o cola local (offline).



## 6. Infraestructura y Despliegue

### 6.1 Entorno de Desarrollo (Local)
El proyecto utiliza `docker-compose` para orquestar todo el entorno localmente, levantando:
*   Todos los microservicios (Python).
*   Bases de datos (PostgreSQL, Redis).
*   Emulador de Pub/Sub para mensajería.
*   Servicio de Frontend Web.

### 6.2 Entorno de Producción (Kubernetes)
Despliegue en clúster Kubernetes (GKE - Google Kubernetes Engine) con las siguientes características:

#### 6.2.1 Componentes de Infraestructura
*   **Ingress Controller**: Enrutamiento de tráfico HTTP/HTTPS externo hacia los servicios.
*   **Load Balancer**: Balanceo de carga automático gestionado por GCP.
*   **Persistent Volumes**: Para PostgreSQL y Redis (almacenamiento persistente).
*   **ConfigMaps & Secrets**: Gestión de configuración y credenciales sensibles.

#### 6.2.2 Estrategias de Escalado
*   **Horizontal Pod Autoscaler (HPA)**: Escalado automático basado en CPU/Memoria.
*   **Auto-escalado Programado**: 
    *   **Scale Down**: CronJob que reduce réplicas a 0 a las **11 PM (hora Colombia / 4 AM UTC)** para ahorro de costos.
    *   **Scale Up Manual**: Jobs para restaurar réplicas cuando se requiera trabajar.

```bash
# Escalar todos los servicios manualmente
kubectl scale deployment --all --replicas=1 -n default

# Reducir escala (ahorro de costos)
kubectl scale deployment --all --replicas=0 -n default
```

#### 6.2.3 Monitoreo y Observabilidad
*   **Health Checks**: Liveness y Readiness Probes en todos los servicios.
*   **Logs Centralizados**: Integración con Google Cloud Logging.
*   **Métricas**: Exposición de métricas para monitoreo de rendimiento.

#### 6.2.4 CI/CD
*   **Pipeline**: GitHub Actions para build, test y deploy automático.
*   **Registro de Imágenes**: Google Artifact Registry (`us-central1-docker.pkg.dev/medisupply-474421/medisupply/`).
*   **Estrategia de Deploy**: Rolling updates para cero downtime.


## 7. Guía para Desarrolladores

### 7.1 Prerrequisitos Globales
*   Docker Desktop
*   Python 3.11+
*   Node.js 20+ (Para Web)
*   Android Studio Ladybug o superior (Para Móvil)

### 7.2 Ejecución del Sistema Completo

#### Backend (Microservicios)
Para levantar todos los servicios en modo desarrollo:

```bash
# En la raíz del repositorio backend
docker-compose --profile dev up --build
```

Para levantar servicios específicos (más rápido):

```bash
# Solo órdenes y sus dependencias
docker-compose --profile ordenes up

# Solo productos
docker-compose --profile productos up
```

**Profiles disponibles**: `dev`, `ordenes`, `productos`, `proveedores`, `reportes`, `logistica`, `inventario`, `ventas`, `clientes`, `auditoria`, `autenticacion`, `visitas`.

#### Frontend Web
```bash
cd medisupply-web
npm install
ng serve
# O con Docker
docker-compose up
```

#### App Android
1.  Abrir el proyecto en Android Studio.
2.  Configurar el emulador o dispositivo físico.
3.  Ejecutar la aplicación desde el IDE.

**Endpoints Expuestos**:
*   **Web App**: `http://localhost:4200`
*   **BFF Web**: `http://localhost:3013` (Swagger: `/docs`)
*   **BFF Móvil**: `http://localhost:3014` (Swagger: `/docs`)
*   **PostgreSQL**: `localhost:5480`
*   **Redis**: `localhost:6379`

### 7.3 Testing

#### Backend
```bash
# Ejecutar tests unitarios de un servicio
cd src/productos
pytest

# Ejecutar tests con cobertura
./run_tests_coverage.sh

# Tests de integración (Newman + Postman)
./scripts/run_integration_tests.sh
```

#### Frontend Web
```bash
cd medisupply-web
npm test              # Tests unitarios
npm run test:ci       # Tests en CI (headless)
```

#### Android
```bash
cd MediSupply
./gradlew test        # Tests unitarios
./gradlew connectedAndroidTest  # Tests instrumentados
```

### 7.4 Convenciones de Código
*   **Backend**: PEP 8, Type Hints obligatorios. Tests con Pytest. Cobertura mínima 80%.
*   **Web**: Angular Style Guide, Prettier. Standalone Components. TypeScript strict mode.
*   **Android**: Kotlin Coding Conventions. MVVM pattern. DataBinding para UI.

### 7.5 Variables de Entorno Críticas

#### Backend
*   `DATABASE_URL`: Conexión a PostgreSQL
*   `REDIS_HOST`, `REDIS_PORT`: Configuración de Redis
*   `GOOGLE_CLOUD_PROJECT_ID`: ID del proyecto GCP
*   `PUBSUB_EMULATOR_HOST`: Host del emulador Pub/Sub (desarrollo)
*   `JWT_SECRET_KEY`: Clave secreta para tokens JWT
*   `SMTP_*`: Configuración de email para alertas

#### Frontend Web
*   `API_URL`: URL del BFF Web (configurado en `environments/`)

#### Android
*   `BASE_URL`: URL del BFF Móvil (configurado en `NetworkServiceAdapter`)
*   `GOOGLE_MAPS_API_KEY`: API Key de Google Maps (AndroidManifest.xml)


## 8. Seguridad

### 8.1 Autenticación y Autorización
*   **Mecanismo**: JWT (JSON Web Tokens) con expiración de 60 minutos.
*   **Flujo**: Login → Token → Almacenamiento seguro (LocalStorage/SharedPreferences) → Interceptor HTTP.
*   **Refresh**: Los tokens deben renovarse antes de expirar (implementación pendiente de refresh tokens).

### 8.2 Comunicación
*   **HTTPS**: Obligatorio en producción para todas las comunicaciones.
*   **CORS**: Configurado en BFFs para permitir solo orígenes autorizados.
*   **Rate Limiting**: Implementado a nivel de Ingress en Kubernetes.

### 8.3 Datos Sensibles
*   **Secrets de Kubernetes**: Almacenamiento de credenciales de BD, claves API.
*   **Encriptación en Tránsito**: TLS 1.2+ para todas las conexiones.
*   **Encriptación en Reposo**: Volúmenes persistentes encriptados en GCP.


## 9. Troubleshooting Común

### 9.1 Backend no levanta
*   Verificar que PostgreSQL y Redis estén corriendo: `docker ps`
*   Revisar logs: `docker-compose logs -f [servicio]`
*   Limpiar volúmenes: `docker-compose down -v`

### 9.2 Frontend no conecta con Backend
*   Verificar URL del BFF en `environments/environment.ts`
*   Revisar CORS en el BFF
*   Verificar que el BFF esté corriendo: `curl http://localhost:3013/health`

### 9.3 App Android no autentica
*   Verificar que `BASE_URL` apunte al BFF Móvil correcto
*   Revisar logs de Logcat para errores de red
*   Verificar permisos de Internet en AndroidManifest.xml

### 9.4 Pub/Sub no funciona
*   En desarrollo, verificar que el emulador esté corriendo: `curl http://localhost:8085`
*   Verificar variable `PUBSUB_EMULATOR_HOST` en servicios
*   En producción, verificar credenciales de service account

