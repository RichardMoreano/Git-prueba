# Proyecto Semestral: Sistema de Órdenes de Compra, Facturación y Envíos

## Descripción del Proyecto

Sistema de consola en Python que cubre el flujo completo de órdenes de compra: login seguro, registro de órdenes (RF1–RF3), emisión de facturas con cálculo de IVA (RF4), despacho de productos (RF5) e integración CI/CD mediante GitHub Actions (RF6). Toda la información se almacena en SQLite para facilitar la persistencia.

## Integrantes del Grupo

- Richard Moreano
- Nicolás Castro

## Estructura del Proyecto

```
Proyecto_Semestral/
├── README.md
├── .github/workflows/pipeline.yml   # Pipeline CI/CD (RF6)
├── database/
│   └── proyecto.db     # Base de datos SQLite (se crea automáticamente)
├── evidencias/             # Capturas de pantalla del proceso de desarrollo
│   ├── branches.jpeg
│   ├── commits 1.png
│   ├── commit 2.jpeg
│   ├── feature dev2.jpeg
│   ├── issues.png
│   ├── kanban.png
│   ├── kanban done.jpeg
│   ├── pr dev.jpeg
│   ├── pr qa.jpeg
│   └── prs abiertos.png
└── src/
    ├── app.py                      # Punto de entrada
    ├── login.py                    # Módulo de autenticación (RF2)
    ├── menu.py                     # Menú principal (RF3)
    ├── orden_compra.py             # Gestión de órdenes (RF1)
    ├── factura.py                  # Emisión de facturas (RF4)
    └── envio.py                    # Registro de envíos (RF5)
```

## Funcionalidades Implementadas

- **Login (RF2):** Validación de credenciales contra tabla `usuarios` con contraseñas hasheadas.
- **Órdenes de compra (RF1):** Crear, listar y ver detalle de órdenes con múltiples productos. Estados: `OC_CREADA`, `FACTURADA`, `DESPACHADA`.
- **Menú principal (RF3):** Navegación a todas las operaciones desde consola.
- **Facturación (RF4):** Emisión de factura por orden, cálculo automático de IVA 19% y total, y cambio de estado de la orden a `FACTURADA`.
- **Envíos (RF5):** Registro de despacho asociado a una factura, anotando detalle del envío y cambiando estados de factura (`PENDIENTE` → `DESPACHADO`) y orden (`DESPACHADA`).
- **CI/CD (RF6):** Workflow `pipeline.yml` que ejecuta checkout, prepara Python 3.11, instala dependencias, realiza chequeo estático, corre pruebas y deja pasos de build/deploy configurables.


## Base de Datos
Tablas creadas automáticamente en `database/proyecto.db` al iniciar la aplicación:
- `usuarios(id, username, password_hash)`
- `ordenes_compra(id, numero, cliente, direccion, telefono, comuna, region, items_json, total, estado)`
- `facturas(id, orden_id, fecha_emision, monto_neto, monto_iva, monto_total, estado_envio)`
- `envios(id, factura_id, fecha_envio, detalle_envio, estado)`


## Instalación y Ejecución

1. **Requisitos:** Python 3.11+, terminal.
2. **Clonar y ejecutar:**

### Pasos para ejecutar

1. **Clonar o descargar el proyecto**
   ```bash
   git clone https://github.com/NicolasCastro17/Proyecto_Semestral.git
   cd Proyecto_Semestral
   ```

2. **Ejecutar el programa**
   ```bash
   python src/app.py
   ```
   
   **Alternativa desde la raíz del proyecto:**
   ```bash
   python -m src.app
   ```

### Credenciales por defecto
- **Usuario**: `admin`
- **Contraseña**: `admin123`

### Flujo básico
1. Iniciar sesión.
2. Crear una orden (opción 2 del menú) ingresando productos y precios.
3. Emitir factura (opción 4) indicando el ID de la orden; se calcula IVA y total.
4. Registrar envío (opción 6) seleccionando la factura generada y añadiendo detalle de despacho.
5. Usar las opciones 1, 3, 5 y 7 para consultar órdenes, detalles, facturas y envíos.

## CI/CD con GitHub Actions
El archivo `.github/workflows/pipeline.yml` ejecuta automáticamente en ramas `main`, `dev`, `qa` y `feature/**`:
1. **Checkout** del repositorio.
2. **Python 3.11** configurado.
3. **Instalación de dependencias** desde `requirements.txt` si existe.
4. **Chequeo estático** con `python -m compileall src`.
5. **Pruebas** con `pytest` cuando hay carpeta `tests/`.
6. Pasos de **build** y **deploy** listos para personalizar según el entorno (Heroku, Netlify, etc.).

## Notas Técnicas

- Uso de rutas con `pathlib` para portabilidad.
- Persistencia en SQLite sin dependencias externas.
- Los import nunca están dentro de bloques `try/except` para mantener claridad de errores.
