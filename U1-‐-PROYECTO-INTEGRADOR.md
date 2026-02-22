# **Formulario de Registro de Alumno**
## 1. Resumen

`formulario3.py` es una aplicación GUI (Interfaz Gráfica de Usuario) que presenta un formulario estructurado en dos secciones:

- **Datos del Alumno:** nombre completo, teléfono, correo electrónico y género.
- **Información Académica:** carrera, semestre y número de control.

Al pulsar el botón **Enviar Datos**, la aplicación valida que todos los campos estén completos y que el correo tenga un formato válido. Si hay errores, muestra un diálogo de advertencia listando los campos pendientes. Si todo es correcto, muestra un resumen de los datos capturados en una ventana emergente.

## 2. Arquitectura y Lógica

### Estructura General

La aplicación sigue el patrón funcional estándar de **Flet**, donde toda la lógica reside dentro de la función `main(page)`, que actúa como el punto de entrada y controlador principal.

```
main(page)
│
├── Configuración de la ventana (título, tamaño, color)
│
├── Definición de controles UI (TextFields, Dropdowns, RadioGroup)
│
├── Definición de diálogos modales (dlg_modal, dlg_error)
│
├── Lógica de validación (validar_campos)
│
├── Manejador del evento "Enviar" (enviar_click)
│
└── Construcción del layout y renderizado (page.add)
```

### Flujo de Eventos

Flet utiliza un **modelo reactivo basado en eventos**. Cuando el usuario interactúa con un control (por ejemplo, hace clic en un botón), se dispara una función de callback (`on_click`). Dentro de esa función, se modifican los controles y se llama a `page.update()` para que Flet re-renderice la interfaz con los cambios aplicados.

```
[Usuario hace clic en "Enviar"]
        │
        ▼
  enviar_click(e)
        │
        ├─► validar_campos() ──► ¿Hay errores?
        │                              │
        │                    SÍ ───────┴──── NO
        │                    │               │
        │             Mostrar dlg_error   Mostrar dlg_modal
        │                    │               │
        └────────────────────┴───── page.update()
```

---

## 3. Desglose de Funciones

### `main(page: ft.Page)`

**Parámetros:**
- `page` (`ft.Page`): Objeto raíz proporcionado automáticamente por Flet. Representa la ventana completa de la aplicación.

**Propósito:**
Punto de entrada de la aplicación. Configura la ventana, instancia todos los controles, define la lógica de negocio y construye el árbol de widgets de la UI. Es la función que Flet invoca al iniciar la app.

**Retorna:** `None`

---

### `validar_campos() → list[str]`

**Parámetros:** Ninguno (accede por clausura a los controles definidos en `main`).

**Propósito:**
Recorre cada campo del formulario y verifica que no esté vacío. Adicionalmente, aplica una validación de formato al campo de correo electrónico usando una **expresión regular (regex)**:

```python
patron_email = r'^[\w\.-]+@[\w\.-]+\.\w{2,}$'
```

Este patrón valida que el correo tenga la estructura `usuario@dominio.extension`.

**Retorna:**
Una lista de cadenas (`list[str]`) con los mensajes de error correspondientes a cada campo inválido. Si la lista está **vacía**, todos los campos son válidos.

---

### `enviar_click(e)`

**Parámetros:**
- `e`: Objeto de evento de Flet (generado automáticamente por el callback `on_click`).

**Propósito:**
Manejador del evento de clic del botón **Enviar Datos**. Llama a `validar_campos()` y, dependiendo del resultado:

- **Con errores:** Construye el mensaje de campos faltantes, lo asigna al contenido de `dlg_error` y lo despliega.
- **Sin errores:** Construye un resumen textual con todos los datos capturados, lo asigna al contenido de `dlg_modal` y lo despliega.

En ambos casos, guarda el diálogo en `page.overlay` (solo si no existe ya) para evitar duplicados, y llama a `page.update()`.

**Retorna:** `None`

---

### `cerrar_dialogo(e)` y `cerrar_dialogo_error(e)`

**Parámetros:**
- `e`: Objeto de evento de Flet.

**Propósito:**
Cierran sus respectivos diálogos modales (`dlg_modal` y `dlg_error`) al establecer `dialog.open = False` y llamar a `page.update()`.

**Retorna:** `None`

---

## 4. Componentes de Interfaz (UI)

| Control Flet | Instancias | Propósito |
|---|---|---|
| `ft.TextField` | 6 | Captura de texto libre: nombre, apellidos, teléfono, número de control y correo. |
| `ft.RadioGroup` + `ft.Radio` | 1 grupo, 2 opciones | Selección exclusiva de género (Masculino / Femenino). |
| `ft.Dropdown` | 2 | Selección de carrera y semestre desde listas predefinidas. |
| `ft.ElevatedButton` | 1 | Botón principal de envío con ícono y estilo personalizado. |
| `ft.AlertDialog` | 2 | Ventanas modales para mostrar el resumen de datos y los errores de validación. |
| `ft.Column` | 1 | Organiza todos los controles verticalmente con scroll automático. |
| `ft.Row` | 4 | Organiza controles horizontalmente (por ejemplo, apellidos en la misma fila). |
| `ft.Container` | 2 | Proporciona fondo, padding, bordes redondeados y alineación al layout principal y al botón. |
| `ft.Divider` | 1 | Separador visual entre las secciones "Datos del Alumno" e "Información Académica". |
| `ft.Text` | Varios | Títulos de sección y texto informativo dentro de los diálogos. |

### Decisiones de Diseño Destacadas

- **`expand=1` en `TextField`:** Hace que los campos se expandan para ocupar el espacio disponible dentro de sus `Row`, logrando un layout responsive sin definir anchos fijos.
- **`scroll=ft.ScrollMode.AUTO` en `Column`:** Permite que el formulario sea desplazable si el contenido supera la altura de la ventana.
- **`page.overlay`:** Los `AlertDialog` se agregan al overlay de la página (capa superior) en lugar de al árbol principal, lo cual es el mecanismo correcto en Flet para mostrar diálogos modales.
- **Verificación `if dlg not in page.overlay`:** Evita que el mismo diálogo se registre múltiples veces en el overlay al hacer clic en "Enviar" repetidamente.

---

## 5. Guía de Uso

### Prerrequisitos

Asegúrate de tener **Python 3.8+** instalado. Luego, instala el framework Flet:

```bash
pip install flet
```

### Ejecución

Clona o descarga el repositorio y ejecuta el script desde la terminal:

```bash
python formulario3.py
```

La aplicación se abrirá automáticamente en el **navegador web predeterminado** (modo `WEB_BROWSER`), gracias a la última línea del script:

```python
ft.run(main, view=ft.AppView.WEB_BROWSER)
```

> **Nota:** Para ejecutarla como ventana de escritorio nativa, cambia `ft.AppView.WEB_BROWSER` por `ft.AppView.FLET_APP`.

### Uso del Formulario

1. Completa todos los campos de la sección **Datos del Alumno** y **Información Académica**.
2. Haz clic en **Enviar Datos**.
   - Si algún campo está vacío o el correo tiene formato inválido, aparecerá un diálogo de error detallando los campos a corregir.
   - Si todos los datos son válidos, se mostrará un resumen con la información registrada.
3. Cierra el diálogo haciendo clic en **Cerrar** o **Entendido**.

# [formulario3.py](https://github.com/user-attachments/files/25465204/formulario3.py)
