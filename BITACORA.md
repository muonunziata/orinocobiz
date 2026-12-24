# Bitácora: ORINOCO BUSINESS & INVESTMENT

Portal institucional de la Subregión Orinoco (sur de Anzoátegui, Venezuela), construido en Wakoo como paquete importable. Lema: «Donde el potencial se convierte en inversión y la inversión en prosperidad».

## Estado actual (02/11/2026)

- Paquete `instaladores/orinoco-wakoo.zip` (≈2,6 MB, 356 elementos). Requiere Wakoo **alpha81**.
  - Contenido: 46 páginas por idioma en es (maestro), fr, en, zh-tw e it (36 del portal y 10 cursos de la Academia), con plantillas, menús, proyectos e indicadores en cada idioma.
  - Academia: 10 cursos con el módulo Academia (ver «Academia Orinoco» abajo). El contenido de las lecciones y de las evaluaciones está solo en español; las demás lenguas tienen ya la interfaz, los títulos y la ficha. Lo que falta traducir está en `generador/faltan-traducciones.json`.
  - Además, 6 empresas públicas de referencia y los límites de referencia del mapa.
- Selector de idioma en la barra superior. Las traducciones son un **borrador de trabajo**: falta la revisión de una persona nativa. Las empresas y las capas del mapa solo están en español; en los listados de los otros idiomas, el resumen de cada empresa sale traducido.
- Hub administrativo en `/hub-administrativo/` (y su versión en cada idioma), solo para el equipo.
- Probado en el WordPress de prueba:
  - 200 páginas en 390, 820 y 1440 px;
  - el editor de Elementor;
  - los flujos de la ventanilla, la academia y el hub.

## Cómo está hecho

