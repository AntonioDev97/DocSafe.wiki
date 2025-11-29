# 1. Planteamiento

La gestión tradicional de documentos académicos presenta desafíos significativos en términos de seguridad y eficiencia. La necesidad principal del proyecto **DocSafe** es validar la autenticidad de boletas académicas de manera rápida, segura y confiable, mediante el uso de **códigos QR.**

Actualmente, existe un riesgo de falsificaciones y duplicados que compromete la confiabilidad de la información académica. DocSafe busca modernizar el proceso de gestión documental y garantizar que la información sea fidedigna y accesible para estudiantes, docentes y personal administrativo.


# 2. Objetivos

El sistema **DocSafe** persigue los siguientes **objetivos principales**:

* Generación Segura: Generar boletas académicas personalizadas en formato PDF, integrando un código QR único que contenga datos de identificación y validación.

* Diseño de Base de Datos: Diseñar y construir una base de datos segura para almacenar los registros de las boletas emitidas y su información asociada.

* Implementación de Validación: Implementar una aplicación web o móvil capaz de escanear códigos QR y verificar la autenticidad de las boletas.

* Gestión de Registros: Proveer una interfaz de administración para que el personal autorizado pueda gestionar boletas, generar QR y consultar historiales de validación.

* Reporte de Autenticidad: Generar automáticamente un Reporte de Validación que indique si la boleta es auténtica o inválida, junto con la fecha y hora de verificación.

* Control de Auditoría: Registrar historiales de validación para mantener un control y auditoría de las verificaciones realizadas (RNF-02).


# 3. Análisis de Factibilidad

El proyecto presenta una alta factibilidad técnica y operativa, aunque se encuentra sujeto a estrictas restricciones de factibilidad temporal y económica/tecnológica.

Tipo de Factibilidad | Restricción Clave | Origen
-- | -- | --
Económica/Tecnológica | El proyecto debe usar exclusivamente tecnologías Open Source o de licencia gratuita, evitando costos elevados en software o infraestructura. | RNF-03
Temporal | El desarrollo y entrega del proyecto está limitado al plazo establecido por la institución o docente. |  
Funcional/Operativa | El sistema debe funcionar únicamente con dispositivos que tengan conexión a internet. |  
Integración | Existe una restricción de acceso a la base de datos central (SIS), lo que requiere una carga de datos masiva/manual en lugar de una integración directa.

## 3.1. Supuestos (Condiciones Operativas)

Se asume que los usuarios (docentes, personal administrativo y alumnos) tendrán acceso a dispositivos con internet para usar la aplicación.

* Se da por hecho que los usuarios recibirán una capacitación mínima para usar la aplicación correctamente.

* Se asume que la base de datos se mantendrá actualizada y segura.

* Se utilizará una infraestructura con SSL/TLS para la encriptación de las comunicaciones.

# 4. Diagramas de caso de uso

Los actores principales del sistema son el Personal Administrativo y el Usuario (docentes, alumnos o tutor). El Sistema actúa como actor secundario.

## 4.2. Generación de Boletas con Código QR

* Actor Primario: `Personal Administrativo`.

* Incluye: `Buscar en base de datos`, `Gestionar boletas`, `Emitir boletas` y `Procesar petición`.

* Extiende: `Buscar información` en sistema de datos educativo (si se requiere importar data).

<img width="666" height="486" alt="image" src="https://github.com/user-attachments/assets/fa013c4c-923e-426c-b4ee-480730676a47" />


## 4.3. Validación de Boletas con Código QR

* Actor Primario: Usuario (Personal administrativo, Docentes, Alumnos, Tutor).

* Incluye: `Comparar Hash`, `Registrar verificación`, y `Consultar historial de verificación`.

<img width="647" height="460" alt="image" src="https://github.com/user-attachments/assets/da6ea662-ca9f-4f32-b6c6-ee7650b5de11" />

# 5. Diagramas de secuencia

## 5.1. Secuencia para la Generación de Boletas

