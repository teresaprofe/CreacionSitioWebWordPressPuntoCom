# Práctica: Creación de un Sitio Web en WordPress.com

Dec 14, 2026 · @Profesor Ines

- [Introducción](#Introducción)
- [Parte 1. Alta en WordPress.com y creación del sitio](#parte-1-alta-en-wordpresscom-y-creación-del-sitio)
- [Parte 2. Primeros pasos en el panel](#parte-2-primeros-pasos-en-el-panel)
- [Parte 3. Elegir y activar una plantilla gratuita](#parte-3-elegir-y-activar-una-plantilla-gratuita)
- [Parte 4. Páginas, portada, menú y pie](#parte-4-páginas-portada-menú-y-pie)
- [Parte 5. Entradas, formulario, mapa y usuarios](#parte-5-entradas-formulario-mapa-y-usuarios)
- [Diferencias entre WordPress.com gratuito y WordPress en AWS](#diferencias-entre-wordpresscom-gratuito-y-wordpress-en-aws)

## Introducción
**WordPress.com** es una plataforma en línea propiedad de **Automattic** que permite crear y publicar sitios web o blogs usando el software WordPress con alojamiento gestionado. Funciona como un servicio todo en uno: te registras, eliges un plan y ellos se encargan de los servidores, la seguridad, las copias de seguridad y el mantenimiento técnico. Puedes montar proyectos web sin ocuparte de la parte técnica del servidor.

**Diferencia clave frente a WordPress.org**
• WordPress.com: es la versión alojada y gestionada por **Automattic**. Tiene un plan gratuito con funciones básicas (y subdominio .wordpress.com) y planes de pago con dominio propio, más personalización y plugins.
• WordPress.org: es el software libre de código abierto que descargas para instalar por tu cuenta en un alojamiento web contratado aparte.

| Fase | Contenido | Sesiones orientativas (55 min) |
| --- | --- | --- |

Cada alumno o alumna crea una cuenta gratuita en WordPress.com y construye en ella la web de TecnoBarrio (web ficticia). En la próxima práctica, montarás en su propio servidor en AWS, así que esta práctica sirve para aprender a manejar WordPress sin preocuparse aún de la instalación.

| Parte 1 | Alta en WordPress.com y creación del sitio | 1 |
| Parte 2 | Primeros pasos en el panel | 1 |
| Parte 3 | Plantilla gratuita | 1 |
| Parte 4 | Páginas, portada, menú y pie | 2 |
| Parte 5 | Entradas, formulario, mapa y usuarios | 2 |

**Objetivos de aprendizaje**

- Distinguir un WordPress alojado (WordPress.com) de uno instalado en un servidor propio.
- Manejar el panel de administración y el editor de bloques.
- Aplicar y personalizar una plantilla.
- Organizar un sitio con páginas, entradas, categorías, menús y usuarios con distintos roles.

**Requisitos previos**

- Un correo electrónico al que tengas acceso durante la clase.
- Tener al menos 16 años. Las condiciones de WordPress.com no permiten usar el servicio a menores de 16 años en Europa, y quien tenga menos de 18 solo puede usarlo con la supervisión de su madre, padre o tutor legal ([condiciones del servicio](https://wordpress.com/es/es-tos)).

## Parte 1. Alta en WordPress.com y creación del sitio

Al terminar tendrás una cuenta de WordPress.com y un sitio gratuito con una dirección del tipo `tecnobarrio-garcia.wordpress.com`. El plan gratuito no caduca ni pide tarjeta.

1. Entra en [wordpress.com/es](https://wordpress.com/es/) y pulsa **Empezar**.
2. Regístrate con tu correo y una contraseña robusta. No uses tu cuenta de Google personal si el centro os ha dado un correo propio.
3. Abre el correo de confirmación que te llega y pulsa el enlace para verificar la cuenta.
4. Cuando te pregunte por el nombre o dominio del sitio, escribe el nombre de tu proyecto seguido de tu apellido, por ejemplo `tecnobarrio-garcia`, y elige la opción **gratuita** que termina en `.wordpress.com`. No elijas ningún dominio de pago.
5. En la elección de plan, pulsa **Empezar con el plan gratuito** (o «Continuar gratis»). Si en algún momento aparece una pantalla de pago, vuelve atrás: esta práctica no necesita nada de pago.
6. Si el asistente pregunta por el objetivo del sitio o te ofrece diseños, puedes saltar esos pasos: la plantilla se elige en la Parte 3.
7. En el panel, ve a **Ajustes → Generales** y comprueba:
   - **Título del sitio:** el nombre del proyecto.
   - **Lema:** una frase que lo describa.
   - **Idioma:** Español.
   - **Zona horaria:** Madrid.
   - **Privacidad:** deja el sitio en **Próximamente** o en **Privado** mientras trabajas. Al final de la práctica lo pondrás **Público** y marcarás la opción para disuadir a los motores de búsqueda.

**Captura 1:** el panel de tu sitio con la dirección `.wordpress.com` visible y la pantalla de Ajustes → Generales.

## Parte 2. Primeros pasos en el panel

En esta parte recorres el panel con contenido de prueba que borrarás al final. Es el mismo recorrido que harás después en tu WordPress de AWS.

1. **Panel y sitio público.** Localiza en la barra superior cómo ir de tu panel al sitio público (**Ver sitio**) y cómo volver.
2. **Menú lateral.** Identifica para qué sirve cada apartado: Entradas, Medios, Páginas, Comentarios, Apariencia, Usuarios y Ajustes. WordPress.com añade otros (Estadísticas, Planes, Mejoras…) que no necesitas.
3. **Entradas y páginas.** Las entradas tienen fecha y forman el blog o las noticias; las páginas no tienen fecha y forman la estructura fija del sitio.
4. **Entrada de prueba.** Entradas → **Añadir nueva entrada**. Escribe un título y un párrafo. En una línea vacía escribe `/` y añade un **Encabezado**, una **Lista** y una **Imagen**. Asigna la categoría nueva «Pruebas» y dos etiquetas. Guarda como borrador, mira la vista previa y publícala.
5. **Página de prueba.** Páginas → **Añadir nueva página**, con un párrafo y un bloque **Botones**. Publícala.
6. **Medios.** Sube una imagen y rellena su **texto alternativo**.
7. **Limpieza.** Borra la entrada, la página y la categoría de prueba, y vacía la papelera.

**Captura 2:** la entrada de prueba publicada vista desde el sitio público.

## Parte 3. Elegir y activar una plantilla gratuita

En el plan gratuito solo se pueden usar las plantillas gratuitas del catálogo de WordPress.com: no se pueden subir plantillas descargadas ni usar las de pago. Subir un `.zip`, como harás en AWS, requiere un plan de pago.

1. Ve a **Apariencia → Temas**.
2. Filtra por **Gratis** y busca una plantilla que encaje con tu proyecto. Abre la **vista previa** antes de decidir.
3. Pulsa **Activar este diseño** (o **Activar**). Si te propone un plan de pago, esa plantilla no es gratuita: elige otra.
4. Ve a **Apariencia → Editor → Estilos** y ajusta la paleta de colores y la tipografía a los colores de tu ficha del proyecto.
5. En **Apariencia → Editor**, sube el **logotipo** del proyecto con el bloque Logotipo del sitio de la cabecera.

El CSS personalizado tampoco está disponible en el plan gratuito ([ayuda de WordPress.com](https://wordpress.com/support/editing-css/css-support/)). Todo el diseño se hace con las opciones de Estilos del editor.

En la memoria, anota el nombre de la plantilla y por qué la elegiste. Intenta usar después la misma, o una parecida, en tu WordPress de AWS.

**Captura 3:** la portada del sitio con la plantilla activa y tus colores.

## Parte 4. Páginas, portada, menú y pie

Al terminar, el sitio tendrá su estructura completa: siete páginas enlazadas desde el menú y un pie con los datos de contacto.

**1. Crear las páginas.** En Páginas → **Añadir nueva página**, crea y publica:

| Página | Contenido mínimo |
| --- | --- |
| Inicio | Bloque **Portada** con título, frase y botón «Pide información»; tres columnas con los servicios principales; bloque de **últimas entradas** |
| Quiénes somos | Imagen, presentación del proyecto, misión y lista de valores |
| Servicios | Un encabezado y un párrafo por servicio, y un botón a Contacto |
| Noticias | Vacía: mostrará las entradas |
| Contacto | Formulario, datos de contacto y mapa (Parte 5) |
| Aviso legal | Indica que es un proyecto ficticio de prácticas del ciclo SMR |
| Política de privacidad | Qué datos recoge el formulario y para qué |

Los textos los escribes tú. Las imágenes deben ser propias o de bancos libres (Pexels, Unsplash, Pixabay), con su origen anotado en la memoria. Recuerda que el plan gratuito tiene 1 GB de espacio, así que usa imágenes de menos de 300 KB.

**2. Portada estática.** En **Ajustes → Lectura**, elige que la página de inicio muestre **una página estática**: portada «Inicio» y página de entradas «Noticias».

**3. Menú.** En **Apariencia → Editor → Navegación**, deja en el menú principal: Inicio, Quiénes somos, Servicios, Noticias y Contacto, en ese orden.

**4. Pie.** En **Apariencia → Editor**, edita el pie («Footer») para que incluya:

- Dirección, teléfono, correo y horario ficticios.
- Enlaces a Aviso legal y Política de privacidad.
- El texto «Sitio de prácticas del ciclo SMR, proyecto ficticio».

El texto «Creado con WordPress.com» del pie no se puede quitar en el plan gratuito.

**Captura 4:** la portada completa y el menú desplegado en vista móvil.

## Parte 5. Entradas, formulario, mapa y usuarios

Esta parte completa el sitio con contenido dinámico y lo prepara para la revisión.

**1. Entradas.** Crea dos categorías (por ejemplo, «Novedades del proyecto» y «Consejos técnicos») y publica al menos tres entradas. Cada una con categoría, dos etiquetas e **imagen destacada**.

**2. Formulario de contacto.** En la página Contacto, añade el bloque **Formulario** (escribe `/formulario`) y elige la plantilla de contacto. Debe pedir nombre, correo, asunto y mensaje, y llevar una casilla de aceptación de la política de privacidad. Este bloque funciona en todos los planes, también en el gratuito, y no necesita ningún plugin. Los mensajes llegan a tu correo y a **Comentarios → Respuestas del formulario**.

**3. Mapa.** Añade el bloque **Mapa** con la dirección ficticia del proyecto. Si tu plan no lo permite, escribe la dirección y añade un botón «Ver en el mapa» que enlace a OpenStreetMap. En el plan gratuito no se pueden pegar mapas con código `<iframe>`, porque las etiquetas iframe requieren un plan de pago ([ayuda de WordPress.com](https://wordpress.com/support/wordpress-editor/blocks/custom-html-block/)).

**4. Usuarios.** En **Usuarios → Todos los usuarios → Añadir un miembro del equipo**, invita:

- A la profesora, con el correo que te indique, y rol **Editor**.
- A una compañera o compañero de clase con rol **Autor**, que publicará una de las tres entradas.

La persona invitada recibe un correo y debe aceptar la invitación con su propia cuenta de WordPress.com ([guía de invitaciones](https://wordpress.com/es/support/invitar-personas/)).

**5. Publicar.** En **Ajustes → Generales → Privacidad**, pon el sitio en **Público** y marca la opción para disuadir a los motores de búsqueda.

**Captura 5:** la página Contacto con el formulario y el mapa, y la lista de usuarios con sus roles.

**Comprobación final**

- [ ] El sitio tiene las siete páginas y el menú con cinco enlaces.
- [ ] La portada es la página Inicio y las entradas aparecen en Noticias.
- [ ] Hay tres entradas con categoría, etiquetas e imagen destacada.
- [ ] El formulario envía un mensaje de prueba que llega a tu correo.
- [ ] El pie muestra el contacto, los enlaces legales y el aviso de proyecto ficticio.
- [ ] La profesora ha aceptado la invitación como Editora.
- [ ] El sitio se ve bien en el móvil.

## Diferencias entre WordPress.com gratuito y WordPress en AWS

El contenido del sitio es el mismo en las dos prácticas. Lo que cambia es quién administra el servidor y, por tanto, qué se puede tocar. Al terminar la práctica de AWS, la memoria debe incluir esta comparación con tus propias palabras.

| Aspecto | WordPress.com (plan gratuito) | WordPress en AWS (servidor propio) |
| --- | --- | --- |
| Instalación | Ninguna: el sitio ya está listo | Instalas tú Apache, PHP, MariaDB y WordPress |
| Dirección | `nombre.wordpress.com` | IP elástica de la instancia (o dominio propio) |
| Plantillas | Solo las gratuitas del catálogo | Cualquiera, también subidas como `.zip` |
| Plugins | No se pueden instalar | Cualquiera del directorio oficial |
| Formulario | Bloque Formulario incluido | Plugin, por ejemplo Contact Form 7 |
| Mapa con iframe | No permitido | Permitido con el bloque HTML personalizado |
| CSS personalizado | No disponible | Disponible |
| Espacio | 1 GB | El disco de la instancia (10 GB en la práctica) |
| Base de datos y copias | Las gestiona WordPress.com | Las gestionas tú (`mysqldump`, exportar) |
| Coste | Gratis | Crédito del Learner Lab |

Fuentes de las limitaciones del plan gratuito: [precios de WordPress.com](https://wordpress.com/pricing/), [CSS](https://wordpress.com/support/editing-css/css-support/) y [bloque HTML personalizado](https://wordpress.com/support/wordpress-editor/blocks/custom-html-block/).


- PLa ficha del Proyecto Intermodular ya entregada: nombre, finalidad, público, secciones principales y colores.
**Entregables:** dirección del sitio (`nombre.wordpress.com`), invitación a la profesora como Editora y una memoria breve con una captura por cada parte.
