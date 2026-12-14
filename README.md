# 💰 Cobros Porteria

Aplicación web local para que portería y administración gestionen los cobros del colegio en cuatro pestañas: **🥖 Bocadillos**, **🍽️ Comedor**, **🌅 Madrugadores** y **📝 Otros** (notas). Controla quién ha pedido o se ha apuntado, qué día y cómo se paga. Funciona en el navegador, guarda todo en una base de datos **SQLite** (`bocadillos.db`) y no necesita internet.

---

## Índice

1. [Características](#características)
   - [Pestañas: Comedor, Madrugadores y Otros](#pestañas-comedor-madrugadores-y-otros)
2. [Guía de instalación](#guía-de-instalación)
3. [Uso diario](#uso-diario)
4. [Formas de pago y reglas](#formas-de-pago-y-reglas)
5. [Modo administrador](#modo-administrador)
6. [Configuración](#configuración)
7. [Copias de seguridad](#copias-de-seguridad)
8. [Estructura del proyecto](#estructura-del-proyecto)
9. [Referencia técnica](#referencia-técnica)
10. [Solución de problemas](#solución-de-problemas)

---

## Características

**Portería (modo normal)**
- Buscador de alumnos y empleados sin tildes ni mayúsculas, filtros por curso, "ya tienen bocadillo" y empleados (PROF / PAS).
- Varios bocadillos por persona y día, y varios días en un mismo pedido: al elegir una fecha en **➕ Añadir otro día** se añade al instante, sin pulsar nada más.
- Valores por defecto (Grande · Sin queso · Efectivo): si es el pedido estándar solo hay que pulsar **GUARDAR**.
- Botones grandes **Hoy** y **Mañana**.
- Aviso visual (banner rojo/amarillo) cuando se trabaja en un día que no es hoy o en un curso académico distinto del actual.
- Resumen por persona con pendientes de pago y cobro en **Efectivo** o **Tarjeta**.
- Los bocadillos **domiciliados (D)** y **facturados (F)** son de **solo consulta**.
- Atajos de teclado: `Enter` guardar · `Esc` cerrar · `G` grande · `P` pequeño · `Q` con/sin queso.
- Listado (para comedor) por día o por mes, con impresión. El desplegable **Ordenar** permite ordenar por **Nombre**, **Apellidos** o **Curso**; la impresión sale con ese mismo orden y la aplicación recuerda tu elección.

**Administración (modo administrador)**
- Domiciliados: solo se pueden **marcar como facturados (F)** (uno a uno o en lote) y **desmarcar** (F → D).
- Edición completa de cualquier bocadillo (fecha, tamaño, queso y forma de pago).
- **Buscador avanzado** por nombre, curso, forma de pago, fecha y pagado / no pagado, con texto libre.
- Contadores en vivo con importes por forma de pago, pagado, no pagado y total.
- **Exportar** a Excel (o CSV) e **imprimir** solo el resultado filtrado.
- **Historial de cambios** de pago, ediciones y borrados.
- **👥 Personas:** añadir, editar (nombre o curso) y eliminar personas directamente desde la aplicación, sin subir archivos. Al eliminar, avisa de los pedidos y de los bocadillos sin cobrar que se perderían.
- Carga masiva del listado desde `.csv`, `.txt` o `.xlsx` con **tres columnas: Nombre, Apellidos y Curso** (sigue disponible).

**Fiabilidad**
- Las escrituras se hacen de una en una y, si algo falla, se deshacen enteras.
- Si otro puesto modifica a una persona mientras la tienes abierta, la app avisa **sin perder tu selección** y te deja recargar o guardar igualmente.

---

## Pestañas: Comedor, Madrugadores y Otros

La barra de pestañas bajo la cabecera cambia de servicio. Todas comparten la lista de personas, los filtros, el orden, las fechas (Hoy / Mañana), el modo administrador, las formas de pago (`E`, `T`, `D`, `P`, `F`) y sus reglas (los domiciliados y facturados son de solo consulta en modo normal; el administrador factura y desmarca).

### 🍽️ Comedor
- En la tarjeta de la persona solo se eligen los **días** y si **se queda a comedor** (SÍ / NO) y su forma de pago. No hay tamaño ni queso.
- **Una comida como máximo por persona y día.** Solo se marcan los días en los que tiene comedor.
- Precio por comida: **8,50 € alumnos** y **4,25 € empleados** (se pueden cambiar en ⚙️ Precios).

### 🌅 Madrugadores
- La selección de días tiene dos modos: **📅 Diario** (se eligen días) y **🗓️ Mensual** (se eligen meses completos).
- Si una persona tiene un **mes completo**, no se pueden seleccionar días sueltos de ese mes.
- Un mes completo se puede **desmarcar y cambiar por días sueltos, solo si no está pagado** (`E`, `T` o `F`). Si ya está pagado, el administrador debe cambiar antes su forma de pago desde ✏️ Editar (por ejemplo a `P`).
- Al contratar un mes hay que quitar antes los días sueltos de ese mes.
- **Precios:**
  - **Día suelto (Diario): 5 €** por día.
  - **Mes completo (Mensual):** hay que elegir el **horario** antes de elegir el mes, y el precio depende del horario y del mes:

    | Horario | SEP, DIC y JUN | Resto de meses |
    |---|---|---|
    | 7:30 – 9:00 | 40 € | 60 € |
    | 8:00 – 9:00 | 31 € | 47 € |

  - Para cambiar el horario de un mes ya añadido hay que quitarlo (solo si no está pagado) y volver a añadirlo con el otro horario.

### 📝 Otros (notas)
- Solo sirve para crear notas. En lugar de personas aparecen notas con **Título** (equivale al nombre), **Asunto** (equivale al curso) y **Detalles** (texto libre).
- Los filtros usan el **Asunto**: botones por asunto, buscador por título, asunto o detalles, y ordenación por Título o Asunto.
- Cualquier usuario puede crear, editar y borrar notas. No dependen de la fecha.

### 💶 Precios (administrador)
Se cambian en **⚙️ Ajustes → 💶 Precios**. Un cambio de precio solo afecta a los registros nuevos: los ya guardados conservan el importe con el que se crearon. Los bocadillos mantienen su precio fijo (2 € grande, 1 € pequeño).

El buscador de administración (🔎), la exportación, la facturación en lote y el historial de cambios funcionan con cada servicio: se elige en el desplegable **Servicio**.

---

## Guía de instalación

### Requisitos

| Requisito | Detalle |
|---|---|
| Sistema operativo | Windows (el lanzador `.bat` es para Windows; en macOS/Linux se arranca con un comando) |
| Python | 3.9 o superior |
| Navegador | Chrome, Edge o Firefox actualizados |
| Paquetes de Python | `Flask` (obligatorio), `openpyxl` (recomendado, para Excel) y `waitress` (para el servidor del colegio) |

### Paso 1 · Instalar Python

1. Descarga Python desde <https://www.python.org/downloads/>.
2. En el instalador marca **"Add python.exe to PATH"** antes de pulsar *Install Now*.
3. Comprueba la instalación abriendo una terminal (`cmd` o PowerShell):

   ```bash
   python --version
   ```

### Paso 2 · Copiar el proyecto

Descomprime `Bocadillos_SQLite.zip` en una carpeta con permisos de escritura, por ejemplo `C:\Bocadillos\Bocadillos_SQLite`. La carpeta debe poder escribirse porque ahí se guarda `bocadillos.db`.

### Paso 3 · Instalar las dependencias

Desde la carpeta del proyecto:

```bash
cd C:\Bocadillos\Bocadillos_SQLite
pip install -r requirements.txt
```

Si `pip` no se reconoce, usa `python -m pip install -r requirements.txt`.

> Sin `openpyxl` la aplicación funciona igual, pero cargar listados `.xlsx` no estará disponible y las exportaciones saldrán en CSV.

### Paso 4 · Arrancar

- **Windows:** doble clic en `Iniciar_Bocadillos.bat`.
- **Cualquier sistema:**

  ```bash
  python app.py
  ```

Se abre el navegador en <http://127.0.0.1:5000>. Deja abierta la ventana negra de la terminal mientras uses la aplicación; al cerrarla, la aplicación se detiene.

### Paso 5 · Primera configuración

1. Pulsa el icono **🔐** de la cabecera e introduce la contraseña de administrador (por defecto `admin1234`).
2. **Cambia la contraseña por defecto** (ver [Configuración](#configuración)).
3. Pulsa **⚙️ Ajustes → 📄 Cargar nombres-curso** y adjunta tu archivo con **tres columnas**: *Nombre*, *Apellidos* y *Curso* (por ejemplo `Ana ; Pérez Gómez ; 3º EP`). La primera fila puede ser el encabezado (se ignora). Las personas con curso `PROF` o `PAS` se tratan como empleados. Si el archivo trae solo dos columnas (*Nombre completo* y *Curso*), se separa el nombre de los apellidos de forma aproximada (primera palabra = nombre), y puedes corregirlo después en **👥 Personas**.
4. Elige *Reemplazar* para empezar de cero o *Añadir* para ampliar el listado actual.

> ⚠️ **Reemplazar** borra todo el listado **y todos los pedidos existentes**. Haz una copia de seguridad antes.

### Instalación en el servidor del colegio (varios ordenadores)

La aplicación se instala **una sola vez en el servidor**; los demás ordenadores solo necesitan un navegador. No hay que instalar nada en ellos.

1. **Instala Python y las dependencias en el servidor** (pasos 1 a 3 anteriores). Usa un servidor con Windows encendido en horario escolar.
2. **Copia el proyecto en un disco local del servidor**, por ejemplo `C:\Bocadillos\Bocadillos_SQLite`. No lo pongas en una carpeta de red compartida: SQLite puede corromperse si el archivo se abre por red.
3. **Cambia la contraseña de administrador** en `Iniciar_Servidor.bat` (línea `BOCADILLOS_ADMIN_PASS`).
4. **Arranca con `Iniciar_Servidor.bat`.** Usa `waitress`, un servidor preparado para uso continuado y varios puestos a la vez (el `Iniciar_Bocadillos.bat` es solo para un equipo y pruebas).
5. **Abre el puerto 5000 en el cortafuegos de Windows** (terminal como administrador):

   ```bat
   netsh advfirewall firewall add rule name="Bocadillos" dir=in action=allow protocol=TCP localport=5000
   ```
6. **Fija la dirección del servidor.** Pide a informática una IP fija o un nombre interno (por ejemplo `http://bocadillos:5000`). Los puestos de portería y administración entran a esa dirección desde el navegador; conviene crear un acceso directo en el escritorio.
7. **Que arranque solo.** Programa `Iniciar_Servidor.bat` en el *Programador de tareas* de Windows: desencadenador "Al iniciar el sistema", ejecutar aunque no haya sesión iniciada. Para un servicio con reinicio automático, informática puede usar NSSM.
8. **Programa la copia de seguridad.** `Copia_Seguridad.bat` guarda una copia con fecha en la carpeta `copias/` y es segura aunque la aplicación esté en marcha. Prográmala a diario con el Programador de tareas y copia esa carpeta fuera del servidor de vez en cuando.

**Comprobación:** desde otro ordenador abre `http://IP-O-NOMBRE-DEL-SERVIDOR:5000`. Si no carga, revisa el cortafuegos (paso 5) y que ambos equipos estén en la misma red o VLAN.

**Seguridad y protección de datos**

- La aplicación **no usa HTTPS ni cuentas de usuario**: la contraseña de administrador viaja sin cifrar por la red del colegio. Limita el acceso a las VLAN de portería y administración, o pide a informática que la publique detrás de un proxy con HTTPS (IIS, nginx o Caddy).
- **No la expongas a internet.** Úsala solo dentro de la red del colegio.
- Contiene nombres de alumnos menores y datos de cobro: consúltalo con el responsable de protección de datos del colegio y mantén las copias de seguridad en un lugar con acceso restringido.
- Se recomienda un único servidor ejecutando la aplicación (no varias copias sobre el mismo archivo).

---

## Uso diario

1. Elige la fecha (o pulsa **Hoy** / **Mañana**).
2. Busca a la persona y pulsa sobre ella.
3. En **🛒 Comprar** ajusta tamaño, queso y forma de pago, y pulsa **GUARDAR**.
4. En **📊 Resumen** consulta el histórico de la persona, filtra por fechas o pago y cobra los pendientes.
5. El panel de la derecha muestra el listado para comedor del día (o del mes). **🖨️ Imprimir lista** imprime un día concreto.

---

## Formas de pago y reglas

| Código | Significado | Se considera |
|---|---|---|
| `E` | Efectivo | Pagado |
| `T` | Tarjeta | Pagado |
| `F` | Facturado | Pagado |
| `P` | Pendiente de pago | No pagado |
| `D` | Domiciliado (pendiente de facturar) | No pagado |

| Acción | Modo normal | Administrador |
|---|---|---|
| Crear pedidos con E, T, D o P | ✅ | ✅ |
| Cobrar un pendiente (P → E/T) | ✅ | ✅ |
| Ver domiciliados y facturados | ✅ (solo consulta) | ✅ |
| Modificar o borrar D / F | ❌ | ✅ |
| Facturar (D → F) | ❌ | ✅ |
| Desmarcar facturado (F → D) | ❌ | ✅ |
| Editar cualquier detalle de un bocadillo | ❌ | ✅ |
| Buscador avanzado, exportar, historial | ❌ | ✅ |
| Añadir, editar o eliminar personas | ❌ | ✅ |

Precios: **Grande 2 €**, **Pequeño 1 €** (constantes `PRECIO_GRANDE` y `PRECIO_PEQUENO` en `app.py`).

---

## Modo administrador

Pulsa **🔐**, escribe la contraseña y aparecen los botones de administración. En su lugar aparece el icono **⚙️ Ajustes**, un desplegable con:

- **👥 Personas**, **💶 Precios** y **📄 Cargar nombres-curso**.
- **🔠 Tamaño del texto:** alterna entre **Grande** (por defecto) y **Normal**; cada pulsación cambia al otro modo y la aplicación recuerda tu elección en ese navegador. La impresión no cambia de tamaño.
- **🚪 Salir admin.**

El botón **🔎 Administración** (buscador avanzado) sigue en la cabecera.

### 👥 Gestionar personas

La opción **⚙️ Ajustes → 👥 Personas** abre una ventana con el listado completo, un buscador y un formulario:

- **Añadir:** escribe nombre, apellidos y curso y pulsa *Añadir persona*. Si el curso es `PROF` o `PAS` se guarda como empleado. No se permiten duplicados (mismo nombre y curso, sin distinguir tildes ni mayúsculas).
- **Editar:** pulsa ✏️ para corregir el nombre, los apellidos o el curso; sus pedidos se conservan.
- **Eliminar:** pulsa 🗑️. La aplicación muestra cuántos pedidos tiene y cuántos están sin cobrar o sin facturar, y pide confirmación. Se borran también sus pedidos y no se puede deshacer.

Las altas, ediciones y bajas quedan registradas en el historial de cambios.

### 🔎 Buscador avanzado

El cuadro de texto acepta cualquier combinación de palabras; todas deben coincidir. Ejemplos:

| Escribes | Encuentra |
|---|---|
| `ana` | pedidos de personas con "ana" en el nombre |
| `3º ep tarjeta` | pedidos pagados con tarjeta del curso 3º EP |
| `11/12/2026` o `2026-12-11` | pedidos de ese día |
| `no pagado` | pendientes (P) y domiciliados sin facturar (D) |
| `1º eso pendiente` | pendientes de pago de 1º ESO |
| `d` (una sola letra) | forma de pago con ese código |

Las palabras se pueden combinar con los filtros de curso, forma de pago (chips E/T/D/F/P), estado y rango de fechas.

Desde la misma pantalla puedes seleccionar filas y **facturar**, **desmarcar** o **cobrar** en lote, **exportar** el resultado a Excel/CSV e **imprimirlo**.

### 📜 Historial de cambios

Registra cada cambio de pago (incluidos F y desmarcados), edición o borrado con fecha y hora, modo (admin o portería) y la IP del equipo. No hay cuentas de usuario, por eso no se guarda un nombre.

---

## Configuración

Se hace con variables de entorno antes de arrancar.

| Variable | Por defecto | Para qué sirve |
|---|---|---|
| `BOCADILLOS_ADMIN_PASS` | `admin1234` | Contraseña del modo administrador |
| `BOCADILLOS_HOST` | `127.0.0.1` | `0.0.0.0` para permitir otros equipos de la red |

Ejemplo permanente en Windows: edita `Iniciar_Bocadillos.bat` y añade antes de `python app.py`:

```bat
set BOCADILLOS_ADMIN_PASS=MiContraseñaSegura
```

El puerto (5000) se cambia en la última línea de `app.py`.

---

## Copias de seguridad

Todos los datos están en un único archivo: **`bocadillos.db`**.

- **Copia:** cierra la aplicación y copia `bocadillos.db` a otra carpeta o unidad, con la fecha en el nombre.
- **Restaurar:** cierra la aplicación y sustituye `bocadillos.db` por la copia.
- La exportación por rango de fechas (`/api/exportar`) deja sus archivos en `Exportaciones_Bocadillos/`; el botón **Exportar filtrado** del buscador descarga el archivo directamente.
- Al actualizar la aplicación, la base de datos se migra sola al arrancar (se añaden la revisión por persona y la tabla del historial); aun así, haz copia antes.

---

## Estructura del proyecto

```
Bocadillos_SQLite/
├── app.py                  # Servidor Flask + API + acceso a SQLite
├── bocadillos.db           # Base de datos (se crea al primer arranque si no existe)
├── requirements.txt        # Dependencias de Python
├── Iniciar_Bocadillos.bat  # Lanzador para un solo equipo (pruebas)
├── Iniciar_Servidor.bat    # Lanzador para el servidor (varios puestos, waitress)
├── Copia_Seguridad.bat     # Copia de seguridad con fecha en copias/
├── templates/
│   └── index.html          # Interfaz (HTML + JavaScript)
├── static/
│   └── styles.css          # Estilos
└── Exportaciones_Bocadillos/   # Se crea al exportar un rango de fechas
```

---

## Referencia técnica

**Tablas**

| Tabla | Contenido |
|---|---|
| `personas` | `id`, `nombre` (completo), `nombre_pila`, `apellidos`, `clase`, `es_empleado`, `activo`, `rev` (contador de cambios) |
| `pedidos` | Bocadillos: `id`, `persona_id`, `fecha`, `tamano`, `queso`, `pago`, `actualizado_en` |
| `comedor` | `id`, `persona_id`, `fecha`, `pago`, `precio` (único por persona y día) |
| `madrugadores` | `id`, `persona_id`, `tipo` (`DIA` o `MES`), `fecha`, `mes`, `pago`, `precio` |
| `notas` | `id`, `titulo`, `asunto`, `detalles` |
| `config` | Precios editables |
| `historial_cambios` | Registro de cambios de pago, ediciones, borrados y precios (con el servicio) |

**Endpoints principales**

| Ruta | Uso |
|---|---|
| `GET /api/estado?fecha=` | Personas y pedidos de un día |
| `GET /api/resumen_mes?mes=` | Resumen mensual |
| `GET /api/dias_persona?persona_id=` | Histórico de bocadillos de una persona y su revisión |
| `GET /api/servicio/dias_persona?modulo=&persona_id=` | Histórico de comedor o madrugadores de una persona |
| `POST /api/servicio/guardar` | Guardar días/meses de comedor o madrugadores |
| `GET /api/servicio/resumen_mes?modulo=&mes=` | Resumen mensual de comedor o madrugadores |
| `GET /api/notas` · `POST /api/notas/guardar` · `/eliminar` | Notas de la pestaña Otros |
| `POST /api/admin/config` | Cambiar precios (admin) |
| `POST /api/guardar` | Guardar o borrar pedidos (comprueba la revisión) |
| `POST /api/actualizar_pagos` | Cambiar pago de bocadillos de una persona |
| `POST /api/importar_censo` | Cargar nombres y cursos (admin) |
| `POST /api/admin/buscar` | Buscador avanzado (admin) |
| `POST /api/admin/cambiar_pagos` | Facturar/desmarcar/cobrar en lote (admin) |
| `POST /api/admin/editar_pedido` | Editar un bocadillo (admin) |
| `POST /api/admin/exportar_filtrado` | Exportar el resultado filtrado (admin) |
| `POST /api/admin/historial` | Consultar el historial (admin) |
| `POST /api/admin/personas` | Listar personas con su nº de pedidos (admin) |
| `POST /api/admin/personas/crear` · `editar` · `eliminar` | Añadir, editar o eliminar una persona (admin) |

Las rutas de administración exigen la contraseña de administrador.

---

## Solución de problemas

| Problema | Solución |
|---|---|
| `python` no se reconoce | Reinstala Python marcando *Add python.exe to PATH*, o usa `py app.py`. |
| `ModuleNotFoundError: flask` | Ejecuta `pip install -r requirements.txt`. |
| "Falta instalar openpyxl…" al cargar un `.xlsx` | Ejecuta `pip install openpyxl`, o carga un `.csv`. |
| El puerto 5000 está ocupado | Cierra la otra ventana de la aplicación o cambia el puerto en `app.py`. |
| "La base de datos está ocupada" | Espera unos segundos y pulsa GUARDAR de nuevo (tu selección sigue en pantalla). |
| Aviso "Otro puesto ha modificado…" | Elige *Ver lo guardado* para recargar o *Guardar igualmente lo mío*. |
| Olvidé la contraseña de administrador | Arranca con `BOCADILLOS_ADMIN_PASS` definida con una nueva. |
| El día aparece en rojo | Estás en un día distinto de hoy o en otro curso académico: pulsa **Volver a hoy**. |
| Una persona domiciliada no se deja cobrar | Es lo esperado: solo administración puede facturarla. |

## 👤 Autor

- **Óscar Renilla Rodríguez** — [@OscarRenilla](https://github.com/OscarRenilla)
- **Portfolio Web** — [oscar-renilla-portfolio.vercel.app](https://oscar-renilla-portfolio.vercel.app/)
