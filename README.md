# Lenguajes de marcas · interfaces que leen XML

![HTML · CSS · JavaScript · XML · XSLT](docs/images/tecnologias.svg)

El recorrido va de documentos estáticos a páginas que consultan archivos de datos. El ejemplo más completo carga las categorías desde HTML y genera una tabla filtrada a partir de un catálogo XML.

<p align="center">
<img src="docs/images/catalogo.png" alt="Resultado de bebidas" width="68%"> <img src="docs/images/formulario.png" alt="Campos creados desde XML" width="28%">
</p>

_Capturas de Chrome sobre HTTP local. El selector usa la categoría bebidas y el formulario se muestra a 390 píxeles de ancho._

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Navegación visual](Practica%20Imagenes/index.html) | Los mapas de imagen dividen una ilustración en zonas con enlaces. Algunas direcciones conservan el servidor local del ejercicio original. |
| [Carga bajo demanda](XML%20%2B%20JavaScript/5.html) | Una primera petición inserta `categorias.html`. Cuando cambia el selector, `filtrar` lee `5.xml` y recorre las referencias para presentar las filas de la categoría elegida. |
| [Formulario](XML%20%2B%20JavaScript/6.html) | Cada elemento `item` de `6.xml` aporta una etiqueta y el script agrega un campo de texto. La estructura de la vista cambia según los datos. |
| [Transformación](XML-RafaOsunaVentura) | Tres parejas XML y XSL separan los datos de las reglas de presentación. `XML2` incluye dos esquemas XSD para estudiar la estructura permitida. |

**Material complementario** · [XML2](XML2)

## Flujo de trabajo

```mermaid
flowchart LR
    A["Selector HTML"] --> B["XMLHttpRequest"]
    B --> C["Filtro por categoría"]
    C --> D["Tabla en el DOM"]
```

## Preparación y ejecución

Desde la raíz, ejecuta `python -m http.server 8000 --bind 127.0.0.1`. En el navegador entra en localhost por el puerto 8000 y abre `XML + JavaScript/5.html`. Servir la carpeta por HTTP mantiene el origen común de las peticiones.

### Ejemplo de uso

Al seleccionar bebidas apareció una fila con referencia 1235. Al cambiar a quesos quedó solo el encabezado. La ficha de queso de cabra figura en `embutidos` dentro de `5.xml`. El filtro reproduce literalmente la categoría del documento.

### Transformaciones XSLT y validación de esquemas

La transformación del [catálogo de piezas](XML-RafaOsunaVentura/ejercicio2.xml) con su [hoja XSLT](XML-RafaOsunaVentura/ejercicio2.xsl) generó cinco filas de productos y una cabecera. La expresión `position() mod 2` alterna los colores. La última columna utiliza la ruta de imagen de cada pieza.

<p align="center"><img src="docs/images/piezas.png" width="48%" alt="Catálogo HTML con cinco herramientas y filas alternas"></p>

_Tabla capturada en Chrome tras aplicar la hoja de estilo con lxml. Se cargaron las cinco imágenes locales. Las otras dos transformaciones generaron tablas de cuatro y seis filas, incluida la cabecera._

En `XML2`, las referencias de los XML apuntan a rutas absolutas del equipo original. Se asoció cada instancia a su XSD local por nombre. Los dos originales validaron. Para probar los límites se cambió un único campo cada vez en memoria.

| Campo | Valores aceptados | Valores rechazados |
|---|---|---|
| Edad | 0 y 135 | −1 y 136 |
| Código postal | `12345` | `1234` |
| Matrícula | `123ABC` | `1234ABC` |
| Color | negro | rojo |
| Vendido | si, no | tal vez |

## Verificación y límites

Chrome mostró el selector, el formulario y los mapas. Se comprobaron dos filtros en escritorio y móvil, tres transformaciones XSLT, dos instancias válidas y trece variantes de datos contra sus esquemas.

**Próximo paso.** Revisar las rutas absolutas y la referencia a resuelto6.xml de 7.html. Añadir una cabecera a la columna de imágenes del catálogo.

---

Rafael Osuna Ventura · [Licencia](LICENSE)