<img width="610" height="515" alt="image" src="https://github.com/user-attachments/assets/67193631-795a-4632-b009-8e4c71a9eb2d" /><br>

Actor | Acción
-- | --
Personal Adm. | Inicia la emisión de la boleta mediante la interfaz de administración.
Sistema | Acepta la solicitud y busca los datos académicos requeridos en la base de datos.
Sistema | Genera el documento PDF de la boleta.
Sistema | Calcula un código Hash para verificar la integridad del documento.
Sistema | Genera el Código QR incrustando el Hash o un Token único.
Sistema | Guarda el Hash/Token y la información asociada en la Base de Datos.
Sistema | Notifica al Personal Administrativo de la finalización de la emisión.

## 5.2. Secuencia para la Validación de Boletas

<img width="622" height="421" alt="image" src="https://github.com/user-attachments/assets/c484d943-55c7-43fa-8fbf-f81d110598f8" /><br>

Actor | Acción
-- | --
Usuario | Escanea el Código QR en la boleta impresa o digital con su dispositivo.
Dispositivo/App | Decodifica el QR (obteniendo el Token/Hash) y abre el enlace de validación en el Portal Web.
Servicio de Autenticación | Recibe el Token/ID y busca los datos originales en la Base de Datos.
Servicio de Autenticación | Compara el Token/Hash escaneado con el registrado.
Sistema | Si coincide, registra la verificación exitosa y muestra los datos originales para comparación visual. Si no coincide, registra el intento fallido y muestra una alerta.

# 6. BPM (Business Process Model)

El modelo de procesos de negocio (BPMN) se centra en dos flujos principales: la emisión y la verificación.

## 6.1. Flujo de Generación de Boletas (Emisión)

<img width="850" height="159" alt="image" src="https://github.com/user-attachments/assets/339b3b58-54c1-46b7-b956-08b7f58ba569" />

1. Inicio y Solicitud: El proceso comienza con el evento de inicio ((start)) y el Personal Administrativo inicia la Solicitud de Emisión de la boleta.
2. Recopilación de Datos: El Sistema de Emisión toma la solicitud e inmediatamente ejecuta la tarea de Buscar y Recopilar Datos necesarios de la Base de Datos.
3. Seguridad y Hash: Una vez que el Sistema tiene los datos, ejecuta dos tareas críticas:<br>
• Calcular Hash e Integridad: Se aplica un algoritmo criptográfico (como SHA-256) a los datos oficiales de la boleta para crear una huella digital única.<br>
• Generar Código QR: Se codifica el hash calculado en un código QR legible.<br>
4. Persistencia: La tarea Guardar Datos y Hash en BD asegura que tanto los datos de la boleta como el hash de seguridad se almacenen en la Base de Datos. Esto es fundamental, ya que este hash es la referencia para cualquier validación futura.
5. Generación de Documento: El sistema compila toda la información para la tarea Generar Documento PDF con QR, que adjunta la imagen del código QR al archivo final.
6. Disponibilidad y Fin: El PDF es enviado a la Unidad de Impresión/Distribución para la tarea Imprimir/Digitalizar y Distribuir. El proceso culmina con el evento final ((Boleta Emitida/Lista)).


## 6.2 Flujo de Validación de Boletas

<img width="850" height="159" alt="image" src="https://github.com/AntonioDev97/DocSafe/blob/main/assets/diagrams/BPM/ValidarBoleta-DBPM.png?raw=true" />

1. Inicio: El Usuario Verificador inicia el proceso al Escanea Código QR.

2. Actividad: El Dispositivo ejecuta Abre Enlace de Validación en el Portal Web.

3. Actividad: El Servicio de Autenticación recibe el ID/Token y realiza la Buscar Hash y Datos Originales en BD.

4. Compuerta Exclusiva: ¿Hash Coincide?.

5. Ruta Sí: Registra Verificación Exitosa (Log) y Muestra Datos Originales.

6. Ruta No: Registra Intento Fallido y Muestra Alerta de Falsificación/Error.

