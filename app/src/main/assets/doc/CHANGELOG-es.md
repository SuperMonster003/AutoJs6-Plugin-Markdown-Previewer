# Historial de versiones

## v1.2.9

###### 2026/12/03

* `Corrección` Cuando la apariencia del complemento no coincidía con la del sistema (por ejemplo, un sistema claro con el complemento siguiendo un AutoJs6 oscuro), la pantalla de inicio de un arranque en frío se mostraba primero con el modo del sistema y luego saltaba a la apariencia del complemento. Ahora el complemento comunica su apariencia al sistema, así que en Android 12 y posteriores, desde el segundo inicio después de instalarlo, la pantalla de inicio la usa desde el principio (en Android 11 y anteriores la pantalla de inicio sigue al sistema)

## v1.2.8

###### 2026/11/20

* `Mejora` El historial de versiones es ahora una página propia en lugar de un diálogo con el texto sin formato, y se expande o contrae por versión: una versión contraída muestra su fecha y el número de entradas por categoría, una expandida nombra cada categoría una sola vez; todas las versiones se pueden expandir o contraer a la vez, la más reciente se abre expandida y el subtítulo muestra el nombre del plugin
* `Mejora` Se reescribieron las instrucciones del Centro de plugins en cuatro partes: primeros pasos, funciones principales, requisitos y preguntas frecuentes
* `Dependencia` Se añadió Jetpack Compose BOM 2026.09.00 (página Historial de versiones)
* `Dependencia` Se actualizaron los plugins de compilación compartidos versión 1.9.0 -> 1.9.1

## v1.2.7

###### 2026/11/18

* `Mejora` Icono del plugin rediseñado como una figura de un solo color sobre fondo transparente, bien visible en los temas claro y oscuro

## v1.2.6

###### 2026/11/08

* `Mejora` En la interfaz en inglés, la acción del menú de archivos se llama ahora "Preview Markdown" en lugar de repetir el nombre del menú de primer nivel "Markdown Previewer"

## v1.2.5

###### 2026/11/07

* `Mejora` En el menú de archivos de AutoJs6 6.8.1 y posteriores, "Vista previa de Markdown" está en el menú de primer nivel "Markdown Previewer" (sin cambios en versiones anteriores de AutoJs6)

## v1.2.4

###### 2026/11/04

* `Mejora` Los iconos de información de la aplicación de Android comparten las imágenes y los fondos claros y oscuros de Icon Studio, conservando las imágenes transparentes del centro de plugins y las opciones del lanzador

## v1.2.3

###### 2026/09/19

* `Corrección` Los colores de las barras de estado y navegación se adaptan al fondo de la página en cuanto se muestra, sin esperar a que terminen de cargar las imágenes y otros recursos
* `Corrección` Advertencias de lectura de SDK XML v4 con AGP 9.1 y comprobaciones de alineación nativa de APK activadas por error al ensamblar pruebas unitarias JVM, mediante los plugins de compilación compartidos 1.8.3

## v1.2.2

###### 2026/09/16

* `Mejora` Tras compileSdk, targetSdk sube a 37 (Android 17); el comportamiento del plugin no depende del nuevo objetivo

## v1.2.1

###### 2026/09/15

* `Mejora` compileSdk sube a 37 (Android 17); targetSdk se mantiene en 36 hasta verificar el comportamiento que depende del objetivo

## v1.2.0

###### 2026/09/13

* `Función` Historial de versiones local desde la interfaz con traducciones y alternativa en inglés
* `Corrección` Los recursos HTTPS usan direcciones DNS públicas verificadas y se comprueba cada redirección; se bloquea la red directa de WebView y solo se admiten GET y HEAD
* `Corrección` Conservar HTTP 206 y otros estados correctos al cargar recursos remotos
* `Mejora` Comprobación de la firma completa, los APK esperados y la documentación reproducible de cada versión
* `Dependencia` Añadir OkHttp 4.12.0 para la carga controlada de recursos HTTPS

## v1.1.0

###### 2026/09/11

* `Función` Se añadieron el esquema del documento, la búsqueda en la página, el zoom de texto persistente y el resaltado de sintaxis durante el renderizado sin habilitar JavaScript
* `Función` Se añadió la navegación segura a documentos Markdown relativos dentro del directorio autorizado por el host, con historial interno y manejo de anclas
* `Función` Se añadieron la impresión de Android / exportación a PDF y la visualización acotada de front matter YAML
* `Función` Se añadieron notas al pie definidas y en línea con enlaces de retorno bidireccionales saneados
* `Corrección` Corregidos el rechazo de protocolo del botón principal y los cierres de ajustes; sincronizados la apariencia de AutoJs6, las barras y los controles monocromos
* `Mejora` Se reforzó la validación de intents explorer-action v1, URI, rutas, enlaces, recursos, HTML y notas al pie, manteniendo el límite de solo lectura de un archivo
* `Mejora` Se añadieron una Roadmap verificable, 4 capturas reales con datos sintéticos y generación reproducible de README / CHANGELOG para 10 idiomas
* `Mejora` La verificación de compilación rechaza dependencias nativas accidentales y genera un informe JSON
* `Dependencia` Se migró CommonMark del fork heredado de Atlassian 0.9.0 a los módulos oficiales core y extensiones 0.30.0 de Maven Central, con core library desugaring para API 24

## v1.0.1

###### 2026/08/08

* `Corrección` Fallo al activar el complemento en el centro de plugins de AutoJs6 porque el servicio devolvía un enlace vacío (onNullBinding)
* `Mejora` Se simplificaron el nombre y la descripción del complemento y se unificó la redacción de la documentación de usuario en todos los idiomas

## v1.0.0

###### 2026/08/06

* `Función` Primera versión de Markdown Previewer: una acción de menú secundario `Vista previa de Markdown` para el gestor de archivos de AutoJs6 que renderiza un documento en modo de solo lectura
* `Función` Reconoce 10 extensiones (md / markdown / mdown / mkd / mkdn / mdwn / mdtext / mdtxt / rmd / qmd) junto con los tipos MIME `text/markdown` y `text/x-markdown`
* `Función` Renderiza tablas, listas de tareas, tachado, enlaces automáticos, anclas de encabezado e imágenes del documento
* `Función` Incluye los temas GitHub (Auto / claro / oscuro), Papel y Sepia, con importación de CSS personalizado, actualización manual y modo de pantalla completa
* `Función` Construye un entorno aislado de solo lectura con depuración por lista de permitidos, restricciones CSP, JavaScript y almacenamiento desactivados, filtrado de direcciones privadas y límites de entrada (Markdown 8 MiB, CSS 256 KiB)
* `Función` Registra el servicio del complemento mediante el protocolo `org.autojs.plugin.EXPLORER_ACTION` y accede al archivo seleccionado y a su directorio principal mediante URI de contenido temporales concedidos por el anfitrión
* `Función` Localiza la información del complemento, la interfaz, las instrucciones y la documentación en chino simplificado, chino tradicional (Hong Kong / Taiwán), inglés, francés, español, japonés, coreano, ruso y árabe
