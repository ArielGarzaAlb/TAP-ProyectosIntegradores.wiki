# 🖥️ ARCTIC1207 - TECHSTORE.MX


## 📋 Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Diagrama de Clases](#1-diagrama-de-clases)
- [Herencia y Componentes](#2-herencia-y-componentes)
- [Gestión de Recursos (Assets)](#3-gestión-de-recursos-assets)
- [Estructura de Datos](#4-estructura-de-datos)
- [Requisitos y Ejecución](#requisitos-y-ejecución)
- [Capturas de Pantalla](#capturas-de-pantalla)

---

## Descripción General

**ARCTIC1207 - TECHSTORE.MX** es una aplicación de escritorio que muestra un catálogo de productos de tecnología en una interfaz gráfica tipo tienda en línea. Utiliza un componente reutilizable (`ProductCard`) para renderizar tarjetas de producto de forma dinámica a partir de una estructura de datos centralizada.

**Tecnologías utilizadas:**

| Tecnología | Versión recomendada | Rol |
|---|---|---|
| Python | 3.10+ | Lenguaje principal |
| Flet | 0.21+ | Framework de UI multiplataforma |

---

## 1. Diagrama de Clases

El siguiente diagrama representa la arquitectura de clases de la aplicación, incluyendo la herencia de Flet y las relaciones entre componentes.

```mermaid
classDiagram
    direction TB

    class `ft.Container` {
        <<Flet Framework>>
        +bgcolor
        +width
        +border
        +border_radius
        +shadow
        +padding
        +content
    }

    class `ft.Page` {
        <<Flet Framework>>
        +title
        +bgcolor
        +padding
        +window
        +add(control)
        +update()
    }

    class ProductCard {
        +name: str
        +description: str
        +price: int
        +image_path: str
        +__init__(name, description, price, image_path)
    }

    class App {
        -page: ft.Page
        -carritoText: ft.Text
        -storeTitleContainer: ft.Container
        -productsGridView: ft.GridView
        -mainContainer: ft.Container
        +__init__(page: ft.Page)
        +build()
    }

    class `products[]` {
        <<Lista de Diccionarios>>
        +id: int
        +name: str
        +description: str
        +price: int
        +image_path: str
    }

    `ft.Container` <|-- ProductCard : hereda
    `ft.Page` <.. App : usa (inyección de dependencia)
    `products[]` <.. App : itera para instanciar ProductCards
    ProductCard <.. App : instancia N tarjetas
    App ..> agregarCarritoBtn : referencia función global
```

> **Nota sobre el flujo:** La función `main(page)` actúa como punto de entrada; Flet la invoca automáticamente y le inyecta la instancia de `ft.Page`. Desde ahí, `App` toma el control total de la interfaz.

---

## 2. Herencia y Componentes

### Clase base utilizada: `ft.Container`

`ProductCard` extiende directamente **`ft.Container`**, que es el componente de contenedor más versátil de Flet. Funciona como una caja rectangular configurable que puede contener cualquier otro control.

```python
class ProductCard(ft.Container):
    def __init__(self, name, description, price, image_path):
        super().__init__()   # ← Inicializa el Container base
        # Propiedades visuales del contenedor
        self.bgcolor = ft.Colors.WHITE_70
        self.width = 250
        self.border_radius = 15
        # ...
        # El contenido se construye internamente
        self.content = ft.Column(controls=[...])
```


### Paso de datos mediante el constructor

Los datos se inyectan en el momento de instanciación a través de parámetros posicionales del `__init__`. Esto garantiza que cada `ProductCard` sea **inmutable en su presentación** y **totalmente independiente**:

```python
# En App.__init__: se itera la lista de productos y se crea una tarjeta por cada uno
for p in products:
    self.productsGridView.controls.append(
        ProductCard(
            name=p["name"],           # str → ft.Text
            description=p["description"], # str → ft.Text
            price=p["price"],         # int → ft.Text con formato "$"
            image_path=p["image_path"]  # str → ft.Image src
        )
    )
```

Cada parámetro se mapea directamente a un control visual dentro del `ft.Column` del contenido:

| Parámetro | Tipo | Control Flet destino |
|---|---|---|
| `name` | `str` | `ft.Text` (bold, size 35) |
| `description` | `str` | `ft.Text` (weight W_600, size 20) |
| `price` | `int` | `ft.Text` formateado como `f"${price}"` en verde |
| `image_path` | `str` | `ft.Image(src=image_path)` |

---

## 3. Gestión de Recursos (Assets)

Flet necesita saber dónde buscar los archivos estáticos (imágenes, fuentes, etc.) que no forman parte del código Python. Esto se configura en el **punto de entrada** de la aplicación.

### Paso a paso

**Paso 1 — Crear el directorio `assets/`**

La carpeta debe estar en el mismo nivel que `main.py`:

```
TECHSTORE-PROJECT/
├── main.py
└── assets/
    ├── rx6600.png
    ├── 9800x3d.png
    ├── x870ehero.png
    ├── view380.png
    ├── xpgpylon.png
    ├── xpglancer.png
    ├── loga10.png
    ├── msimag.png
    └── corsairharpoon.png
```

**Paso 2 — Registrar el directorio en `ft.run()`**

El parámetro `assets_dir` le indica a Flet la ruta relativa del directorio de recursos:

```python
# main.py — línea clave
ft.run(main, assets_dir="assets")
#                        ↑
#          Nombre de la carpeta relativa a main.py
```

**Paso 3 — Referenciar imágenes por nombre relativo**

Una vez registrado `assets_dir`, los controles `ft.Image` solo necesitan el nombre del archivo (sin path absoluto):

```python
# En la lista de productos:
{"image_path": "rx6600.png"}   # ✅ Correcto — Flet resuelve la ruta automáticamente

# En ProductCard:
ft.Image(src=image_path, ...)  # src="rx6600.png" → busca en /assets/rx6600.png
```

> ⚠️ **Importante:** Si se omite `assets_dir` en `ft.run()`, las imágenes no cargarán y el control mostrará el área vacía. El parámetro es obligatorio para recursos locales.

---

## 4. Estructura de Datos

### Modelo actual: Lista de Diccionarios

Los productos se representan como una **lista de diccionarios** en Python, definida globalmente al inicio del módulo:

```python
products = [
    {
        "id": 1,
        "name": "Tarjeta Grafica RX6600",
        "description": "8GB DDR6",
        "price": 6767,
        "image_path": "rx6600.png"
    },
    # ... 8 productos más
]
```

### Campos del modelo

| Campo | Tipo | Descripción | Uso en UI |
|---|---|---|---|
| `id` | `int` | Identificador único del producto | Futuro: clave primaria para API |
| `name` | `str` | Nombre comercial del producto | Título de la `ProductCard` |
| `description` | `str` | Especificaciones técnicas | Subtítulo de la `ProductCard` |
| `price` | `int` | Precio en MXN (sin decimales) | Texto de precio formateado |
| `image_path` | `str` | Nombre del archivo en `/assets` | `src` del `ft.Image` |

### Escalabilidad hacia una API REST (Unidad 4)

La estructura actual está deliberadamente diseñada para ser compatible con una respuesta JSON de una API. El esquema de cada diccionario es análogo a un objeto JSON estándar, lo que hace que la migración sea trivial:

```python
# ── Implementación actual (datos locales) ──────────────────────────
products = [{"id": 1, "name": "RX6600", "price": 6767, ...}]

# ── Implementación futura con API REST (Unidad 4) ──────────────────
import requests

response = requests.get("https://api.techstore.mx/v1/products")
products = response.json()   # ← Mismo esquema, misma variable, mismo UI
```

La capa de presentación (`ProductCard`, `App`) **no requiere modificaciones** gracias a que:

1. La iteración `for p in products` es agnóstica al origen de los datos.
2. El acceso por clave (`p["name"]`, `p["price"]`) es idéntico tanto para diccionarios locales como para objetos deserializados de JSON.
3. El campo `id` ya está preparado para ser usado como identificador en llamadas a endpoints (`/products/{id}`).

---

## Requisitos y Ejecución

```bash
# 1. Instalar dependencia
pip install flet

# 2. Ejecutar la aplicación
python main.py
```

La ventana se abrirá maximizada mostrando el catálogo en una grilla de 4 columnas.

## Capturas De Pantalla
<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/a9185f2c-bb24-4862-945d-c7b2461ae2cd" />
<img width="1916" height="1032" alt="image" src="https://github.com/user-attachments/assets/d1bc02ba-76a7-4ddd-84fa-925b9a5c1cd7" />
<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/d919c4ac-4a89-4729-addb-7a5b3269fd1c" />

## Descargar:
[main.py](https://github.com/user-attachments/files/26001184/main.py)

```
import flet as ft

products = [
    {"id":1, "name":"Tarjeta Grafica RX6600", "description":"8GB DDR6", "price":6767, "image_path":"rx6600.png"},
    {"id":2, "name":"Ryzen 7 9800X3D", "description":"AM5, 4.70GHz, 8 Nucleos, 96MB Cache", "price":8949, "image_path":"9800x3d.png"},
    {"id":3, "name":"ASUS ROG CROSSHAIR X870E HERO", "description":"ATX, Socket AM5, AMD X870E, 192GB DDR5", "price":11639, "image_path":"x870ehero.png"},
    {"id":4, "name":"Thermaltake View 380 TG ARGB", "description":"Midi-Tower, ATX/Micro-ATX/Mini-ITX", "price":1919, "image_path":"view380.png"},
    {"id":5, "name":"XPG PYLON 80 PLUS Bronze ATX", "description":"24-pin ATX, 120mm, 650W", "price":919, "image_path":"xpgpylon.png"},
    {"id":6, "name":"RAM XPG Lancer Blade DDR5", "description":"6000MHz, 16GB, CL48, XMP/EXPO", "price":4209, "image_path":"xpglancer.png"},
    {"id":7, "name":"Audífonos Gamer A10 Gen 2", "description":"PS5, Alámbrico, 2 Metros, 3.5mm", "price":729, "image_path":"loga10.png"},
    {"id":8, "name":"Monitor Gamer MSI MAG 275UPD E14", "description":"LED 27'', 3840x2160 4K Ultra HD, 144Hz", "price":5269, "image_path":"msimag.png"},
    {"id":9, "name":"Mouse Gamer Corsair Óptico Harpoon RGB", "description":"Inalámbrico, Bluetooth+USB, 10.000DPI", "price":1049, "image_path":"corsairharpoon.png"},
]

enCarrito = 0
def agregarCarritoBtn(e):
    global enCarrito
    enCarrito += 1
    carritoText.value = f"En Carrito: {enCarrito}"
    carritoText.page.update()

class ProductCard(ft.Container):
    def __init__(self, name, description, price, image_path):
        super().__init__()

        self.bgcolor = ft.Colors.WHITE_70
        self.width = 250
        self.border = ft.Border.all(5, ft.Colors.GREY_50)
        self.border_radius = 15
        self.shadow = ft.BoxShadow(blur_radius=10, color=ft.Colors.GREY_100)
        self.padding = 5

        self.content = ft.Column(
            controls=[
                ft.Image(src=image_path, border_radius=15, width = 225, fit=ft.BoxFit.FIT_WIDTH),
                ft.Text(name, style=ft.TextStyle(size=35, weight=ft.FontWeight.BOLD), color=ft.Colors.BLACK_87),
                ft.Text(description, style=ft.TextStyle(size=20, weight=ft.FontWeight.W_600), color=ft.Colors.BLACK_54),
                ft.Text(f"${price}", style=ft.TextStyle(size=38, weight=ft.FontWeight.BOLD, color=ft.Colors.GREEN_900)),
                ft.Row(
                    controls=[
                        ft.Button(
                            content="Agregar", icon=ft.Icons.ADD_SHOPPING_CART,bgcolor=ft.Colors.ORANGE, color=ft.Colors.WHITE,
                            style=ft.ButtonStyle(icon_size=25, 
                                                 text_style=ft.TextStyle(size=25, weight=ft.FontWeight.BOLD)),
                            on_click=agregarCarritoBtn
                        ),
                        ft.Button(
                            content="Favorito", icon=ft.Icons.FAVORITE, bgcolor=ft.Colors.RED, color=ft.Colors.WHITE, 
                            style=ft.ButtonStyle(icon_size=25, 
                                                 text_style=ft.TextStyle(size=25, weight=ft.FontWeight.BOLD))
                        )
                    ],
                    alignment = ft.MainAxisAlignment.CENTER
                )
            ],
            alignment = ft.MainAxisAlignment.CENTER,
            horizontal_alignment=ft.CrossAxisAlignment.CENTER,
        )      

class App:
    def __init__(self, page: ft.Page):
        self.page = page
        self.page.title = "ARCTIC1207 - TECHSTORE.MX"
        self.page.bgcolor = ft.Colors.GREY_400
        self.page.padding = 40
        self.page.window.maximized = True
        
        global carritoText
        self.carritoText = ft.Text(value="En Carrito: 0",
                            bgcolor=ft.Colors.ORANGE, color=ft.Colors.WHITE, 
                            style=ft.TextStyle(size=25, weight=ft.FontWeight.BOLD), text_align=ft.TextAlign.END)
        carritoText = self.carritoText
        
        self.storeTitleContainer = ft.Container(
            content=ft.Column(
                controls=[
                    ft.Text(value="ARCTIC1207 - TECHSTORE.MX", style=ft.TextStyle(size=75, font_family="Rockwell Nova"), color=ft.Colors.BLACK, text_align=ft.TextAlign.CENTER),
                    carritoText
                ],
            ),
            bgcolor=ft.Colors.WHITE,
            border = ft.Border.all(5, ft.Colors.GREY_50),
            padding=10,
            border_radius=30,
            alignment=ft.Alignment.TOP_CENTER,
        )

        self.productsGridView = ft.GridView(
            runs_count=4,
            spacing=25,
            run_spacing=25,
            expand=1,

        )

        for p in products:
            self.productsGridView.controls.append(
                ProductCard(
                    name=p["name"],
                    description=p["description"],
                    price=p["price"],
                    image_path=p["image_path"]
                )
        )

        self.mainContainer = ft.Container(
            bgcolor=ft.Colors.GREY_500,
            padding=25,
            border_radius=30,
            expand=1,
            content=ft.Column(
                controls=[
                    self.storeTitleContainer,
                    ft.Divider(),
                    self.productsGridView,
                ]
            )
        )
        self.build()
        self.page.update()

    def build(self):
        self.page.add(
            self.mainContainer,
        )
        self.page.update()


def main(page: ft.Page):
    App(page)

ft.run(main, assets_dir="assets")
```



