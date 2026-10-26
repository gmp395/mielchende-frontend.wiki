# Guía del panel de administración

Esta guía explica cómo gestionar la web en el día a día: atender las solicitudes de los clientes, mantener el catálogo, publicar noticias en Actualidad y leer los mensajes de contacto.

## Acceso

1. Pulsa **Acceder** en la cabecera e inicia sesión con la cuenta de administrador.
2. Entra en el **Panel de administración**. Tiene cuatro pestañas: **Solicitudes**, **Productos**, **Contenidos** y **Mensajes**.

El panel solo está disponible para la cuenta de administrador. Si un cliente intenta entrar, la web lo devuelve al inicio, y el servidor rechaza igualmente cualquier acción que no le corresponda.

## Solicitudes

La web no es una tienda online: los clientes **solicitan** productos y el apicultor gestiona cada solicitud a mano.

### El ciclo de una solicitud

| Estado | Qué significa | Qué hace el apicultor |
|---|---|---|
| **Recibido** | El cliente acaba de enviarla | Revisar la solicitud y escribir al cliente por email con el importe y los datos para el pago |
| **Confirmado** | Aceptada y en preparación | Preparar el pedido y enviarlo cuando el cliente haya pagado |
| **Enviado** | El pedido ya ha salido | Nada más: la solicitud queda en el historial |

El cliente ve el estado de sus solicitudes en **Mis solicitudes**, con una explicación de cada paso.

### Cómo se gestiona

- Arriba aparece el número de **solicitudes por revisar**, es decir, las que siguen en Recibido.
- Los **filtros** (Recibido, Confirmado, Enviado y Todas) muestran cuántas solicitudes hay en cada estado.
- Cada solicitud muestra el **nombre, el email y el teléfono** del cliente, los productos con sus cantidades y los comentarios.
- Para cambiar el estado, usa los botones de la parte inferior de cada solicitud:
  - **Confirmado →** o **Enviado →** para avanzar un paso.
  - **← Recibido** o **← Confirmado** para retroceder un paso, por si hubo un error.

Las solicitudes **nunca se borran**: así se conserva el historial completo de cada cosecha.

## Productos

### Crear o editar un producto

Pulsa **Nuevo producto**, o **Editar** en un producto existente, y rellena el formulario:

| Campo | Indicaciones |
|---|---|
| Nombre | Por ejemplo, *Miel de castaño* |
| Categoría | Mieles, Productos de la colmena o Para el apicultor |
| Formato | Por ejemplo, *500 g* o *1 kg*. Cada formato es un producto distinto |
| Precio (opcional) | Se puede escribir con coma o con punto. Si se deja vacío, la web muestra **«Consultar precio»**, útil para reinas y enjambres |
| Descripción | El texto de la ficha del producto |
| URL de la imagen (opcional) | La dirección de la foto. Si se deja vacía, se muestra una imagen por defecto con el logotipo |
| Información de temporada (opcional) | Por ejemplo, *Cosecha de verano 2026* |
| Disponibilidad | Disponible, Próximamente o Agotado |

### Disponibilidad

Como solo hay **una cosecha al año**, la web no lleva un stock numérico. Cada producto tiene una disponibilidad, que se cambia directamente desde el desplegable de la lista, sin entrar en el formulario:

| Disponibilidad | En la web |
|---|---|
| **Disponible** | Se puede solicitar |
| **Próximamente** | Se ve en el catálogo, pero todavía no se puede solicitar. Por ejemplo, antes de la cosecha o de la temporada de cría |
| **Agotado** | Se ve en el catálogo como agotado hasta la próxima cosecha |

### Borrar un producto

El botón **Borrar** pide confirmación, porque no se puede deshacer. Si el producto aparece en alguna solicitud, la web **no permite borrarlo**, para no romper el historial. En ese caso, lo adecuado es marcarlo como **Agotado**.

## Contenidos (Actualidad)

En **Contenidos** se escriben las noticias de la página **Actualidad**: ferias, avisos, novedades de la temporada...

### Escribir un artículo

1. Pulsa **Nuevo artículo**.
2. Rellena el **título**, el **resumen**, que es la entradilla breve que aparece antes del texto, y el **texto** completo.
3. Si quieres, añade la **URL de una imagen**. Si se deja vacía, el artículo se muestra sin imagen.
4. Pulsa **Guardar borrador**.

**Formato del texto:**
- Deja **una línea en blanco** entre párrafos para separarlos.
- Escribe `**así**`, entre dos asteriscos a cada lado, para poner un texto en **negrita**.

### Publicar y despublicar

Todo artículo nace como **Borrador** y solo es visible en el panel. Para que aparezca en Actualidad, pulsa **Publicar**.

Para retirarlo de la web, pulsa **Despublicar**: vuelve a ser un borrador y deja de verse, pero **no se pierde**. Por eso no existe la opción de borrar artículos.

### Cómo se ve en la web

Actualidad se lee como un periódico: el artículo seleccionado aparece en grande y el resto, en una columna lateral (debajo, en el móvil). Cada artículo tiene su propio enlace, así que se puede compartir una noticia concreta.

## Mensajes

En **Mensajes** llegan los mensajes que los visitantes envían desde el formulario de **Contacto**. La web no publica ningún correo electrónico, para que no se recoja y se use para enviar spam, así que el formulario es el canal de contacto de la web, junto con las redes sociales.

- Los mensajes aparecen del más reciente al más antiguo, con el nombre de quien escribe, la fecha y el texto.
- Para contestar, pulsa **Responder a ...**: se abre tu programa de correo con la dirección de esa persona.
- El formulario está protegido con un **captcha**, que frena los mensajes enviados por bots.

Por ahora los mensajes son de **solo lectura**: no se pueden marcar como leídos ni borrar. Está previsto como mejora futura.

---

[← Volver al inicio](Home) · [Proceso de desarrollo →](Proceso-de-desarrollo)