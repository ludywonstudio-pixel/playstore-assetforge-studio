# PlayStore AssetForge Studio

## 1. Visión General y Problema que Resuelve
PlayStore AssetForge Studio evoluciona como una aplicación web autónoma de grado de producción optimizada para creadores, desarrolladores independientes y estudios que necesitan preparar, generar con IA local o procedural, redimensionar, recortar por proporción, co   mprimir al peso exacto y previsualizar todos los recursos gráficos obligatorios para la ficha oficial de Google Play Store sin arriesgarse a rechazos en Google Play Console.

El problema principal que resuelve es el proceso tedioso y propenso a errores de adaptar capturas de pantalla, iconos y gráficos destacados a las proporciones exactas, resoluciones estrictas y límites de KB/MB exigidos por Google. Con esta evolución, incorporamos un generador de imágenes mejorado, control estricto en tiempo real contra rechazos por canal alfa y automatización completa para la exportación multilingüe.

## 2. Público Objetivo y Experiencia de Usuario (UI/UX y Móvil)
- **Público Objetivo**: Desarrolladores independientes, diseñadores y personas sin conocimientos avanzados de programación que publican aplicaciones en Google Play y buscan herramientas rápidas y fiables.
- **Diseño UI/UX y Móvil**: Interfaz moderna basada en Tailwind CSS con selector de modo claro y oscuro, simulación visual interactiva en tiempo real de cómo lucirá la ficha en la tienda oficial de Google Play, controles deslizantes sencillos, previsualización de marcos de dispositivos móviles y alertas visuales instantáneas mejoradas (indicadores claros de color verde para apto y rojo con explicación exacta para exceso de peso o proporción incorrecta).

## 3. Recorridos Principales Paso a Paso
1. **Selección de Presets Oficiales y Ajuste Visual**: El usuario selecciona el formato objetivo requerido con validación estricta en tiempo real (Ícono 512x512 px, Gráfico Destacado 1024x500 px, Capturas de Teléfono vertical/horizontal, Tablet de 7/10 pulgadas y Banner Android TV).
2. **Generador y Editor Mejorado de Imágenes**: Carga rápida mediante arrastrar y soltar, subida de archivos o pegado desde portapapeles. El sistema incluye un motor gráfico procedural y de IA local mejorado para generar y adaptar fondos, maquetas y recursos gráficos sin latencia.
3. **Estudio ASO y Control de Peso en Tiempo Real**: Encuadre interactivo (Cover, Contain, Stretch), zoom, fondos difuminados o degradados, marcos realistas de dispositivos Android, textos promocionales ASO y cálculo instantáneo de KB/MB con compresión automática optimizada a un clic.
4. **Exportación Multilingüe y Envío a GitHub**: Generación automática de variantes organizadas en carpetas oficiales multilingües (/es-419/ y /en-US/), empaquetadas en un archivo ZIP nativo y preparación automática del repositorio para sincronización directa con GitHub.

## 4. Arquitectura y Decisiones Técnicas en Lenguaje Claro

- **Frontend de Archivo Único y Alta Velocidad**: La aplicación opera como una solución autónoma basada en HTML5, Tailwind CSS y JavaScript moderno, permitiendo una carga instantánea en cualquier navegador web moderno sin dependencias pesadas de servidor.
- **Motor Gráfico Local (Canvas API y WebAssembly)**: Todo el procesamiento de imágenes, recorte por proporciones, redimensionamiento y compresión inteligente se ejecuta directamente en el dispositivo del usuario. Esto garantiza cero latencia, total independencia de servidores externos y máxima privacidad de los recursos gráficos.
- **Arquitectura Híbrida de IA**: El sistema integra generadores procedurales locales respaldados por conectores seguros a modelos abiertos (Hugging Face, GitHub y repositorios open-weight). Operan bajo límites estrictos de consumo y cuentan con respaldos locales para garantizar disponibilidad permanente sin costes ocultos.

## 5. Datos, Cuentas, Pagos y Funcionamiento Offline

- **Datos y Cuentas**: No requiere registro obligatorio de usuarios ni creación de cuentas en servidores externos. La persistencia de preferencias y sesiones se gestiona de forma local y segura mediante el almacenamiento interno del navegador (LocalStorage/IndexedDB).
- **Pagos y Monetización**: No aplica. La herramienta es completamente gratuita y de código abierto, diseñada para desarrolladores independientes sin pasarelas de pago ni suscripciones ocultas.
- **Funcionamiento Offline**: Al empaquetarse como una aplicación web progresiva (PWA) o archivo autónomo, permite realizar la edición completa, la validación de presets y la exportación de recursos gráficos sin necesidad de contar con una conexión constante a internet.

## 6. Seguridad, Privacidad y Manejo de Errores

- **Seguridad**: Procesamiento íntegramente local en el cliente, evitando la exposición de material gráfico confidencial o claves secretas en servidores externos no autorizados.
- **Privacidad**: Cumplimiento normativo estricto al no recopilar ni almacenar imágenes, metadatos o información personal de los usuarios en bases de datos externas.
- **Manejo de Errores y Control Anti-Rechazo**: Incorpora un sistema preventivo en tiempo real que detecta automáticamente infracciones comunes de Google Play (exceso de tamaño en MB, transparencias no permitidas en gráficos destacados y desajustes de resolución), mostrando alertas visuales claras con instrucciones exactas de corrección antes de exportar.

## 7. Inteligencia Artificial, Multimedia e Idiomas
- **Inteligencia Artificial**: Integración de generadores procedurales locales y conectores seguros hacia modelos abiertos (Hugging Face, GitHub y repositorios open-weight) operando bajo límites estrictos de consumo.
- **Multimedia**: Manipulación avanzada de PNG, JPEG y WEBP directamente en el navegador mediante Canvas API, control de canal alfa y renderizado de maquetas.
- **Idiomas**: Localización automática multilingüe para generar recursos en español e inglés organizados en carpetas oficiales (/es-419/ y /en-US/).

## 8. Despliegue, Tiendas, Costos Estimados y Límites
- **Despliegue**: Alojamiento estático ultraligero en la nube con HTTPS y sincronización directa con GitHub Actions para compilación automática.
- **Tiendas de Apps**: Herramienta especializada en garantizar el cumplimiento estricto de las directrices y formatos exigidos por Google Play Console.
- **Costos**: Operación 100% sostenible sin costes de infraestructura en servidores backend.

## 9. Unidades Constructoras ZERCAM Participantes
Participan activamente las unidades: 01 (Arquitectura), 02 (Open-Source), 03 (Modelos IA), 04 (UI), 05 (UX), 06 (Web), 07 (Móvil), 08 (Backend), 09 (Datos), 10 (APIs), 11 (Seguridad), 14 (Velocidad), 15 (Offline), 17 (Imagen y Video), 18 (Idiomas), 20 (Nube), 21 (Tech Asiática), 22 (Prompts), 24 (Privacidad) y 25 (Documentación).

## 10. Criterios de Éxito antes de Construir
- Verificación de los presets oficiales y dimensiones exactas de Google Play Store.
- Comprobación del motor de compresión en tiempo real y el interruptor anti-rechazo de canal alfa.
- Validación de la exportación en ZIP con carpetas multilingües estructuradas.
- Obtención del veredicto `GO` por parte de la Cámara Aislada Zero-Vault.