7. Fin: El proceso de validación termina.


# 7. Análisis de tecnologías para desarrollo del Back End

A continuación se presenta el análisis de tecnologías consideradas para el desarrollo del backend del sistema DocSafe, concluyendo en la selección de Next.js como plataforma principal.

## 7.1. Justificación del Uso de Next.js como Backend
* Framework fullstack moderno que permite integrar frontend y backend en un mismo proyecto, simplificando la arquitectura general.
* API Routes integradas, permitiendo crear endpoints seguros y escalables sin necesidad de un servidor separado.
* Corre sobre Node.js, facilitando el uso de librerías para:
  * Generación de PDFs (pdfkit, puppeteer)
  * Generación de códigos QR (qrcode)
  * Hashing criptográfico (crypto)
  * Manejo de archivos (CSV, PDF)
* Comunicación interna rápida entre interfaz y backend al estar en el mismo entorno de ejecución.
* Despliegue simplificado mediante plataformas como Vercel, AWS o Docker.
* Soporte de SSR y SSG para vistas públicas, ideal para la interfaz de validación de boletas vía QR.
* Escalabilidad serverless, permitiendo manejar cargas de trabajo como generación masiva de boletas.
* Seguridad incluida, con soporte para:
  * Middleware
  * Validación de sesiones
  * Tokens (JWT)
  * Sanitización de entradas
* Facilita un desarrollo más rápido, reduciendo tiempos de entrega y costos de mantenimiento.

## 7.2. Requerimientos del Proyecto Cubiertos por Next.js
* Generación de boletas en PDF mediante librerías compatibles con Node.
* Creación de códigos QR únicos para cada boleta emitida.
* Validación de documentos mediante lectura del QR y verificación del hash en la base de datos.
* Carga masiva de datos desde archivos CSV o una base de datos institucional.
* Seguridad de la información, mediante hashing y cifrado SSL/TLS.
* Disponibilidad 24/7 para consulta y validación de boletas.

## 7.3. Tecnologías Complementarias Propuestas
* Base de datos: PostgreSQL
* ORM: Prisma
* Generación de PDF: pdfkit o Puppeteer
* QR Code: qrcode (librería Node.js)
* Hashing SHA-256: módulo crypto nativo de Node.js
* Autenticación: NextAuth o JWT

# 8. Análisis de tecnologías para desarrollo del Front End

El front end del sistema DocSafe debe ofrecer una interfaz clara, accesible y fácil de usar tanto para personal administrativo como para usuarios finales que consultan boletas mediante código QR. A continuación, se presenta el análisis de tecnologías, concluyendo en la utilización de Next.js + React como la mejor opción para el desarrollo de la interfaz.

## 8.1. Justificación del Uso de Next.js + React para el Front End
* Framework moderno y completo, basado en React, que permite desarrollar interfaces dinámicas, rápidas y responsivas.
* Server Side Rendering (SSR) y Static Site Generation (SSG), útiles para:
  * Cargar rápidamente la página pública de validación de boletas.
  * Mejorar SEO en caso de consultas públicas.
* Rendimiento optimizado mediante tecnología híbrida (SSR/SSG) propia de Next.js.
* Componentización y reutilización, permitiendo crear módulos UI estandarizados para formularios, validaciones y vistas de boletas.
* Facilidad de integración con APIs internas del propio proyecto (API Routes).
* Experiencia de usuario moderna, gracias a las capacidades de React para:
  * Manejo de estados
  * Interacciones dinámicas
  * Navegación sin recargas de página
* Amplio ecosistema de librerías UI compatibles (TailwindCSS, Material UI, ShadCN UI, Chakra UI).
* Compatibilidad total con dispositivos móviles, lo cual es esencial para usuarios que escanean boletas desde sus teléfonos.