| Archivo | Qué contiene |
|---|---|
| `generador/content.py` | Todos los textos, tomados de la ponencia (fuente única). Si cambia un texto, se cambia aquí. |
| `generador/build.py` | Las páginas, las plantillas, el menú, los términos y el contenido (proyectos, indicadores, cursos y lecciones). |
| `generador/academia/` | Contenido de los 10 cursos (`cursos_a.py`, `cursos_b.py`): ficha, 6 lecciones con práctica y evaluación con casos. `palabras.py`: palabras de los widgets de la Academia en el tono del portal (usted) con su traducción. |
| `generador/academia_web.py` | Páginas de la Academia: portada, una página por curso, Mi aprendizaje y Certificados. |
| `generador/portadas_academia.py` | Genera las portadas de los cursos (`pack/images/academia/`): gráfico de marca con la foto de la escuela oscurecida, el icono y el nombre de la escuela. Se ejecuta a mano si cambian los cursos. |
| `generador/el.py` | Ayudantes que generan el JSON de Elementor (contenedores, títulos, botones, iconos…). Prefijo de clases `orn-`. |
| `generador/pack/styles/orinoco.css` | Sistema de diseño: tokens de color (#10355B, #174A7E, #C5A15B solo de acento, #F4F6F8, #465363), Inter, cabecera de cristal oscuro, tarjetas, paneles y la parte responsive. |
| `generador/pack/images/` | 10 imágenes sacadas del PDF (.webp) y el propio PDF de la ponencia. |
| `generador/pack/fonts/` | Inter 400/600/700 (OFL), con su licencia. |
| `generador/make.sh` | Genera `../orinoco-wakoo.zip`. |
| `generador/traducciones.json` | Traducciones {español: {fr, en, it, zh-tw}} de todos los textos. `build.py` escribe `faltan-traducciones.json` si queda alguno sin traducir. |
| `generador/datos/interfaz-territorio.json` | Textos de la interfaz de los widgets Territorio que se traducen (van al paquete como `i18n`). |
| `generador/datos/limites-subregion.json` | Límites de referencia del globo y del mapa (Natural Earth, dominio público; municipios de C. E. Porto Tapiquén 2015 vía geoBoundaries, ODbL 1.0). |
| `generador/importar.mjs` | Importa el zip en el WordPress de prueba con Playwright. |
| `docs/` | Análisis documental, arquitectura, modelo de datos y plan de implementación. |

Widgets usados: los nativos de Elementor (Título, Editor de texto, Botón, Imagen, Icono, Lista de iconos, Caja de icono, Contador) y los de Wakoo (Menú, Formulario, Plantilla, Globo 3D, Eventos, Lista de entradas y los 16 de «Territorio»). No hay widgets HTML.

## Reglas de este proyecto

- No inventar estadísticas, empresas, terrenos, inversiones, permisos, contactos oficiales, coordenadas ni resultados.
- Toda cifra lleva su fuente y la marca «Pendiente de validación oficial» hasta que el cliente la valide.
- La ventanilla orienta y hace seguimiento: nunca se dice que concede permisos.
- No se usan logotipos ni escudos inventados (la marca es tipográfica) ni emojis como iconos (se usa Font Awesome 5).
- WCAG 2.2 AA: sobre blanco, el texto dorado usa #7E5F22.

## Pendientes

- Validaciones de la ponencia: territorial, empresarial, jurídica y financiera (ver `docs/plan-implementacion.md`).
- ¿3 o 4 municipios? La ponencia nombra 3. Falta confirmar si hay un cuarto.
- Permisos de las fotos del PDF y revisión legal de Privacidad, Términos y Accesibilidad.
- Revisión nativa de las traducciones fr, en, zh-tw e it (están en `generador/traducciones.json`).
- En el sitio real: entrar al hub (`/hub-administrativo/`) y pulsar «Crear acceso para todas las empresas sin cuenta». Las claves se muestran una sola vez; el botón «Descargar las credenciales (.txt)» las guarda en el equipo de quien las crea, y se entregan por un canal seguro. Después hay que cambiar los correos provisionales `@correo-pendiente.invalid` por los oficiales.
- Las 6 empresas públicas son perfiles de referencia con fuentes públicas (sitios oficiales y Wikipedia): conviene que cada empresa los confirme.
- Capas del mapa y coordenadas de proyectos (solo con fuente).
- Clave de Google Maps (Maps JavaScript API) en el sitio real, para que las capas se vean sobre Google.
- Fotos: PDVSA y Corpoelec tienen fotos de Wikimedia Commons que se descargan en el sitio real. Las de Corpoelec son de la Central Hidroeléctrica Simón Bolívar (Guri, estado Bolívar), operada por Corpoelec. Las otras 4 empresas no tienen fotos libres verificables: las suben ellas desde «Mi empresa» → Fotos, o el equipo desde la caja «Fotos de la empresa».
- Repositorio aparte `muonunziata/orinocobiz`: se sube cuando exista.

## Academia Orinoco

| Escuela | Cursos (horas, nivel) |
|---|---|
| Emprendimiento y Nuevos Negocios | De técnico a proveedor (12 h, inicial) · Formalización empresarial paso a paso (10 h, inicial) |
| Proveedores Industriales | Seguridad industrial para empresas proveedoras (14 h, inicial) · Cómo prepararse para proveer a operadoras y contratistas (12 h, intermedio) |
| Agroindustrial y Productiva | Inocuidad alimentaria y control sanitario (14 h, inicial) · Refrigeración, almacenamiento y cadena de frío (12 h, intermedio) |
| Logística y Comercio | Inventarios y gestión de almacenes (10 h, inicial) · Documentación comercial y gestión de carga (10 h, intermedio) |
| Gestión Empresarial y Transformación Digital | Administración y contabilidad para pequeñas empresas (12 h, inicial) · Comercio electrónico y sistemas de información (10 h, inicial) |

- Cada curso es una página hija de «Academia» (clave = slug en español; la misma clave en todos los idiomas, así el progreso se comparte). Widgets: Cabecera del curso (con guía PDF), ficha con widgets nativos, Temario, Aula, Evaluación (70 % para aprobar, se abre al terminar las lecciones), otros cursos de la escuela.
- 9 preguntas por curso (90 en total): casos de la región, una respuesta, varias, verdadero o falso, ordenar, emparejar y una reflexión que no puntúa.
- Regla de contenido: formación general y práctica. No se inventan cifras, plazos ni requisitos oficiales; cuando algo depende de un organismo (SENIAT, INPSASEL, sanidad, aduanas…) se nombra y se pide confirmarlo con él. Cada curso y cada guía llevan ese aviso.
- Sin vídeos todavía: cada lección se estudia en texto y muestra «video en preparación». Se pueden preparar guiones como en Serenna.
- Certificados: «Mi cuenta → Certificados» (`/verificar-certificado/`) muestra e imprime los propios y verifica cualquiera por código. El indicador «Certificados emitidos por la academia» del observatorio los cuenta.
- La evaluación se corrige en el navegador (así funciona el módulo): sirve para formación y certificados de aprovechamiento, no para exámenes con valor oficial.

## Historial

### 2026-12-24 · Wakoo alpha163 en los instaladores
- **Pedido:** muo pidió tener en los instaladores la última versión de cada plugin.
- **Hecho:** `instaladores/wakoo-1.0.0-alpha163.zip` sustituye a la alpha81, que pasa a `instaladores/old/`. El paquete del portal no cambia.
- **Probado:** el zip es idéntico al de `instaladores/wakoo/` del repo `wakoo`. El portal no se volvió a importar con esta versión.

### 2026-12-17 · Índice y respaldo
- Se añade `INDICE.md` (carpetas, versión vigente, instaladores y ramas pendientes) como parte de la organización de la cuenta de GitHub. Antes se hizo un respaldo completo de este repositorio (todas las ramas, `git bundle` verificado) en Google Drive, carpeta «Respaldo GitHub». Sin cambios en el código.

### 2026-12-06 · Repo ordenado
- El paquete pasa de la raíz a `instaladores/orinoco-wakoo.zip`, junto al plugin Wakoo alpha81 que necesita; índice en `instaladores/README.md`. `LEEME.md` pasa a ser `README.md` para que GitHub lo muestre en la portada del repo. Sin cambios en el sitio. El paquete es el mismo que el del repo `wakoo` (`instaladores/orinocobiz/`), comprobado byte a byte.

### 02/11/2026: Academia profesional con el módulo Academia (alpha81)
- michele pidió formaciones «sumamente profesionales» usando la Academia nueva de Wakoo (alpha79).
- Antes: catálogo de 10 cursos «en diseño» y un curso de demostración (Academia de Territorio). Ahora: 10 cursos completos con el módulo Academia (tabla arriba). Ya no se generan `wakoo_course` ni `wakoo_lesson` ni la plantilla «Ficha de curso»; Mi aprendizaje y Verificar certificado usan los widgets de la Academia.
- Plugin (alpha81): «Guía del curso (PDF)» y «Duración total» en la Cabecera del curso; el observatorio cuenta los certificados de la Academia. Detalle en la `BITACORA.md` de la raíz.
- Portadas propias (gráficos de marca, no fotos de otros lugares), 196 traducciones de la interfaz y la ficha y 340 de las palabras de los widgets (fr, en, it, zh-tw).
- En un sitio donde ya se importó una versión anterior: los cursos antiguos de Territorio quedan en wp-admin (Territorio → Cursos) sin usarse; se pueden borrar. Si las portadas no cambian al reimportar es porque el importador reutiliza la imagen con el mismo nombre: borrar las antiguas de la biblioteca antes.
- Probado en el WordPress de prueba: curso completo con una cuenta de prueba (lecciones, evaluación, certificado, verificación), guía PDF en es y zh-tw, 390/820/1440 px, editor de Elementor.
- Siguiente entrega: traducir el contenido de las lecciones y evaluaciones (`faltan-traducciones.json`, ≈500 textos) y, si michele quiere, guiones de vídeo.

### 02/11/2026: avisos por correo y ficha PDF de proyectos (alpha80)
- michele pidió, de las propuestas, las de avisos automáticos entre empresas y proveedores y la ficha descargable de cada proyecto.
- Plugin (alpha80): pestaña «Mi empresa → Avisos», aviso de necesidad nueva por sector, resumen de cada lunes, tarjeta en el Hub, botón «Descargar ficha (PDF)» en la ficha de proyecto. Detalle en la `BITACORA.md` de la raíz.
- Paquete: `site.territorio.pdf_color` = #10355B y `pdf_accent` = #C5A15B; 20 textos nuevos en `datos/interfaz-territorio.json` y `traducciones.json` (fr, en, it, zh-tw).
- Los correos salen en español (el idioma maestro): el envío corre en segundo plano, sin página ni idioma de visitante.
- Para que lleguen, el sitio real necesita un proveedor de correo (plugin SMTP); sin él el portal funciona igual pero los correos pueden no llegar.

### 30/10/2026: este es el portal vigente
- michele eligió `proyectos/orinocobiz/` como portal de Orinoco. `proyectos/orinoco-inmersivo/` (línea delta, 28/10) queda como archivo, sin borrar y marcado en su `LEEME.md` y su `BITACORA.md`.
- De aquella versión pueden aprovecharse sus ideas (páginas inmersivas, Academia, sexto idioma), pero hay que traerlas aquí a propósito: no se ha copiado nada.

### 29/10/2026: Google Maps, marco sin foto y textos con formato (Wakoo alpha72)
- **Pedidos de michele:**
  1. Si no hay foto, un marco con icono.
  2. Los textos de los perfiles salían con etiquetas HTML escritas.
  3. El mapa del territorio con Google Maps, porque el de OpenStreetMap se ve mal.
- **Hecho:**
  - `page_mapa()` usa `engine: google` (vista «sobria»);
  - textos de portada y del mapa actualizados en los 5 idiomas;
  - el resto viene del plugin (alpha72).
- **Para que las capas (límite del estado, municipios y río) se dibujen sobre Google**, hace falta una clave de Google Maps con la Maps JavaScript API activada, en Territorio → Ajustes, o la misma de Elementor → Ajustes → Integraciones. Sin clave se ve el mapa de Google sin capas.
- **Fotos:** si no llegan, Hub → Empresas → «Descargar fotos ahora» muestra el motivo, por ejemplo que el servidor no puede conectar con Wikimedia Commons.
- **Archivos:** `generador/build.py`, `generador/content.py`, `generador/traducciones.json`, `generador/datos/interfaz-territorio.json`, `orinoco-wakoo.zip`.

### 29/10/2026: directorio, fotos, herramientas tipo app y credenciales (Wakoo alpha71)
- **Pedidos de michele:**
  1. Un enlace directo al directorio.
  2. Fotos reales y una galería en cada perfil.
  3. Que las herramientas se vean como una app más profesional.
  4. Un txt con las credenciales de los perfiles.
- **Hecho:**
  - Directorio: entrada «Directorio» en el menú, «Directorio de empresas» en la barra superior y botón en la portada (en lugar de «Registrar una empresa», que sigue en el resto del sitio).
  - Fotos:
    - `content.py` lleva `photos` (URL de Commons) en PDVSA (sede de Refinación Oriente, Complejo Criogénico de Oriente en Jose y edificio CIED) y en Corpoelec (3 fotos de la represa de Guri). `build.py` las pasa a `_wakoo_t_photo_src`;
    - Wakoo las descarga en el sitio con autor y licencia;
    - no se usaron fotos de otro lugar presentadas como de la empresa, ni fotos sin licencia.
  - Herramientas tipo app: `apphead()`, `apptabs()`, `appbody()`, `panel()` y `defs()` en `build.py`, con estilos `.orn-app*` en `orinoco.css`.
    - Cabecera compacta con icono, acciones a la derecha y pestañas entre Proyectos, Ventanilla, Mapa, Directorio, Proveedores y Observatorio.
    - Lienzo gris con paneles y barra lateral (pasos, niveles y metodología).
    - Mi cuenta (solicitudes, empresa, aprendizaje, acceso, hub) usa la misma vista.
    - La ventanilla pasó de 2.476 a 1.733 px en escritorio y el observatorio de 3.564 a 2.885 px.
  - Credenciales: botón «Descargar las credenciales (.txt)» en el hub. Las cuentas siguen sin existir hasta que se pulse «Crear acceso» en el sitio real, y no hay claves en el repositorio.
  - `make.sh` comprime con `-9`: el zip quedaba justo por encima de los 2 MB que muchos servidores aceptan.
- **Probado:** 3 anchos, el editor, los idiomas, la galería y su visor, la subida desde «Mi empresa» y el .txt del hub (en local).
- **Archivos:**
  - `generador/build.py`, `generador/content.py`, `generador/traducciones.json`, `generador/datos/interfaz-territorio.json`;
  - `generador/pack/styles/orinoco.css`, `generador/make.sh`, `orinoco-wakoo.zip`.

### 29/10/2026: idiomas, hub, empresas públicas, cursos en iconos (Wakoo alpha70)
- **Pedidos de michele:**
  1. Arreglar el header. La barra superior estaba recortada; ahora la cabecera es flotante con el efecto «Compactar» y una barra de progreso.
  2. Traducir a los idiomas del proyecto.
  3. Que al pasar el ratón el globo haga zoom al mapa de Anzoátegui.
  4. El mapa de la subregión salía vacío.
  5. Registrar 6 empresas públicas de la zona.
  6. Cursos en iconos con ventana emergente, y un sitio responsive.
  7. Un hub administrativo con usuarios de WordPress, con alta de usuarios y acceso para las empresas con clave temporal.
- **Hecho:**
  - Cabecera: `wakoo_sticky_fx = condense` y una barra de progreso dorada; la barra superior lleva enlaces y el selector de idioma.
  - Globo: «Zoom al mapa» con el estado y los 3 municipios (límites de referencia, con su fuente).
  - Mapa SIG: capas de referencia «Límite del estado» y «Municipios», y el río Orinoco.
  - Empresas: PDVSA, Petropiar, Petrocedeño, Maderas del Orinoco, Corpoelec e Hidrocaribe.
    - Tienen el nivel «Perfil de referencia» y sus fuentes públicas.
    - Solo se pusieron los datos que dan esas fuentes; la web solo donde es oficial (pdvsa.com, corpoelec.gob.ve).
    - El formulario de contacto queda cerrado hasta que cada empresa tenga su cuenta.
  - Academia: escuelas en cajas de icono (5 columnas) y cursos en iconos con ventana emergente. El bloque pasó de unos 2.400 px a 552 px en escritorio.
  - Responsive: en la portada en móvil, los sectores van a 2 columnas y la cartera es un carrusel horizontal; la página pasó de 24.579 a 19.017 px. Las etapas de los proyectos van en vertical. Se revisaron 60 páginas en 3 anchos.
  - Hub: página «Hub administrativo» con el widget nuevo. Las claves **no** están en el paquete ni en el repositorio: se generan en el sitio al pulsar «Crear acceso».
  - Idiomas:
    - `build.py` genera cada página, plantilla, menú, proyecto, indicador, curso y lección en fr, en, zh-tw e it a partir de `traducciones.json` (1.458 textos);
    - el slug es traducido en fr, en e it; zh-tw mantiene el slug español;
    - la interfaz de los widgets va en `i18n`.
  - Arreglo de Wakoo: el error de consola para los administradores conectados (script de instantánea).
- **Probado:**
  - importación (381 elementos);
  - 140 páginas traducidas y las fichas: idioma, selector, sin errores ni desbordes;
  - el editor en inglés;
  - el hub completo con cuentas de prueba locales.
- **Archivos:**
  - `generador/build.py`, `generador/content.py`, `generador/traducciones.json`;
  - `generador/datos/interfaz-territorio.json`, `generador/datos/limites-subregion.json`;
  - `generador/pack/styles/orinoco.css`, `docs/modelo-datos.md`, `orinoco-wakoo.zip`.

### 28/10/2026: primera entrega (Wakoo alpha69)
- **Pedido:** crear en Wakoo el portal descrito en el «prompt maestro», con las imágenes del PDF y un diseño tecnológico e inmersivo pero institucional.
- **Hecho:**
  - Módulo Wakoo **Territorio**: proyectos, ventanilla, directorio B2B, necesidades, mapa SIG, observatorio, academia, acceso y verificación (16 widgets, 6 roles y auditoría).
  - Módulo Wakoo **Inmersivo**: Globo 3D y fondo topográfico.
  - Generador y paquete de 34 páginas.
  - Revisión visual: la cartera de la portada pasó a ancho completo con 4 columnas y sin paginación, y se corrigieron el hueco bajo la cabecera, el sufijo «km²» de los contadores, el borde doble de las fuentes y la alineación de la barra superior.
  - En móvil, los botones del hero van a todo el ancho.
- **Arreglos en Wakoo hechos por el camino:**
  - El control «Columnas» de la cartera no se aplicaba.
  - La redirección de activación rompía los formularios públicos.
  - El optimizador responsive sumaba relleno lateral en contenedores anidados en móvil.
- **Probado:** importación (73 elementos y 11 medios), consola sin errores, capturas en 1440, 820 y 390 px, editor de Elementor, y el flujo registro → ORI-SOL → curso → examen → certificado → verificación.
- **Archivos:** `proyectos/orinocobiz/` completo, `wakoo/modules/territorio/`, `wakoo/modules/immersive/`, `wakoo/modules/responsive/assets/responsive.css`, `wakoo/classes/dashboard.php` y `wakoo/modules/portable/module.php`.
