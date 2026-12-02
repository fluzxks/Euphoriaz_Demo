# Euphoriaz by Triad · Caso de estudio técnico

**Comercio electrónico de streetwear con gestión de inventario, conciliación manual de transferencias y seguimiento de pedidos.**

[Visitar la tienda original](https://euphoriaz.cl) · **Demo guiada disponible por mensaje privado**

La demo ejecuta la misma interfaz y los mismos flujos del proyecto original en un entorno local con PostgreSQL de pruebas. Este repositorio es el caso de estudio del proyecto. El código de la aplicación, la configuración de despliegue y los datos operativos se mantienen en el repositorio privado.

## El panel en acción

Las capturas muestran el panel original con un pedido, un comprobante y un abono ficticios.

### 1. Priorizar lo que requiere revisión

La bandeja agrupa pedidos por etapa. El vendedor puede filtrar y abrir el comprobante asociado sin salir del pedido.

![Bandeja del panel de Euphoriaz con un pedido ficticio pendiente de revisión](docs/panel/01-bandeja.webp)

### 2. Separar la recepción del comprobante y la confirmación del pago

El visor muestra el archivo que adjuntó el cliente. Después de contrastarlo con la cuenta receptora, el vendedor confirma el abono por separado. A partir de ahí, puede avanzar el pedido hasta la entrega.

![Visor administrativo con un comprobante de transferencia ficticio](docs/panel/02-comprobante.webp)

### 3. Comprobar el efecto en las métricas

Esta vista muestra cómo se refleja la confirmación en ventas, unidades y ticket promedio. En el ejemplo, el panel registra una venta de prendas por $21.950 CLP.

![Estadísticas del panel original tras confirmar un abono ficticio](docs/panel/03-estadisticas.webp)

## Qué construí

| Área | Qué se puede recorrer |
| --- | --- |
| Inicio | Portada editorial, video, lanzamientos, destacados, categorías, ofertas y suscripción al drop. |
| Catálogo | Búsqueda, filtros, ficha de prenda, galería con detalle y zoom, talla, medidas y disponibilidad. |
| Nosotros | Contenido editorial de la marca administrado desde el panel. |
| Carrito | Estado vacío, selección de talla, revisión de cantidades, cupón y reserva temporal de inventario. |
| Entrega y pago | Datos del comprador, elección de entrega, resumen del total, creación de pedido e instrucciones de transferencia. |
| Comprobante y seguimiento | Vista previa del archivo, consulta del pedido y cambios de estado. |
| Administración | Pedidos, estadísticas, inventario, portada y drop, carruseles y categorías, editor de marca, cuentas receptoras, cupones, campañas y seguridad. |

## Arquitectura

```mermaid
flowchart LR
    Browser["Navegador · HTML, CSS y JavaScript"]
    Edge["Cloudflare · DNS y capa de red"]
    Proxy["Caddy · HTTPS y proxy inverso"]
    App["Python · WSGI con Waitress y Werkzeug"]
    DB[("PostgreSQL · datos transaccionales")]
    Objects[("R2 · objetos privados")]
    Mail["Resend · correo"]
    Scan["ClamAV · análisis de comprobantes"]
    Backup["Restic · respaldo cifrado"]

    Browser --> Edge --> Proxy --> App
    App --> DB
    App --> Objects
    App --> Mail
    App --> Scan
    DB --> Backup
    Objects --> Backup
```

El navegador muestra el catálogo, guía el pago y renderiza los estados. El servidor verifica disponibilidad, precios, condiciones y permisos. PostgreSQL conserva inventario, pedidos y abonos. Los archivos y el correo son integraciones del entorno operativo. La demo guiada usa su propia base, trabaja con archivos ficticios y mantiene deshabilitado el envío externo.

## Flujo de compra y conciliación

```mermaid
sequenceDiagram
    actor Cliente
    participant Tienda as Tienda web
    participant API as Servidor Python
    participant DB as PostgreSQL
    actor Vendedor

    Cliente->>Tienda: Elige talla y agrega al carrito
    Tienda->>API: Solicita reserva
    API->>DB: Comprueba disponibilidad y registra reserva
    Cliente->>Tienda: Elige entrega y confirma el pedido
    Tienda->>API: Envía datos de compra
    API->>DB: Valida total y crea el pedido
    API-->>Cliente: Código y pasos para transferir
    Cliente->>Tienda: Adjunta comprobante
    Tienda->>API: Envía archivo
    API->>DB: Registra pendiente de revisión
    Vendedor->>API: Revisa el comprobante y verifica el abono
    API->>DB: Registra el abono y cambia el estado
    Cliente->>API: Consulta seguimiento
    API-->>Cliente: Estado actualizado del pedido
```

### Reglas e invariantes

- **Inventario.** La disponibilidad se calcula por talla. Las reservas compiten por las mismas unidades y las operaciones de compra se coordinan en PostgreSQL. Al vencer la reserva se libera el inventario disponible.
- **Total de compra.** El servidor valida precio, cupón y entrega al confirmar. La interfaz muestra la estimación antes de registrar el pedido.
- **Cupones.** El panel distingue promociones sobre las prendas y despacho gratis. La gestión contempla vigencia, límite de usos y liberación por vencimiento del pedido pendiente.
- **Transferencia.** Un comprobante inicia revisión. El operador confirma el abono tras contrastarlo con la cuenta receptora y registra el remitente y la fecha.
- **Indicadores.** El panel separa pedidos ingresados, reservas vencidas y ventas con pago confirmado. El registro del pedido, el estado de entrega y el abono son eventos distintos.
- **Trazabilidad.** El flujo de administración cambia el estado y el cliente puede consultarlo desde el seguimiento.

```mermaid
stateDiagram-v2
    state "Esperando comprobante" as Espera
    state "Pendiente de revisión" as Revision
    state "Pago confirmado" as Confirmado
    state "Preparando pedido" as Preparando
    state "En camino" as Camino
    state "Entregado" as Entregado
    [*] --> Espera
    Espera --> Revision: Comprobante adjunto
    Revision --> Confirmado: Abono confirmado
    Confirmado --> Preparando
    Preparando --> Camino
    Camino --> Entregado
```

## Operación desde el panel

```mermaid
flowchart LR
    A["Panel de administración"]
    A --> O["Pedidos y cobros"]
    A --> C["Catálogo y contenido"]
    A --> M["Promociones y comunicación"]
    A --> G["Datos y acceso"]
    O --> P["Pedidos · filtrar, exportar, revisar comprobantes y avanzar estados"]
    O --> T["Transferencias · ordenar cuentas y consultar abonos"]
    C --> I["Productos · fichas, fotos, variantes, precios y stock"]
    C --> D["Inicio y drop · portada y programación"]
    C --> R["Carruseles y categorías · selección y orden"]
    C --> N["Nosotros · textos y fotografías"]
    M --> U["Descuentos · códigos, vigencia, límites y despacho gratis"]
    M --> E["Campañas · composición, vista previa e historial"]
    G --> S["Estadísticas · ventas, demanda, audiencia y exportaciones"]
    G --> L["Seguridad · segundo factor, llaves y recuperación"]
```

| Módulo | Responsabilidad |
| --- | --- |
| Pedidos | Filtrar la bandeja, revisar archivos, conciliar pagos y actualizar estados. |
| Estadísticas | Revisar ventas, unidades, ticket promedio, demanda, audiencia medida y estado de pedidos. |
| Productos | Mantener fichas, fotos, variantes, precios y stock por talla. |
| Inicio y drop | Administrar contenido de portada y la programación del lanzamiento. |
| Carruseles y categorías | Ordenar colecciones y decidir qué prendas aparecen en Inicio. |
| Nosotros | Actualizar textos y fotografías editoriales. |
| Transferencias | Gestionar cuentas receptoras, orden de respaldo e historial de abonos. |
| Descuentos | Configurar códigos, vigencia, límites y despacho gratis. |
| Campañas | Redactar avisos del drop y previsualizar el correo. |
| Seguridad | Gestionar segundo factor, llaves de acceso y recuperación de cuenta. |

## Decisiones de ingeniería

| Decisión | Qué resuelve | Qué requiere |
| --- | --- | --- |
| PostgreSQL como fuente de verdad | Evita que el navegador decida el stock o el importe definitivo. | Coordinar escrituras concurrentes, migraciones y restauración. |
| Transferencia con revisión manual | Separa recepción de un archivo y validación del dinero recibido. | Una bandeja operativa y un registro claro de abonos. |
| Archivos privados y análisis | Restringe el acceso a comprobantes y permite examinarlos antes de usarlos en el proceso operativo. | Almacenamiento privado, validación de entrada y escáner disponible. |
| Interfaz sin framework de componentes | Permite cargar recursos según la pantalla y reducir dependencias del navegador. | Cuidar la navegación, el estado compartido, la accesibilidad y las regresiones. |
| Respaldo cifrado fuera del servidor | Permite recuperar datos si falla el origen. | Guardar la clave aparte y probar que la restauración funciona. |
| Datos operativos aislados de la demo | Permite probar tienda y panel sin pedidos, pagos ni correos reales. | Base de prueba, cuentas inventadas y proveedores externos deshabilitados. |

### Rendimiento, seguridad y descubrimiento

- Imágenes optimizadas para la carga, variantes para galería y zoom, y navegación con recursos compartidos.
- Sesiones de administración, TOTP y llaves de acceso. Validación de origen, política de contenido, límites de solicitudes y validación de comprobantes.
- Metadatos, URLs limpias, canónicas, sitemap y vista previa al compartir.
- Alertas operativas y copias cifradas con restauración de prueba documentada.

## Qué se puede verificar en una demo guiada

1. Recorrer Inicio, abrir Nosotros, buscar una polera, filtrar por talla y abrir su galería.
2. Registrar una suscripción ficticia y mostrar el carrito vacío antes de comprar.
3. Elegir una talla, revisar la modalidad de entrega y el total, y crear un pedido ficticio.
4. Adjuntar un comprobante de prueba y ver **Pendiente de revisión**.
5. Abrir el pedido desde el panel, revisar el archivo, confirmar el abono simulado y marcarlo **Entregado**.
6. Comprobar el estado final desde la tienda y revisar su reflejo en estadísticas.
7. Explorar inventario, edición de contenido, cupones, campañas y ajustes administrativos.

El proyecto incluye pruebas de integración para concurrencia de inventario, vencimiento de reservas, cupones, cuentas receptoras y permisos HTTP, además de pruebas de navegador para compra, comprobante, administración y seguimiento. El recorrido guiado sirve para observar el flujo. Las pruebas de producción y de carga se evalúan por separado.

## Acceso

**Puedes pedir una demo por mensaje privado.** La versión fiel se ejecuta localmente con datos ficticios. Esta página documenta el proyecto y sirve como referencia para revisar arquitectura, alcance y decisiones durante una entrevista.