## 8.2. Requerimientos UI del Proyecto Cubiertos por Next.js / React
* Pantalla de carga de datos CSV con vista previa dinámica.
* Interfaces de generación de boletas con formularios interactivos.
* Visualización de notificaciones y estados del sistema (boletas generadas, errores, validaciones).
* Página pública de validación de boletas, que requiere:
  * Velocidad
  * Acceso inmediato después del escaneo del QR
  * Buena experiencia en móviles
* Visualizador de boletas digitales (PDF Viewer) integrado en el navegador.
* Flujos administrativos GUI, incluyendo:
  * Historial de generación
  * Panel de control (dashboard)
  * Configuración básica

## 8.3. Tecnologías Complementarias Propuestas
* TailwindCSS
  * Para una construcción rápida de interfaces modernas y responsivas.
* ShadCN UI
  * Componentes listos para dashboards y formularios administrativos.
* React Hook Form
  * Manejo eficiente de formularios y validaciones.
* Recharts o Chart.js
  * Para visualización gráfica de estadísticas (opcional).
* Next/Image y optimizaciones automáticas
  * Mejora de tiempos de carga y performance.
* PDF Viewer JS
  *Para mostrar boletas directamente en el navegador.


# 9. Análisis de pruebas

El sistema DocSafe requiere garantizar la correcta generación, verificación, integridad y disponibilidad de las boletas académicas emitidas en formato digital con código QR. Para asegurar su funcionamiento adecuado, se establece una estrategia de pruebas integral que cubre funcionalidades críticas, seguridad, desempeño y experiencia del usuario.
A continuación se detalla el análisis de pruebas aplicable al sistema.

## 9.1. Objetivo del Proceso de Pruebas
* Verificar que las funcionalidades principales (generación de boletas, códigos QR y validación) operen conforme a los requerimientos.
* Detectar errores antes del despliegue y garantizar la estabilidad del sistema en producción.
* Asegurar la integridad de documentos emitidos mediante hashing y validaciones.
* Confirmar la compatibilidad del sistema con las plataformas utilizadas por los usuarios finales.
* Garantizar una experiencia de usuario fluida, clara y sin errores.

## 9.2. Tipos de Pruebas a Realizar

### 9.2.1 Pruebas Funcionales
Evalúan el cumplimiento de los requerimientos funcionales del sistema.
* Generación de boletas en PDF.
* Inclusión correcta del código QR.
* Validación del QR y coincidencia del hash.
* Carga y procesamiento de archivos CSV.
* Visualización correcta de la boleta digital.
* Flujo completo de generación–validación.

### 9.2.2 Pruebas de Integración
Permiten verificar la comunicación entre módulos:
* Integración entre interfaz (Front End) y API (Back End).
* Integración entre Next.js y la base de datos.
* Integración entre PDF generator y módulo de QR.
* Enlace QR → página de validación → base de datos.

### 9.2.3 Pruebas de Seguridad
* Aseguran la protección de datos sensibles:
* Validación de hash de integridad.
* Pruebas contra manipulación del PDF.
* Pruebas de acceso no autorizado.
* Validación de tokens y sesiones.
* Sanitización de entradas en formularios.

### 9.2.4 Pruebas de Usabilidad
Garantizan que los usuarios puedan operar el sistema sin dificultades:
* Claridad de los formularios.
* Lectura y navegación intuitiva.
* Accesibilidad desde dispositivos móviles.
* Fluidez en la validación mediante QR.

### 9.2.5 Pruebas de Rendimiento
Evalúan la eficiencia del sistema bajo carga:
* Generación masiva de boletas (prueba de estrés).
* Tiempo de validación del QR.
* Tiempo de respuesta de la base de datos.
* Renderizado del PDF en navegador.

### 9.2.6 Pruebas de Compatibilidad
Verifican el funcionamiento en diferentes ambientes:
* Navegadores: Chrome, Firefox, Edge, Safari.
* Dispositivos móviles: Android y iOS.
* Resoluciones de pantalla.
* Versiones actualizadas del navegador.

### 9.2.7 Pruebas de Regresión
* Aseguran que nuevas funciones no rompan lo funcional:
* Repetición de escenarios clave después de cambios.
* Confirmación de integridad del flujo principal.

