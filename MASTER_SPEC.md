# Plano Maestro de Ingeniería y Operaciones: PlayStore AssetForge Studio

## 1. Visión General y Problema que Resuelve
PlayStore AssetForge Studio es una aplicación web autónoma de grado de producción empaquetada en un solo archivo, diseñada específicamente para creadores, desarrolladores independientes y estudios que necesitan preparar, generar con IA local/híbrida, redimensionar, recortar por proporción, comprimir al peso exacto y previsualizar todos los recursos gráficos obligatorios para la ficha oficial de Google Play Store sin arriesgarse a rechazos en Google Play Console.

El problema principal que resuelve es el tedioso y propenso a errores proceso de adaptar capturas de pantalla, iconos y gráficos destacados a las proporciones exactas, resoluciones estrictas y límites de KB/MB exigidos por Google, controlando la eliminación de canales alfa no deseados, automatizando la localización multilingüe (español e inglés) y ofreciendo un entorno visual realista antes de exportar.

## 2. Público Objetivo y Experiencia de Usuario (UI/UX y Móvil)
- **Público Objetivo**: Desarrolladores independientes, diseñadores y personas sin conocimientos avanzados de programación que publican aplicaciones en Google Play.
- **Diseño UI/UX**: Interfaz moderna basada en Tailwind CSS con selector de modo claro y oscuro, simulación visual en tiempo real de cómo lucirá la ficha en la tienda oficial de Google Play, controles deslizantes sencillos, previsualización de marcos de dispositivos y validaciones automáticas con alertas visuales (verde para apto, rojo para exceso de peso o proporción incorrecta).

## 3. Recorridos Principales Paso a Paso
1. **Selección de Presets Oficiales**: El usuario selecciona el formato objetivo requerido con validación estricta en tiempo real (Ícono 512x512 px, Gráfico Destacado 1024x500 px, Capturas de Teléfono vertical/horizontal, Tablet de 7/10 pulgadas y Banner Android TV).
2. **Generador y Editor Dual**: Carga rápida mediante arrastrar y soltar, subida de archivos o pegado desde portapapeles. El sistema incluye un motor gráfico procedural integrado y conectores para modelos de IA abiertos de Hugging Face, repositorios de GitHub y modelos chinos open-weight, complementados con ejecución local en el navegador (WebAssembly/Canvas) para garantizar estabilidad y disponibilidad permanente sin costes ocultos.
3. **Estudio ASO y Control de Peso**: Encuadre interactivo (Cover, Contain, Stretch), zoom, fondos difuminados o degradados, marcos realistas de dispositivos Android, textos promocionales ASO y cálculo en tiempo real de KB/MB con compresión automática a 1 clic.
4. **Exportación Multilingüe y Descarga ZIP**: Generación automática de variantes en español e inglés organizadas en carpetas oficiales (/es-419/ y /en-US/), empaquetadas en un archivo ZIP nativo y compatible con descarga universal en dispositivos móviles y de escritorio.

## 4. Arquitectura y Decisiones Técnicas en Lenguaje Claro
- **Frontend**: Aplicación web de archivo único (Single-File App) construida con HTML5, Tailwind CSS y JavaScript puro de alta velocidad.
- **Motor Gráfico y Procesamiento**: Procesamiento local 100% en el navegador utilizando Canvas API y WebAssembly para compresión de imágenes sin coste de servidor.
- **Arquitectura Híbrida de IA (Solución Zero-Vault)**: Para evitar caídas y costos sorpresa de APIs externas, los modelos de IA abiertos (Hugging Face, GitHub, ecosistemas open-weight) operan con topes y alternativas locales robustas en el dispositivo.

## 5. Datos, Cuentas, Pagos y Funcionamiento Offline
- **Datos y Cuentas**: No requiere registro obligatorio de usuarios; arquitectura basada en sesión local del navegador.
- **Pagos**: No aplica. Aplicación completamente gratuita y de código abierto.
- **Modo Offline**: Al ejecutarse localmente como PWA o archivo autónomo, permite realizar la edición, compresión y generación de recursos sin necesidad de conexión constante a internet.

## 6. Seguridad, Privacidad y Manejo de Errores
- **Seguridad**: Procesamiento íntegramente local de archivos de imagen sin exposición de material confidencial a servidores externos no autorizados.
- **Privacidad**: Cumplimiento normativo estricto al no almacenar imágenes ni datos de usuario en bases de datos externas.
- **Manejo de Errores**: Bloqueo preventivo de errores comunes en Google Play (exceso de tamaño en MB, transparencias no permitidas en gráficos destacados) con mensajes explicativos claros.

## 7. Inteligencia Artificial, Multimedia e Idiomas
- **Inteligencia Artificial**: Soporte para modelos de Hugging Face, repositorios de GitHub y modelos open-weight chinos operando bajo límites seguros y respaldados por generación procedural local.
- **Multimedia**: Manipulación avanzada de PNG, JPEG y WEBP, compresión inteligente, control de canal alfa y renderizado de maquetas.
- **Idiomas**: Localización automática multilingüe para generar recursos en español e inglés de forma simultánea.

## 8. Despliegue, Tiendas, Costos Estimados y Límites
- **Despliegue**: Alojamiento estático ultraligero en la nube con HTTPS o ejecución local directa en el navegador.
- **Tiendas de Apps**: Herramienta especializada en garantizar el cumplimiento estricto de las directrices de Google Play Console.
- **Costos**: Operación 100% sostenible sin costes de infraestructura en servidores backend.

## 9. Unidades Constructoras ZERCAM Participantes
Participan las unidades: 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 14, 15, 17, 18, 20, 21, 22, 24 y 25.

## 10. Criterios de Éxito antes de Construir
- Verificación de los presets oficiales y dimensiones exactas de Google Play Store.
- Comprobación del motor de compresión en tiempo real y el interruptor anti-rechazo de canal alfa.
- Validación de la exportación en ZIP con carpetas multilingües estructuradas.
- Obtención del veredicto `GO` por parte de la Cámara Aislada Zero-Vault.