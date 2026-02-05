### 1. Introducción
Esta guía explica cómo se despliega la aplicación PedidosApp en dos plataformas:

Android

Web mediante Vercel

El objetivo es que cualquier usuario pueda reproducir el proceso sin necesidad de conocimientos avanzados.
No se ejecutan los pasos por ti: se explica cómo se hace y por qué se hace.

### 2. Despliegue en Android
El despliegue en Android consiste en preparar el entorno, compilar la aplicación y generar un archivo instalable (APK).
A continuación se explica cada parte del proceso.

> 2.1 Preparación del entorno
Para poder desplegar la aplicación en Android es necesario tener instalado:

Flutter SDK  
Permite compilar la aplicación para diferentes plataformas.

Android Studio  
Incluye el Android SDK, las herramientas de compilación y la posibilidad de crear emuladores.

Un dispositivo físico o un emulador  
El dispositivo debe tener activada la Depuración USB si es físico.

El objetivo de esta fase es que Flutter pueda detectar un dispositivo donde ejecutar la app.

> 2.2 Comprobación de dispositivos disponibles
Una vez configurado el entorno, se debe comprobar que Flutter reconoce el dispositivo o emulador.
Esto se hace mediante un comando que lista los dispositivos conectados.

Si aparece al menos uno, significa que el entorno está listo para compilar y ejecutar la aplicación.

> 2.3 Ejecución de la aplicación en Android
Para probar la aplicación en un dispositivo Android, Flutter compila el proyecto y lo envía al dispositivo seleccionado.
Este proceso permite comprobar que la aplicación funciona correctamente antes de generar el archivo final.

Es importante realizar esta prueba para detectar errores antes del despliegue definitivo.

> 2.4 Generación del archivo APK
El APK es el archivo instalable estándar de Android.
Flutter permite generar un APK optimizado para distribución.

Una vez generado, el archivo se encuentra dentro de la carpeta de compilación del proyecto.
Este archivo puede copiarse a cualquier dispositivo Android e instalarse manualmente.

> 2.5 Instalación del APK en un dispositivo
Para instalar el APK, basta con transferirlo al móvil (por USB, correo o nube) y abrirlo.
El dispositivo puede pedir permiso para instalar aplicaciones externas, lo cual es normal.

Con esto, la aplicación queda instalada y lista para usar.

### 3. Despliegue en Web mediante Vercel
Vercel es una plataforma que permite publicar aplicaciones web de forma rápida y gratuita.
Flutter puede compilar la aplicación en formato web, y Vercel se encarga de alojarla.

> 3.1 Activación del soporte Web en Flutter
Antes de generar la versión web, Flutter debe tener habilitado el soporte para esta plataforma.
Esto solo se hace una vez y permite compilar el proyecto como una aplicación web.

> 3.2 Generación de la versión Web
Flutter transforma el proyecto en una carpeta llamada build/web, que contiene:

HTML

CSS

JavaScript

Recursos estáticos

Esta carpeta representa la aplicación web completa y es la que se sube a Vercel.

> 3.3 Creación del proyecto en Vercel
Para desplegar la aplicación en Vercel se siguen estos pasos:

Acceder a la web de Vercel.

Iniciar sesión con GitHub.

Crear un nuevo proyecto.

Seleccionar el repositorio donde está el proyecto Flutter.

Indicar que la carpeta de salida es build/web.

Vercel detecta automáticamente que se trata de una aplicación web estática y la despliega.

> 3.4 Publicación automática
Una vez configurado el proyecto, Vercel:

Compila la aplicación

La sube a sus servidores

Genera una URL pública

Permite actualizaciones automáticas cada vez que se sube código a GitHub

Esto facilita mantener la aplicación siempre actualizada sin repetir el proceso manualmente.

> 3.5 Resultado final
Tras el despliegue, Vercel proporciona una dirección web del estilo:

https://nombre-proyecto.vercel.app

Cualquier usuario puede acceder a la aplicación desde un navegador sin necesidad de instalar nada.

### 4. Conclusión
Esta guía explica de forma clara y detallada cómo se despliega PedidosApp en Android y en Web mediante Vercel, describiendo cada paso y su propósito.
El objetivo es que cualquier persona pueda reproducir el proceso siguiendo las explicaciones.


