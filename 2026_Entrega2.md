# Entrega 1

# Grupo 1

### Features

- Observabilidad: logs unificados y métricas.
- Búsqueda más avanzada: filtrar por duración, y por "recetas que se puedan hacer con estos ingredientes".
- Manejo de secretos con doppler o similar.

# Grupo 2

### Features

- Poder usar la herramienta como biblioteca de python (import xxxxx, xxxx.process_images(...)).
- Poder definir un pipeline de transformaciones (primero tal transformación rando, luego tal otra, luego tal otra, etc).
- Listar al final las imágenes que fallaron.

# Grupo 3

### Features

- Pendiente de entrega 1: publicar la extensión.
- Poder elegir entre modos: auto (bot manda solo las palabras) o manual (usuario manda con enter).
- Que las palabras en el modo auto se envíen con esperas semi-random (en un rango) para que no sea obvio que es un bot.
- Que las palabras se tipeen con esperas random (en un rango) entre letras.
- Que se lleve registro de qué letras se usaron.
- Que no elija siempre las mismas en orden alfabético.

# Grupo 4

### Features

- Registro y autenticación de usuarios.
- Búsqueda con ElasticSearch o el motor de full text search de PostgreSQL (indexar una ciudad/zona de ejemplo).
- Búsqueda más abierta: en lugar de tildar un lugar, poder pedir cosas como "algún restaurante mexicano" y que la IA elija el lugar.

# Grupo 5

### Features

- Pendiente de entrega 1: categorizar noticias con LLM.
- Agrupar noticias que son la misma, usando un LLM.
- Mostrar imágenes de las noticias.
- Mostrar resumen de las noticias del día usando LLM.
- Poder entrar a una categoría y ver noticias de esa categoría en una UI más cómoda que las columnas.

# Grupo 6

### Features

- Registro y autenticación de usuarios.
- Poder elegir bancos como "tengo este banco" y como favoritos.
- En las listas de opciones de inversión, mostrar primeros los favoritos y propios, y que todas las listas estén ordenadas por retorno.
- Agregar bonos y billeteras virtuales.
- Guardar la data en PostgreSQL en vez de SQLite.

# Grupo 7

### Features

- Poder ver los resultados como lista, ordenable y filtrable, opcionalmente (como panel escondible o similar).
- Poder seleccionar un grupo de propiedades y generar una comparación, mostrando las características y además generando un texto con un LLM que las compare.
- Poder comentar en las publicaciones.

# Grupo 8

### Features

- Comentarios en las publicaciones.
- Puntuación con estrellitas.
- Validación de locales reales, que aparezcan diferentes visualmente, primeros en las búsquedas, y priorizados en el mapa.
- Botón de "cómo llegar" que utilizando alguna API de mapas, muestre la ruta desde la ubicación del usuario hasta el local.

# Grupo 9

### Features

- Reseñas de las farmacias que realizaron el pedido.
- Encriptar toda la data sensible (pedido, chat, archivos) con keys que dependan del usuario.
- El link que se envía a la farmacia, que permita entrar sin registrarse por primera vez, y que la próxima vez ya pida registrarse/loguearse.

# Grupo 10

### Features

- Agregar una UI.
- Poder forzar reindexación a mano.
- Poder filtrar resultados según tipo de archivo.
- Poder configurar aplicación a utilziar por default para grupos de extensiones de archivos (ej: "que los .py y .html se abran con VS Code", etc).

# Grupo 11

### Features

- Envío de notificaciones por mail.
- No guardar valores de períodos de tiempo donde el mercado está cerrado.
- Alertas y gráficos actuando/mostrando sobre valores intermedios que se piden en cada request, no solo el valor actual.
- Resumen de actividad de la semana analizado por IA (mira variaciones de precios y alertas generadas, y me saca conclusiones).
