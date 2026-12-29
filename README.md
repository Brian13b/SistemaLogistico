# Sistema Logístico

**Plataforma de gestión de flotas y logística de transporte**: viajes, clientes, facturación electrónica ARCA, cobranzas, finanzas y seguimiento GPS, sobre una arquitectura de microservicios.

![Python](https://img.shields.io/badge/Python-FastAPI-009688)
![React](https://img.shields.io/badge/React-Vite-61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

---

## Qué resuelve

| Área | Funcionalidades |
| :--- | :--- |
| **Operación** | Vehículos, conductores, viajes y documentación adjunta |
| **Clientes** | Datos fiscales con validación de CUIT y viajes asociados |
| **Facturación** | Comprobantes A, B y C con CAE de ARCA, vinculados al viaje y al cliente, con PDF |
| **Cobranzas** | Vencimientos, facturas vencidas y registro de cobros (transferencia, e-cheq, cheque, efectivo) |
| **Finanzas** | Ingresos y gastos, con resumen de 1, 3, 6 y 12 meses |
| **Seguimiento** | Posiciones de los vehículos en el mapa a partir de equipos GPS GT06 |

---

## Arquitectura

![Arquitectura](imagenes/image.png)

| Módulo | Responsabilidad | Tecnologías |
| :--- | :--- | :--- |
| [Frontend](https://github.com/Brian13b/SistemaLogistico-frontend) | Aplicación web | React, Vite, Tailwind CSS, Leaflet, Recharts |
| [API Gateway](https://github.com/Brian13b/SistemaLogistico-gateway) | Punto de entrada, autenticación y enrutamiento | FastAPI, JWT |
| [Gestión](https://github.com/Brian13b/SistemaLogistico-backend) | Flota, viajes, clientes y finanzas | FastAPI, SQLAlchemy, PostgreSQL |
| [Facturación](https://github.com/Brian13b/SistemaLogistico-facturacion) | ARCA (WSAA y WSFEv1), PDF y cobros | FastAPI, Zeep, ReportLab |
| [Tracking](https://github.com/Brian13b/SistemaLogistico-tracking) | Servidor TCP GT06 y API de posiciones | Python, FastAPI |
| [DevOps](https://github.com/Brian13b/SistemaLogistico-devops) | Entorno completo con contenedores | Docker Compose |

---

## Capturas

| Dashboard | Seguimiento |
| :---: | :---: |
| ![Dashboard](imagenes/dashboard.jpg) | ![Seguimiento](imagenes/Seguimiento.jpg) |

| Vehículos | Reportes |
| :---: | :---: |
| ![Vehículos](imagenes/vehiculos.jpg) | ![Reportes](imagenes/Reportes.jpg) |

---

## Puesta en marcha

```bash
git clone https://github.com/Brian13b/SistemaLogistico-devops.git
git clone https://github.com/Brian13b/SistemaLogistico-backend.git
git clone https://github.com/Brian13b/SistemaLogistico-gateway.git
git clone https://github.com/Brian13b/SistemaLogistico-facturacion.git
git clone https://github.com/Brian13b/SistemaLogistico-frontend.git
git clone https://github.com/Brian13b/SistemaLogistico-tracking.git

cd SistemaLogistico-devops
cp .env.example .env   # completar las variables
docker compose up -d --build
```

Los detalles están en la [guía de puesta en marcha](https://github.com/Brian13b/SistemaLogistico-devops/blob/main/PUESTA_EN_MARCHA.md).

---

## Próximos pasos

- Cuenta corriente por cliente, con pagos parciales y facturas de varios viajes
- Notas de crédito y débito
- Envío de facturas por correo
- Soporte multiempresa, con certificado de ARCA propio por empresa
- Integración continua y despliegue automatizado

---

## Autor

**Brian Battauz** · [GitHub](https://github.com/Brian13b)

Un desarrollo de **GB Soluciones Digitales** · Instagram: [@gbsolucionesdigitales](https://www.instagram.com/gbsolucionesdigitales)
