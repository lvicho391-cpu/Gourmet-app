# Gourmet-app
# 🍽️ GourmetApp - Delicias Gourmet
**Sistema Integral para Gestionar Reservas, Pedidos Take Away y Cocina (KDS)**

Proyecto desarrollado para la asignatura **Ingeniería de Requisitos (RQY1101)** — Duoc UC, Sede Puente Alto.

## 👥 Equipo Scrum
* **Thomas Takahashi** — Product Owner (PO)
* **Vicente Vergara** — Scrum Master (SM)
* **Amaro Olivares** — Development Team / Diseño UX-UI

## 🚀 Alcance del Sistema
* **Reservas en Tiempo Real (RF-01):** Validación de aforo en los 5 locales y emisión de comprobante QR único (< 1,8s).
* **Menú Dinámico (RF-02):** Catálogo por local con control de stock vivo y filtros de alérgenos (Sin Gluten, Sin Lactosa, Vegano).
* **Take Away y Pagos (RF-03):** Personalización de platos, cálculo de tiempo de retiro (±3 min) y pasarela PCI-DSS.
* **Pantalla KDS Cocina (RF-04):** Sincronización en < 2s con estados (`Recibido` → `Preparación` → `Listo`) y alertas de alergias.
* **Panel Gerencial (RF-05):** Control de mesas, stock y analítica operativa para los 5 locales.

## 📐 Modelo de Clases del Dominio

```mermaid
classDiagram
    class Local {
        +int id
        +string nombre
        +string direccion
        +int aforoMaximo
        +consultarDisponibilidad(fecha, hora, comensales)
    }

    class Usuario {
        +int id
        +string nombre
        +string email
        +string rol
        +autenticarRBAC()
    }

    class Reserva {
        +int id
        +date fecha
        +time hora
        +int comensales
        +string codigoQR
        +string estado
        +generarQR()
        +validarAforo()
    }

    class Plato {
        +int id
        +string nombre
        +string descripcion
        +float precio
        +string[] alergenos
    }

    class StockLocal {
        +int cantidadDisponible
        +boolean enStock
        +actualizarStock()
    }

    class PedidoTakeAway {
        +int id
        +datetime fechaHora
        +int tiempoEstimadoMin
        +float total
        +string estadoPago
        +procesarPagoPCI()
    }

    class DetallePedido {
        +int cantidad
        +string observaciones
        +float subtotal
    }

    class ComandaKDS {
        +int id
        +string estadoCocina
        +int prioridad
        +boolean alertaAlergeno
        +cambiarEstado(nuevoEstado)
    }

    Local "1" --> "*" Reserva : recibe
    Usuario "1" --> "*" Reserva : realiza
    Local "1" --> "*" StockLocal : gestiona
    Plato "1" --> "*" StockLocal : tiene
    Usuario "1" --> "*" PedidoTakeAway : ordena
    Local "1" --> "*" PedidoTakeAway : prepara
    PedidoTakeAway "1" *-- "*" DetallePedido : contiene
    Plato "1" --> "*" DetallePedido : incluido en
    PedidoTakeAway "1" --> "1" ComandaKDS : sincroniza (<2s)
```