## 9.3. Herramientas Sugeridas para las Pruebas
* Jest → pruebas unitarias en JavaScript/Next.js.
* Playwright / Cypress → pruebas end-to-end y de navegador.
* Postman → pruebas manuales y automatizadas de API.
* Lighthouse → pruebas de rendimiento y accesibilidad.
* OWASP ZAP → análisis básico de seguridad.
* PDF parsers → verificación de contenido en documentos generados.

## 9.4. Criterios de Aceptación para Pruebas
* 100% de los casos de uso críticos deben pasar sin errores.
* El sistema debe generar boletas en PDF sin datos corruptos ni QR inválidos.
* El código QR debe redirigir correctamente al sitio de validación.
* La validación debe coincidir con el hash almacenado en base de datos.
* El tiempo de generación individual no debe exceder 2 segundos.
* El tiempo de validación no debe exceder 1 segundo.
* El sistema debe soportar la generación masiva sin fallos.
* Todas las interfaces deben ser usables en dispositivos móviles.

## 9.5. Conclusión del Análisis
* El sistema DocSafe requiere un proceso de pruebas riguroso debido a la naturaleza oficial de las boletas académicas.
* Las pruebas cubrirán aspectos funcionales, de seguridad, rendimiento, usabilidad e integración.
* Se adoptará un enfoque mixto entre pruebas automatizadas y pruebas manuales para asegurar confiabilidad y calidad.
* La correcta ejecución del plan de pruebas garantiza un producto estable, seguro y confiable para instituciones educativas y usuarios finales.


# 10. Diseño - Wareframes y Mokeups

Los wireframes y mockups desarrollados para el proyecto DocSafe representan la estructura visual preliminar del sistema, permitiendo comprender el funcionamiento general de la interfaz antes de su implementación final. Estos artefactos fueron diseñados con el objetivo de traducir los requerimientos funcionales en pantallas claras, usables y alineadas con los flujos principales del sistema: carga de datos, generación de boletas, validación mediante código QR y gestión administrativa.

Podran ser consultados y visualizados en la siguiente liga:
https://github.com/AntonioDev97/DocSafe/tree/main/assets/wareframes

# 11. Conclusión

El proyecto DocSafe constituye una solución tecnológica integral diseñada para modernizar y asegurar el proceso de emisión, distribución y validación de boletas académicas mediante el uso de tecnologías digitales como códigos QR, generación automatizada de documentos PDF y verificación criptográfica. A lo largo del desarrollo de este proyecto se definieron claramente los requerimientos funcionales, no funcionales y operativos, lo que permitió establecer una arquitectura sólida, escalable y alineada con las necesidades de las instituciones educativas. <br>
La implementación de tecnologías modernas como Next.js, junto con librerías especializadas para generación de documentos, manejo de datos y validación de integridad, permite garantizar un sistema confiable, eficiente y fácil de usar. Además, los wireframes y mockups generados ofrecieron una visión clara de la experiencia del usuario, facilitando un diseño lógico, intuitivo y accesible tanto para el personal administrativo como para los usuarios finales. <br>
DocSafe no solo mejora la eficiencia en la administración escolar, sino que también contribuye a la transparencia y confiabilidad de los documentos académicos emitidos. Al evitar falsificaciones, reducir errores humanos y permitir validaciones en tiempo real, el sistema aporta un valor significativo a los procesos académicos institucionales. Asimismo, su arquitectura modular permite que la solución pueda escalarse, adaptarse e integrarse con sistemas futuros según lo requiera la institución. <br>
En términos generales, el proyecto cumple con los objetivos planteados: agilizar la generación de boletas académicas, garantizar la seguridad e integridad de los documentos, facilitar la validación remota y ofrecer una herramienta tecnológica moderna acorde con las necesidades actuales. DocSafe representa un avance importante hacia la digitalización y confiabilidad de procesos administrativos escolares, estableciendo una base sólida para futuras mejoras y ampliaciones.