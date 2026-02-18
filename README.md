
# AWP-10: PWA Technical Documentation

## 1. Web App Manifest (`manifest.json`)
El `manifest.json` es un archivo de configuración que transforma un sitio web en una aplicación instalable, definiendo cómo se comporta la PWA cuando se instala en el dispositivo del usuario.

- **`theme_color`**: Define el color de la barra de herramientas del navegador y de la barra de estado del sistema operativo cuando la aplicación está abierta. Mejora la integración visual con el sistema.
- **`background_color`**: Establece el color de fondo de la pantalla de inicio (splash screen) que se muestra mientras la aplicación se carga desde el almacenamiento. Garantiza una transición suave antes de que se renderice el CSS.
- **`display`**: Controla el modo de visualización de la aplicación.
  - **`standalone`**: La aplicación se abre en su propia ventana, ocultando los elementos de la interfaz del navegador (barra de direcciones, botones de navegación), pareciendo una app nativa.
  - **`browser`**: La aplicación se abre como una pestaña normal del navegador.
- **`icons`**: Es un array de objetos que define los iconos de la aplicación en diferentes tamaños y propósitos (pantalla de inicio, barra de tareas, splash screen). Es crucial proporcionar múltiples resoluciones (ej. 192x192, 512x512) para asegurar que el icono se vea nítido en cualquier dispositivo (Android, iOS, Desktop).

## 2. Service Workers
Los Service Workers son scripts que el navegador ejecuta en segundo plano, separados de la página web, permitiendo características que no necesitan una página web o interacción del usuario.

### Ciclo de Vida
1.  **Registro**: El navegador descarga el archivo del Service Worker y lo registra para el alcance (scope) definido.
2.  **Instalación (Installation)**: Se dispara el evento `install`. Es el momento ideal para pre-cachear recursos estáticos esenciales (app shell) usando la Cache API. Si la instalación falla, el Service Worker se descarta.
3.  **Activación (Activation)**: Se dispara el evento `activate` una vez que el Service Worker se ha instalado y toma el control. Es el momento para limpiar cachés antiguas y gestionar versiones previas.
4.  **Fetching**: Una vez activo, el Service Worker intercepta todas las peticiones de red (evento `fetch`) que hace la aplicación, actuando como un **proxy de red** del lado del cliente.

### Proxy de Red
El Service Worker actúa como un intermediario programable entre la aplicación web y la red (o la caché). Puede interceptar peticiones HTTP y decidir programáticamente si responder con un recurso de la caché, ir a la red, o generar una respuesta personalizada. Esto es la base para el soporte Offline.

## 3. Estrategias de Almacenamiento (Caching)
El Service Worker puede implementar diferentes estrategias para gestionar cómo se sirven y actualizan los recursos.

- **Stale-While-Revalidate**:
  - **Funcionamiento**: Sirve el recurso desde la caché inmediatamente (rápido) y, en paralelo, hace una petición a la red para actualizar la caché con la versión más reciente para la próxima vez.
  - **Uso ideal**: Recursos que cambian frecuentemente pero donde la inmediatez es prioritaria (ej. avatares de usuario, feeds de noticias no críticos).

- **Cache First (Cache falling back to Network)**:
  - **Funcionamiento**: Busca el recurso en la caché primero. Si existe, lo devuelve y evita la red. Si no existe, va a la red y luego lo guarda en caché.
  - **Uso ideal**: Recursos estáticos que rara vez cambian (imágenes, fuentes, scripts core, CSS). Máxima performance y ahorro de datos.

- **Network First (Network falling back to Cache)**:
  - **Funcionamiento**: Intenta obtener el recurso de la red primero. Si la petición es exitosa, devuelve el recurso y actualiza la caché. Si la red falla (offline), devuelve la versión en caché.
  - **Uso ideal**: Datos críticos que deben estar actualizados (ej. saldo de cuenta, precios en tiempo real, artículos recientes).

## 4. Seguridad y TLS
### Requisito de HTTPS
Los Service Workers son extremadamente poderosos; pueden interceptar conexiones, modificar respuestas y filtrar datos. Para evitar ataques **Man-in-the-Middle (MitM)**, los navegadores solo permiten registrar Service Workers en orígenes seguros servidos a través de **HTTPS** (o `localhost` para desarrollo).
- **HTTPS garantiza**:
  - **Autenticación**: El sitio es quien dice ser.
  - **Integridad**: Los datos no han sido modificados en tránsito.
  - **Encriptación**: Nadie puede leer los datos intercambiados.

### Impacto en el "Install Prompt"
Para que el navegador muestre automáticamente el **Banner de Instalación (Install Prompt)** o habilite la opción de instalar en la barra de direcciones, la PWA debe cumplir ciertos criterios de calidad y seguridad, siendo **HTTPS con un certificado válido y confiable** uno de los requisitos más estrictos e innegociables. Sin HTTPS, la PWA no se considera segura y no será instalable.