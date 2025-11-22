# Documentación Técnica del Sistema MediSupply

## Información del Proyecto

**Nombre del Proyecto:** MediSupply - Plataforma de Optimización de Cadena de Suministros Médicos  
**Versión:** MVP 1.0  
**Fecha:** Noviembre 2025  
**Cliente:** MediSupply  
**Universidad:** Universidad de los Andes - Maestría en Ingeniería de Software (MISO)  
**Curso:** MISW4501 - Proyecto Final  

**Equipo de Desarrollo:**
- Jhon Alejandro Peña Tellez - Arquitecto/Desarrollador
- Andrea Fabiana Villamizar Ruiz - Arquitecto/Desarrollador
- Josue Zamir Narro Abanto - Arquitecto/Desarrollador
- Romel - Arquitecto/Desarrollador

---

## 1. Resumen Ejecutivo

### 1.1 Propósito del Documento

Este documento describe la arquitectura técnica, diseño e implementación del sistema MediSupply, una plataforma integral para la optimización de la cadena de suministros médicos. El documento está dirigido a arquitectos de software, desarrolladores, stakeholders técnicos y equipos de operaciones.

### 1.2 Alcance del Sistema

MediSupply es una solución tecnológica que integra:

- **Plataforma Web de Operaciones:** Gestión centralizada de proveedores, productos, inventarios, ventas y logística
- **Aplicación Móvil para Fuerza de Ventas:** Herramienta en campo para gerentes de cuenta que realizan visitas a clientes institucionales
- **Aplicación Móvil para Clientes:** Portal de autogestión para instituciones de salud (hospitales, clínicas, laboratorios)

### 1.3 Objetivos del Proyecto

1. **Optimizar la eficiencia operativa** reduciendo pérdidas por vencimiento de productos en un 60% y pedidos rechazados en un 30%
2. **Aumentar ingresos** alcanzando un crecimiento del 10% anual durante los próximos 4 años (de USD $97.3M a USD $142.4M)
3. **Mejorar la experiencia del cliente** incrementando la satisfacción a ≥90%
4. **Escalar la operación** soportando un crecimiento de 5,500 a 11,000 SKUs y de 800 a 972 clientes activos

### 1.4 Tecnologías Principales

| Categoría | Tecnología |
|-----------|-----------|
| **Backend Framework** | [PLACEHOLDER: FastAPI/Django/Spring Boot] |
| **Frontend Web** | [PLACEHOLDER: React/Angular/Vue.js] |
| **Mobile Framework** | [PLACEHOLDER: React Native/Flutter/Native] |
| **Base de Datos** | PostgreSQL |
| **Caché** | [PLACEHOLDER: Redis/Memcached] |
| **Mensajería** | [PLACEHOLDER: RabbitMQ/Kafka] |
| **Cloud Provider** | [PLACEHOLDER: AWS/GCP/Azure] |
| **IA/ML** | Google Gemini (gemini-1.5-flash-8b) |
| **Containerización** | [PLACEHOLDER: Docker/Kubernetes] |
| **CI/CD** | [PLACEHOLDER: GitHub Actions/GitLab CI] |

---

## 2. Contexto del Negocio

### 2.1 Sobre MediSupply

MediSupply es una empresa multinacional de distribución de insumos médicos, medicamentos de alta complejidad y equipos biomédicos con presencia en Colombia, Perú, Ecuador y México.

**Cifras Clave:**
- Ingresos anuales: ~USD $97.3 millones
- Pedidos mensuales: ~15,000
- Valor promedio por pedido: ~USD $6,500
- Clientes institucionales activos: ~800/mes
- SKUs activos: 5,500 referencias
- Centros de distribución: 25
- Unidades distribuidas anualmente: 3.2 millones
- Fuerza de ventas: 150 gerentes de cuenta
- Hospitales y clínicas atendidas: 800+
- Laboratorios atendidos: 1,200

### 2.2 Problemática Actual

**Área de Compras:**
- Falta de integración con inventarios reales y demanda proyectada
- Pérdidas anuales de ~USD $650,000 por vencimientos y productos sin rotación
- Duplicación de compras entre países por falta de portafolio global unificado

**Área Comercial:**
- Solo 35% de comerciales tiene acceso actualizado al inventario durante visitas
- 25% de pedidos requieren reprogramación por falta de disponibilidad
- Recomendaciones basadas en experiencia individual, no en datos

**Área Logística:**
- Pérdidas de ~USD $400,000 por fallas en cadena de frío
- 8% de entregas en zonas rurales deben repetirse por errores de planeación
- Falta de visibilidad en tiempo real del inventario y condiciones de almacenamiento

# Parte 2: Arquitectura del Sistema

## 3. Arquitectura del Sistema

### 3.1 Vista General de Arquitectura

El sistema MediSupply está diseñado siguiendo una arquitectura de microservicios con patrón BFF (Backend for Frontend) para optimizar la comunicación entre clientes y servicios backend.

**[PLACEHOLDER: Diagrama]**

