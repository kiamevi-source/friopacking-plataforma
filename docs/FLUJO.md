# Flujo de la Plataforma Unificada · FrioPacking

**El mapa visual está en [`docs/flujo.html`](./flujo.html).** Ese archivo es la
fuente de verdad: los datos del mapa viven en el bloque `const MAPA` que está al
inicio del `<script>`. Si cambia el flujo, se edita ahí, en el **mismo commit**
que el código. Este documento es la letra chica que no cabe en el dibujo.

Última revisión: **7 de diciembre de 2026**

---

## 1. La regla de oro

La información base del proyecto la crea y edita **solo Gerencia**. Supervisor y
Contratas la leen. Cada app es dueña de una instancia de Supabase y todo lo
demás que toca es lectura o sincronización.

| Apodo | Ref de Supabase | App dueña |
|---|---|---|
| PMO / Gerencia | `vsploxglutkbeokumunp` | `app-live` |
| Supervisor | `iiceeajjmugtuzcfqggs` | `app-sup` |
| Contratas | `uijuokwcsvnlzxoyvrcj` | `app-contratas` |

La entrada es única: `index.html` muestra el selector, hace el login contra la
instancia que corresponde y abre la app en un iframe.

- **Valorización: formato único y fecha de corte.** La carga mensual sigue siendo
  un Excel que sube Gerencia, pero ahora hay un **formato propio descargable**
  (botón «Plantilla»: hojas `Valorización` y `Cobranza` con los encabezados que
  el importador entiende) y el importador **valida antes de reemplazar**: los
  montos que llegan como texto se muestran como error y **bloquean** la
  importación (entrarían en blanco); las fechas en texto («Sin Factura»), los
  códigos que no cruzan con una obra, los cobros repetidos y las filas de título
  sin montos salen como aviso. Se sigue aceptando el libro «Estado de
  Proyección» de siempre (hojas `Data` y `Proyectos Pendientes`). Al importar se
  elige **periodo (AAAA-MM) y fecha de corte**, que se guardan en
  `valorizacion_lineas.fecha_corte` y `valorizacion_cobros.fecha_corte` y se
  muestran en la cabecera del módulo. Sigue siendo reemplazo total del periodo.
  **(9-nov-2026)** El periodo y el corte se proponen **desde el propio libro**
  («…facturar en Noviembre 2026», «al 02 de Noviembre del 2026» o «NOV 2026» en
  el nombre del archivo); solo si no se detecta se usa la fecha de hoy.
  **Gotcha:** en el «Estado de Proyección» la columna `Saldo pendiente` es
  Presupuesto+IGV − Pagado, y `pagado` = facturado con IGV: es lo que **falta
  facturar del contrato (con IGV)**, no cuentas por cobrar. Por eso el módulo lo
  muestra como «Por facturar (con IGV)» (`valorizacion_cobros.saldo_pendiente`,
  y `proyectos.fin_por_cobrar` / `fin_cobranza='Por facturar'` en las tarjetas).
  El Excel no trae cobranza real.
  **Historial (9-nov-2026):** importar ya **no borra los otros meses**: solo
  reemplaza el periodo elegido. El módulo trae todos los periodos (paginado de a
  1000) y tiene selector de mes + gráfico «Evolución mensual». Se recargaron ene,
  mar, abr, may, jun, ago y nov-2026 desde los Excel (jul, set y oct no estaban).
  Las tarjetas de proyecto (`proyectos.fin_*`) solo se reescriben al ver el
  **último** mes. Lectura nueva del libro:
  - hoja **Resumen** → columna «Comentarios» = motivo por el que no se factura;
    se pega en `valorizacion_lineas.comentario` por cliente + estado (+ supervisor)
    y alimenta el panel «Qué frena la facturación».
  - **Adicionales** (`Tipo de V.` = Adicional) ya entran a `valorizacion_cobros`
    y se muestran aparte («Adicionales por facturar»). Libros sin esa columna
    (may-2026): es adicional si su código difiere del de «Proyecto».
  - libros ene–jun traen «Importe» en vez de «Valorización Proyectada»; el de
    nov trae «Valorización Real» en vez de «Valorización». Ambos se aceptan.
  - `proyectos.fin_pct_facturado` (nuevo, 0–1) = facturado / presupuesto del
    contrato por código; las tarjetas muestran «Fact. X% · Av. Y%» (rojo si el
    avance físico supera al facturado en 20+ puntos) y el módulo lista esas obras
    en «Facturación atrasada vs avance».

## 2. Sincronizaciones automáticas

| Job | Dónde corre | Cada | Qué mueve |
|---|---|---|---|
| `sync_reportes_from_supervisor` | PMO | 2 min | Reportes nuevos **y corregidos** de Supervisor hacia PMO (desde el 9-nov-2026 actualiza la fila de PMO del mismo día y obra; marca = `greatest(created_at, updated_at)` del origen; fila por fila, un rechazo no tumba el lote; respaldo previo en `reportes_backup_20261109`) |
| `espejo_reportes_to_supervisor` | PMO | 2 min | Reportes que entran por el netlify viejo hacia Supervisor |
| `push_accesos_to_supervisor` | PMO | 5 min | Quién puede reportar en cada obra |
| `sync_reportes_from_pmo` | Supervisor | 2 min | Jalador anterior de reportes desde PMO |
| `sync_equipos_sharepoint` | Supervisor | 15 min | Llama a la función `sync-equipos-sharepoint`: lee el Excel de importaciones de SharePoint y actualiza `equipos_pmo` |
| `enviar_alertas_correo` | Supervisor | 5 min | Llama a la función `enviar-alertas-correo`: manda por Microsoft 365 las alertas de restricciones pendientes |
| `cleanup_http_responses` | PMO y Supervisor | 30 min | Limpia respuestas HTTP acumuladas |

La instancia Contratas no tiene tareas programadas: se conecta en vivo a PMO.

## 3. Lo que hay que tener presente

- **El reporte diario tiene dos orígenes.** El netlify viejo
  `pmo-grupofriopacking` sigue vivo y escribe directo en `reportes` de PMO. Manda
  el código de obra vacío y el destino tiene índice único por código y fecha, así
  que el espejo resuelve el código por nombre de obra.
- **`friopackingpmo.vercel.app` no puede escribir en `proyectos`.** Desde el 9 de
  noviembre de 2026 el trigger `trg_bloquear_netlify_viejo` ignora sus escrituras,
  igual que las del netlify viejo. Su `base_datos_pmo.html` empujaba su copia local
  y recreó obras borradas el 21 de octubre. Sigue pudiendo escribir en `usuarios`
  y `reportes` hasta que se pause el proyecto `friopacking.pmo` en Vercel.
- **Hay dos caminos haciendo Gerencia hacia Supervisor.** El espejo
  `espejo_reportes_to_supervisor` y el jalador anterior `sync_reportes_from_pmo`,
  los dos cada 2 minutos. Vale consolidarlos en uno.
- **Los planos viven en la app de Ingeniería, no en la plataforma.** La pestaña
  «Planos» del Supervisor (`app-sup/planos-supervisor.html`, en un marco) lee en
  vivo **Seguimiento de Planos** (repo `thaliab-dot/SEGUIMIENTO-DE-PLANOS`,
  Supabase propio `qkgwvzxtdobgyjvwkhrk`, tabla única `documentos`) con su llave
  pública, filtra por código de obra (`proyectos.pry` = `cod_proyecto`) y no
  copia nada. «Requerir plano» abre su página con `?nueva=1&proyecto=&nombre=`.
  Ese prellenado necesita el PR #1 en su repo; sin él la página abre igual, vacía.
  Las tareas del Gantt se leen de `tareas_gantt` para avisar qué tarea arranca sin
  plano aprobado (por palabras del nombre: es un estimado). El service worker ya
  no guarda en caché ninguna instancia de Supabase (v37).
- **Sin señal el reporte no se pierde.** La app de campo guarda en el navegador,
  con las fotos en IndexedDB, y reintenta al volver la conexión.
- **Los equipos se leen solos desde SharePoint (desde el 20 de octubre de 2026).**
  El Excel `IMPORTACION-X1-MLUJAN-2026.xlsx` (hoja «NISIRA FP», OneDrive de
  sistemas@friopacking.pe, carpeta Importaciones/IMPORTACIONES/DASHBOARD 2026) lo
  lee la función `sync-equipos-sharepoint` de la instancia Supervisor cada 15 min
  (`pg_cron`). Si el archivo no cambió (mismo eTag) no descarga nada. Usa las
  mismas reglas del importador de Gerencia (`parse.js` es copia de
  `_eqParseRows`/`_eqValidarImport`: si cambias una, cambia la otra), guarda las
  fechas como dd/mm/yyyy, registra el historial en `equipos_cambios` con origen
  `sharepoint`, no borra órdenes que salen del archivo y deja el resultado en
  `equipos_sync_log` (lo muestra el chip «🔗 SharePoint» del módulo Equipos).
  Necesita una app de Microsoft Entra con permiso de solo lectura al archivo:
  secretos `MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET` en la función. Sin
  ellos responde «sin_credenciales» y no toca nada. Si el archivo se mueve,
  cambian `SP_DRIVE_ID`/`SP_ITEM_ID`.
- **Importar a mano sigue funcionando como respaldo.** El puente de Gerencia
  escribe en `equipos_pmo` después de cada importación.
- **Las obras nuevas entran desde NISIRA, por ahora a mano.** Desde el 15 de
  septiembre de 2026, Claude lee la Orden de Proyectos de NISIRA (la lista
  `lst_orden_proyectos` y la cabecera «Datos Generales» de `edt_orden_proyectos`)
  por escritorio remoto. La usuaria aprueba cada ficha antes de insertarla en
  `proyectos` de PMO. Más adelante TI lo va a automatizar. La regla es una sola
  dirección, de NISIRA hacia la plataforma.
  - Alcance: solo la serie PRY, años 2025 y 2026, con estado NISIRA «Pendiente».
    Un PRY es nuevo si su código no está en `proyectos.cod_proyecto` ni dentro
    de ningún arreglo jsonb `proyectos.codigos`.
  - Mapeo: `nombre` = nombre corto «CLIENTE + SEDE» que elige la usuaria;
    `estado` = `'Por Iniciar'`; `supervisor` = «Responsable» de NISIRA y
    `supervisor_email` sale de `supervisores_equipo`; `departamento`,
    `provincia`, `distrito` y `direccion` salen del Ubigeo y de «Dirección
    Proyecto»; `zona` se deriva del departamento (Áncash = CENTRO);
    `fecha_ini_contractual` y `fecha_fin_contractual` = Fecha Programada de
    inicio y fin; `venta` = V.Venta tal cual, en la moneda de NISIRA;
    `categoria` = Rubro.
  - Columnas nuevas en `proyectos` (13): `cliente_ruc`, `cliente_razon_social`,
    `cliente_direccion`, `moneda`, `vendedor`, `cotizacion`, `cotizacion_fecha`,
    `refrigerante`, `sucursal`, `fecha_orden`, `ppto_costo`, `ppto_margen`,
    `costo_std_planificado`. Las obras que ya existían se van a completar con
    estos campos.
  - Las tablas `nisira_*` de la instancia Supervisor siguen con cero filas: esta
    entrada no las usa.
  - Una obra puede tener **varios PRY**. Antes de crear una ficha se cruza con
    `valorizacion_lineas` (trae el supervisor real y el avance por código) y con
    `reportes`: si el PRY es parte de una obra que ya existe, entra como código
    más en `proyectos.codigos` y la `venta` pasa a ser la suma. Si la obra ya
    terminó, entra como Cerrado.
  - Los 13 campos de NISIRA se ven y se editan en la ficha del proyecto de
    Gerencia, grupo «Datos de NISIRA».
- **Licitaciones se arma desde el presupuesto de Supervisor.** Gerencia lee
  `v_partidas_licitables` de la instancia Supervisor y agrupa las partidas por
  rubro y partida, para mandar un rubro entero a licitar. En obras cargadas
  desde NISIRA el código de partida es la EDT (`0003.001.002.014`) y el monto
  viene en dólares. **Los «Servicios generales» no se licitan** (fletes,
  viáticos, alquiler de grúas y andamios, transporte): la vista los deja fuera
  aunque NISIRA los marque SER. Lo que sí queda es todo el trabajo de obra,
  incluidos pintura, arenado, limpieza, presurizado y puesta en marcha.
- **Se invita a cuentas reales del portal.** El cockpit lista las empresas de
  `contratas_cuentas` (instancia Contratas) con la función
  `contratistas_para_licitar()` (security definer: la tabla no es legible sin
  sesión) y cruza por nombre y alias con `portafolio_servicios` para mostrar
  especialidad y obras previas. Ya no se inventan correos
  `@contratista.friopacking.com`: una invitación a un correo sin cuenta sale
  marcada «Sin cuenta» porque nadie la verá.
- **Archivos de licitación en el bucket privado `lic-expediente` (PMO).**
  Expediente (`lic_documentos.path`), planos por revisión
  (`lic_plano_versiones.path`) y adjuntos de la oferta (`lic_ofertas.adjuntos`,
  jsonb). Rutas `<licitacion_id>/expediente|planos|ofertas/…`. Se abren con link
  firmado de una hora; el enlace público no funciona. El bucket viejo
  `lic-docs` (público) solo guarda el PDF de requisitos SSOMA.
- **El contratista se entera dentro del portal, sin correos.** Solo ve
  licitaciones desde «Publicada». `lic_invitados.visto_at` marca su última
  visita; lo que Gerencia registra después en `lic_eventos` (documento, plano,
  revisión, adenda, respuesta, cambio de estado, adjudicación) aparece como
  novedad y como contador en el menú. El cockpit muestra «Vista · fecha» por
  invitado. Consultas y ofertas se aceptan solo con la licitación abierta y
  hasta el final del día de `fecha_limite`; la oferta se puede corregir hasta
  ese momento.
- **El portal entra a licitaciones solo por la función `lic-portal` (PMO).**
  Desde el 21 de septiembre de 2026 el portal ya no lee ni escribe las tablas
  `lic_*` con la llave pública de Gerencia. Llama a la Edge Function
  `lic-portal` con el token de su sesión de Contratas; la función lo valida
  contra `/auth/v1/user` de Contratas, toma el correo y devuelve **solo lo de
  ese contratista**: sus invitaciones, el expediente de las licitaciones donde
  está invitado, su oferta, las consultas públicas o propias (las de otros
  nunca) y sus contratos y requisitos. Si la licitación se adjudicó a otra
  empresa, solo sabe que existe, sin nombre ni monto. La oferta se guarda con
  `lic_portal_guardar_oferta` (solo `service_role`): una sola oferta por
  invitado, el total lo calcula el servidor con las cantidades de las
  partidas y el cierre se valida en hora de Lima. Los adjuntos se suben con un
  link firmado a la carpeta `<licitacion_id>/ofertas/<correo>/` que decide el
  servidor; solo se pueden descargar los propios y el expediente.
- **El supervisor arma la licitación por la función `lic-supervisor` (PMO).**
  La pantalla es `app-sup/licitaciones-supervisor.html`, que se abre en la
  pestaña «Licitaciones» del Supervisor dentro de un marco con la obra elegida
  (usa `sbTokenVigente()` del shell). El service worker solo guarda el shell
  como copia sin señal: esa página siempre va a la red.
  Desde el 21 de septiembre de 2026 el flujo es: el supervisor crea el borrador
  desde app-sup (partidas del presupuesto, especificación, adjuntos y
  contratistas sugeridos) y lo envía a Gerencia (`Por aprobar`); Gerencia
  aprueba y publica, o lo devuelve (`Observada`). La función valida el token
  de la instancia Supervisor contra su `/auth/v1/user` y el acceso a la obra en
  `PMO.proyecto_accesos` (o los 4 administradores). Solo edita borradores
  propios (`origen = 'supervisor'`, `Borrador`/`Observada`). El precio base
  (`pu_base` = costo de mano de obra ÷ cantidad) y el código `LIC-AAAA-NNNN`
  los pone el servidor con `lic_sup_guardar` (solo `service_role`). Los
  sugeridos van a `lic_invitados` con estado `Sugerido` y el portal no los ve
  hasta que Gerencia los invite. El código fuente de ambas funciones está en
  `supabase/functions/`.
  **Cambio del 20 de octubre de 2026 (Kiara):** la pestaña abre en la **lista de
  partidas licitables** con el estado de cada una (Por licitar → En borrador →
  Invitadas → En evaluación → Adjudicada, calculado de `lic_licitaciones` +
  `lic_invitados`); se marcan y «Licitar» abre el borrador con ellas. Los
  contratistas que elige el supervisor quedan **`Invitado`** (con `invitado_at`),
  ya no `Sugerido`: `lic_sup_guardar` los reescribe solo mientras la licitación
  es Borrador/Observada. El portal sigue sin mostrarla hasta que se publica
  (`OCULTAS` en `lic-portal`). La lista repetida de partidas de la pestaña
  «Contratas» de app-sup se quitó (era lectura de `tareas_gantt` categoría
  LICITACION con estado editable que nadie usaba).
  Mismo día, para que licitar sea más corto: el nombre se arma solo con los
  rubros marcados; la especialidad se elige entre alternativas (varias a la vez,
  sugeridas por el rubro de NISIRA); las especificaciones vacías se copian de la
  última licitación con la misma partida (acción nueva `especificaciones` de
  `lic-supervisor`, solo texto); «Invitar contratistas» ordena primero a quienes
  ya hicieron esa especialidad (`PMO.portafolio_servicios` «Contratado») con su
  puntaje (`PMO.evaluacion_contratistas`), ambas de solo lectura; «Planos de
  Ingeniería» lee Seguimiento de Planos (instancia de Ingeniería
  `qkgwvzxtdobgyjvwkhrk`, `documentos` + bucket `entregables`) y **copia** el
  archivo al expediente (`lic-expediente`) con la acción `subir` de siempre; y
  avisa las partidas por licitar que empiezan en el cronograma en ≤ 15 días
  (`v_gantt_supervisor`).
- **Servicios como fuente de contratos ya firmados (20 de octubre de 2026).**
  Si una partida no tiene licitación en el sistema, app-sup (pestaña
  Licitaciones y etiquetas del reporte diario) busca en
  `PMO.portafolio_servicios` («Contratado») un contrato de su obra y
  especialidad: «Contratada · X» o «Contratada en parte» (lotes 1/2). Las
  obras civiles se separan por tipo (tierras, zapatas, muro de contención,
  sanitarios, losa). Solo lectura: no copia nada a `lic_*`. Regla (igual al
  cruce revisado con Kiara): «EEMM» = montaje de equipos y «Mecánica» =
  tuberías y puesta en marcha (Mecánica cubre equipos solo si no hay EEMM);
  «Instalación electromecánica» = mecánica + eléctrico (+ equipos/aislamiento
  si no se contrataron aparte). Auditado en todas las obras el 20-oct.
- **El supervisor asigna la contrata de cada partida (20 de octubre de 2026).**
  Tabla nueva `Supervisor.partida_contratista` (una fila por `presupuesto_id`,
  RLS con `tiene_acceso(cod_proyecto)`, escribe app-sup desde Licitaciones →
  «Asignar contrata»). Manda sobre la sugerencia de Servicios porque una contrata
  puede hacer varias especialidades. `contratista = '(ninguna)'` = «no está
  contratada» (quita la sugerencia y deja la partida por licitar). Las
  sugerencias se muestran como «Sugerida» y no cuentan como adjudicadas.
- **Gerencia ve lo mismo que el supervisor: pestaña «Partidas» (20 de octubre de 2026).**
  En la ficha de la obra (`index.legacy.html`, `W.renderModalPartidas`) se lee de
  Supervisor con llave pública `v_gantt_supervisor` (unidad, ejecutado, costo),
  `v_partida_contratista` (vista de solo lectura de la asignación) y
  `v_partidas_licitables`/`presupuestos`; de PMO `portafolio_servicios` y `lic_*`.
  Avance ponderado por costo y contrata por partida (Contratada / en licitación /
  Sugerida / Por licitar), un código a la vez (obra y adicionales por separado).
- **Adjudicar crea la contrata en Servicios (20 de octubre de 2026).** Trigger
  `trg_lic_adjudicacion_a_servicios` en `PMO.lic_adjudicaciones` (AFTER INSERT):
  completa la fila de `portafolio_servicios` de esa obra + especialidad que no
  estaba contratada, o crea una (`Contratado`, `Por Iniciar`, supervisor de la
  obra). No duplica si la misma contrata ya figura. Así aparece sola en la
  pestaña Contratas, en el selector del reporte diario y en el portal.
- **Gerencia entra con sesión y licitaciones queda cerrada sin ella (12 de
  octubre de 2026).** `app-live/js/auth.js` va en `index.html`, `index.legacy.html`
  y los módulos: sin sesión manda al login del portal (`/#gerencia`) y en toda
  llamada a PMO cambia la llave pública por el token de la persona. Las tablas
  `lic_*`, la vista `v_lic_kpis` y los buckets `lic-expediente` y `lic-docs` ya
  no aceptan la llave pública: solo personas de la lista blanca
  `ger_usuarios` (función `es_gerencia()`). Supervisor y portal siguen entrando
  por sus funciones `lic-supervisor` y `lic-portal`, que usan `service_role`.
  Quien opera en el cockpit queda registrado con su nombre (eventos,
  aprobación, negociación), ya no como «Carlos Vega». Para dar acceso a
  alguien nuevo: crear la cuenta en PMO y agregar su correo a `ger_usuarios`.
  Las presentaciones `presentacion_friopacking_*.html` siguen sin login.
- **Licitaciones de Gerencia simplificada (12 de octubre de 2026).** Gerencia ya
  no crea licitaciones: las arma el supervisor. `app-live/modulos/licitaciones.html`
  es una bandeja por etapa (Por aprobar, Recibiendo ofertas, Por adjudicar, En
  manos del supervisor, Cerradas) y un detalle en 4 pasos: Revisión (aprobar y
  publicar con fecha límite, devolver, quitar partidas, invitar), Ofertas
  (consultas, avisos, prórroga, cerrar recepción), Evaluación (ofertas ordenadas
  por monto final, comparación por partida, pedir mejora, adjudicar, desierta) y
  Adjudicada (contrato y facturas). Los valores de `lic_licitaciones.estado` no
  cambiaron (los usan el portal, el supervisor y `v_lic_kpis`); la pantalla solo
  los agrupa. Ya no se usan los pesos de evaluación ni los estados manuales
  «Invitaciones»/«Ofertas»/«Contratada». La pantalla anterior queda en
  `licitaciones-clasico.html` (enlace «Vista anterior»).
- **Partidas licitables: una fila por partida (12 de octubre de 2026).** Una obra
  puede tener varias órdenes de NISIRA (PRY + adicionales PRD/VSR) y cada una
  numera desde 0001. `v_partidas_licitables` (Supervisor) busca el título de la
  partida dentro de la misma orden (`import_batch`) y expone la columna `orden`.
  Antes duplicaba filas y mezclaba nombres entre órdenes.
- **La adjudicación guarda `email` y `licitacion_codigo`.** Sin eso el ganador
  no veía su contrato en «Mis contratos».
- **El módulo «Costos» del Supervisor se retiró (29 de septiembre de 2026).** Era
  la pantalla donde se importaba el presupuesto desde un Excel de propuesta
  económica. El presupuesto entra ahora desde la Orden de Proyectos de NISIRA.
  La tabla `presupuestos` no se tocó: la sigue leyendo Licitaciones por
  `v_partidas_licitables`, y con ella el estado de licitación por partida
  (acción `estados` de `lic-supervisor`), que queda disponible para la pantalla
  que lo necesite.
- **Levantamiento de observaciones: cinco estados y bitácora.** Restricciones,
  punch list y observaciones viven en `pendientes` de la instancia Supervisor.
  **Todo es una observación**: ya no hay tres tipos. Las que impiden avanzar se
  marcan con `restriccion = true` (casilla «Genera restricción» en el alta, en
  el recorrido y en la ficha, con su filtro en «Filtros»); «punch list» pasó
  a ser el origen, no un tipo. La pantalla abre con un resumen por zona (una
  tarjeta por zona con lo que falta levantar); las zonas se agrupan sin
  distinguir mayúsculas, tildes ni espacios, y se unifican en lote con
  «Cambiar zona». El ciclo es Abierta → En proceso → Por validar →
  Cerrada, más «No aplica»;
  el cierre lo da el supervisor (desde cualquier estado) y queda firmado en
  `validado_por`. «No aplica» sale del % levantado. Una observación se marca
  urgente sola a los 30 días vencida, o con impacto alto ya vencida, y el
  supervisor puede forzarla. Reprogramar exige motivo y suma
  `reprogramaciones`. Cada cambio se escribe en `pendientes_historial`
  (tabla nueva) y se puede deshacer. Columnas nuevas: `urgente`, `causa`,
  `fuera_alcance`, `requiere_cotizacion`, `reprogramaciones`, `validado_por`,
  `validado_at`, `ubicacion`, `plano_x`, `plano_y`. Entran a mano
  o importadas desde un Excel (`origen = 'excel'`). No hay plantilla obligatoria:
  cada obra usa su formato. El importador elige la hoja y la fila de encabezado
  que mejor reconoce y asigna cada columna por palabras completas, tolerando
  una letra de errata; si dos columnas compiten, una vacía nunca gana. Las
  columnas que no calzan se guardan en la descripción como «Encabezado: valor».
  Sin columna de estado, el estado sale del % de avance (100 = cerrada). Sin
  columna de tipo, «punch list» en el nombre o el título del archivo lo marca
  como punch. Solo se omiten las filas que ya están en la obra (mismo título y
  categoría) o que son idénticas a otra del archivo; al reimportar el mismo
  cuadro se actualizan estado, fecha, responsable e impacto de las que ya
  están, en vez de duplicarlas. Valores guardados: tipo `restriccion` /
  `punch` / `observacion`, impacto `alto` / `medio` / `bajo`, estado
  `abierta` / `en_proceso` / `por_validar` / `cerrada` / `no_aplica`.
- **Repetidas y textos ordenados.** Al importar, cada fila nueva se compara con
  lo que ya tiene la obra y con las otras filas del archivo: si habla de lo mismo
  (títulos muy parecidos, o parecidos en la misma zona) no se importa salvo que
  el supervisor marque «Importar igual». Los textos en MAYÚSCULAS pasan a
  minúsculas con inicial mayúscula (respetando siglas) y la zona toma el nombre
  que ya usa la obra. Para lo ya cargado está «Ordenar zonas y textos» (menú ⋯):
  unifica zonas escritas distinto (también la zona con QR), ordena mayúsculas y
  pasa las repetidas a «No aplica» con referencia a la que se queda; no borra y
  se puede deshacer.
- **Modo recorrido.** Para registrar caminando la obra: se dicta por voz (motor
  del navegador, es-PE) o se escribe, se elige área, tipo e impacto, y cada una
  se guarda con `origen = 'recorrido'` y fecha objetivo según el impacto
  (alto 2 días, medio 7, bajo 15). Si en lo dictado se nombra una zona que la obra ya usa
  («Sala de máquinas, falta sello…», también «túnel tres» = «Túnel 3»), o se dice
  «zona X,» al inicio, la observación se guarda en esa zona y la zona sale del
  título; elegir la zona a mano manda sobre lo detectado. Al abrir la obra, un aviso resume urgentes,
  lo que vence hoy y lo que espera conformidad.
- **QR por zona, sin plano.** Cada obra se divide en zonas con nombre (tabla
  `obra_zonas` de Supervisor, única por obra y nombre). Desde «Zonas y QR» se
  crean, se renombran y se imprime una hoja A4 con seis etiquetas por página.
  El QR lleva solo el id: `app-sup/?zona=ID`. Al escanearlo, la app pide sesión
  si hace falta, abre la obra (solo si la cuenta tiene acceso), va a
  Levantamiento de observaciones y filtra por la zona, con un botón para
  registrar ahí mismo. La zona se enlaza con las observaciones por
  `pendientes.categoria`; renombrarla cambia también ese campo y el QR impreso
  sigue sirviendo. Borrar la zona deja el QR sin destino. El plano sigue
  disponible, pero ya no es necesario para ubicar.
- **El responsable se puede elegir del banco de contratistas.** La app de campo
  lee `portafolio_servicios` de PMO solo para sugerir nombres; el banco sigue
  siendo de Gerencia.
- **Ubicación en el plano.** El plano general de la obra se sube una vez como
  imagen al bucket `planos` (público) y queda registrado en la tabla `planos`
  de Supervisor. Cada observación guarda su punto en `plano_x` / `plano_y`, en
  porcentaje, así que sirve en cualquier pantalla. GOTCHA: la subida NO puede
  llevar la cabecera `x-upsert`; el bucket solo tiene política de INSERT para
  `anon`, y el upsert exige UPDATE y SELECT. Cada plano sube con nombre único.
  Lo mismo vale para `reporte-fotos` (fotos y firma del reporte diario) y
  `avance-fotos`: llevaban `x-upsert` y por eso ninguna foto subía desde julio;
  se quitó el 3-dic-2026. En los reintentos, «Duplicate» cuenta como subida.
- **De la obra al negocio.** Cuando el supervisor marca una observación «fuera
  de alcance», la app-sup crea un **adicional** en PMO (`adicionales`) para que
  Comercial lo cotice; si la marca es «requiere cotización», crea un
  **requerimiento** (`requerimientos_compra`) para Compras o Licitaciones. La
  observación guarda el id (`adicional_id`, `requerimiento_id`) y al desmarcar
  se retira el pedido. Es la única escritura de Supervisor hacia PMO, y solo
  crea pedidos: nunca toca la información base del proyecto. Desde el 16 de
  septiembre de 2026 va **solo** por las funciones `obs_pedido_solicitar` y
  `obs_pedido_retirar` (security definer en PMO): validan que la obra exista,
  no duplican (una observación = un pedido) y no borran un pedido que ya salió
  de «solicitado»; en ese caso avisan al supervisor. Las tablas quedaron de solo
  lectura para anon, salvo el `estado` que cambia Gerencia. «Deshacer» sobre
  una marca vuelve a pedir o retirar el pedido.
- **El pago espera a que la obra quede limpia.** El portal de Contratas lee
  (solo lectura) las observaciones abiertas de la instancia Supervisor que
  calzan con los alias de esa contrata (palabra completa; los alias de menos de
  3 letras no cuentan). Si tiene urgentes sin levantar **en la obra que
  factura**, esa factura entra como `estado_revision = 'en_espera'` y el portal
  se lo explica antes de registrarla. «Hoy» se calcula en hora local. Gerencia ve esas facturas retenidas en el
  módulo de Observaciones y puede liberarlas de a una.
- **La contratista ve y responde sus observaciones.** El portal de Contratas
  tiene la sección «Observaciones de obra»: lee de `pendientes` (instancia
  Supervisor) las que tienen como responsable a su empresa o a uno de sus
  alias, comparando por palabra completa. Puede escribir el plan de acción y
  avisar «La estoy trabajando» (→ En proceso) o «Ya la levanté» (→ Por validar).
  Escribe **solo** por la función `contrata_avisa_pendiente` (security
  definer), que no deja cerrar, reabrir ni tocar fecha o responsable, guarda el
  aviso en `aviso_contrata` / `aviso_contrata_at` y deja constancia en
  `pendientes_historial`. El supervisor ve el aviso en la ficha y da la
  conformidad.
- **Quién escribe en las tablas de observaciones** (instancia Supervisor, desde
  el 16 de septiembre de 2026). La lectura sigue abierta: Gerencia y Contratas
  leen con la clave anónima. Escribir en `pendientes` y `obra_zonas` exige
  sesión y `tiene_acceso(cod_proyecto)`, igual que `reportes`. La clave anónima
  solo puede cambiar `pendientes.postventa` (Gerencia, al cerrar una obra) y
  agregar líneas a `pendientes_historial`, que no se editan ni se borran. La
  contratista escribe solo por `contrata_avisa_pendiente`. Pendiente: en PMO,
  `adicionales` y `requerimientos_compra` siguen abiertas porque el supervisor
  borra ahí con la clave anónima al desmarcar; necesitan una función propia.
- **Reimportar el Excel no pisa lo decidido en obra.** El estado solo avanza;
  lo que el Excel da por cerrado pasa a «Por validar»; lo cerrado, por validar o
  «No aplica» en la app no se toca; la fecha no reemplaza una reprogramación con
  motivo; responsable e impacto solo llenan vacíos. Si la carga de la obra
  falla, la app muestra el error y no deja importar ni registrar (evita
  duplicar la obra completa).
- **La sesión del supervisor se renueva sola** con `sb_refresh` antes de vencer
  y ante un 401, así un recorrido largo no falla a la hora de haber entrado.
- **Estados libres para el supervisor.** Desde el 16 de septiembre de 2026 se
  puede pasar de cualquier estado a cualquier otro, también en lote (con
  confirmación y deshacer). Quien cierra queda como conformidad
  (`validado_por`, `validado_at`) con la fecha del día.
- **Eliminar.** Desde la ficha (⋯ → Eliminar) o en lote, quien tiene acceso a
  la obra puede borrar observaciones cargadas por error. Se pide confirmación,
  se borra el historial (en cascada), no se puede deshacer, y antes se retiran
  por `obs_pedido_retirar` los pedidos en Gerencia que nadie empezó a trabajar.
- **Consolidado en Gerencia.** `app-live/modulos/observaciones.html` junta todas
  las obras: pendientes, urgentes, avance y costo estimado (lee `pendientes` de
  Supervisor), más los adicionales y requerimientos de PMO, cuyo estado se
  cambia desde ahí. También agrupa por responsable (insumo para la evaluación de
  contratistas) y muestra lo que se repite en dos o más obras. Al cerrarse una
  obra, desde ahí se pasan sus observaciones abiertas a **postventa**
  (`pendientes.postventa`), sin perderlas.
- **Lo que sale hacia el cliente.** Desde la misma pantalla se genera el acta de
  recepción (provisional o definitiva) en el formato de Friopacking: membrete,
  datos del cliente, texto de recepción, firmas (cada firmante puede firmar en
  el celular) y un anexo con las observaciones. Empresa, dirección, códigos y
  monto se leen de `proyectos` de PMO y se pueden corregir en el acta; lo
  corregido se recuerda en ese navegador y no toca la ficha de Gerencia.
  También sale el informe de avance en PDF y el Excel con las columnas del cliente (hojas
  Resumen y Observaciones). En todo lo que va al cliente el responsable sale
  como «Friopacking»: qué contrata ejecuta queda interno (solo se muestra tal
  cual si el responsable es el propio cliente). Todo se arma con lo que ya está en `pendientes`:
  no se guarda nada nuevo ni se envía a ningún servicio externo.

- **Directorio maestro de contratistas (20-oct-2026).** Gerencia llena
  contratistas desde un solo módulo, `app-live/modulos/contratistas.html`, con 3
  vistas: Resumen, Por obra y Directorio. Antes eran 10 sub-vistas de
  `servicios-v5.html`, que queda en el repo sin enlazar. Las empresas viven en
  la tabla `contratistas` (PMO): RUC, razón social, contacto y `aliases`. Solo
  la lee y escribe Gerencia (`es_gerencia()`); anon no tiene acceso porque
  guarda correos y teléfonos. `portafolio_servicios` ganó `cod_proyecto`,
  `contratista_id` (FK al directorio) y `responsable`. La columna de texto
  `contratista` se sigue llenando con el nombre corto, porque el modal del
  proyecto, el Supervisor y el portal la leen por nombre. Si se renombra una
  empresa, el módulo actualiza ese texto en sus filas. **Pero el portal
  Contratas reconoce a cada empresa por `contratas_cuentas.aliases`, en otra
  instancia:** un nombre nuevo hay que agregarlo ahí o la empresa deja de ver
  sus obras. La carga inicial reemplazó todo el portafolio con el Excel «Base
  de Datos_Servicios 20.10» (80 filas) y el directorio 2026 (43 empresas + 6
  por completar). El respaldo está en `portafolio_servicios_backup_20261020`.
  La evaluación de desempeño sigue en `evaluacion_contratistas` y la ficha la
  cruza por alias.

## 4. Cómo se mantiene

1. El mapa se edita en el bloque `const MAPA` de `docs/flujo.html`, en el mismo
   commit que el cambio de código. Un commit que mueve datos y no toca el mapa
   está incompleto.
2. Qué cuenta como cambio de flujo: una pantalla nueva o eliminada, una tabla
   que cambia de dueño, un job de sincronización nuevo o apagado, una app que
   empieza a leer otra instancia, una entrada de datos nueva.
3. Actualiza la fecha en la cabecera de este archivo y en el comentario del
   bloque `MAPA` cada vez que los toques.


---

## Reporte diario · tanda del 22-oct-2026

- **Tareas por familia.** La lista de tareas se elige por familia (rubro de NISIRA, `subcategoria` de
  `v_gantt_supervisor`), como las partidas de Licitaciones. Los **servicios** (`es_licitacion`) ya no
  son tareas del reporte ni entran al % de avance real: se gestionan en Licitaciones.
- **Equipos** los registra el supervisor en `equipos_obra` (Supervisor). Ya no se leen de `equipos_pmo`
  en el reporte. `reportes.equipos_dia` guarda la foto del día (`origen:'supervisor'`).
- **Importar equipos desde Excel** (2-nov-2026). Botón «Importar desde Excel» en Equipos del proyecto.
  Sin plantilla: elige la hoja y la fila de encabezado que mejor reconoce (equipo/material/descripción,
  cantidad, unidad, marca, modelo, medida, área, estado); sin encabezado toma la columna con más textos
  como nombre y la numérica de al lado como cantidad. Cada fila se clasifica en Equipos / Puertas y
  ventanas / Sin clasificar / Materiales y estructura (por palabras y por unidad: Ton, m, m², Jgo…);
  solo los equipos van marcados. El nombre se acorta hasta el modelo y la ficha técnica pasa a
  `marca_modelo`; el área se agrega al nombre; el estado sale de la columna de estado (traslado,
  fabricación, almacén → Por llegar; en obra; montaje; instalado; observado). Las que ya están en la
  obra (mismo nombre) no se repiten. Escribe en `equipos_obra` con la sesión del supervisor (RLS
  `tiene_acceso`); el rol de solo lectura no ve el botón.
- **Planos**: el reporte lee en vivo Seguimiento de Planos (Ingeniería) y guarda los conteos en
  `reportes.planos_dia`.
- **Fotos**: máximo 3 por frente (los frentes = especialidades del reporte), sin texto de actividad.
- **Evaluaciones del día** reemplazan el checklist de cierre: SSOMA (facilitador, tiempo en campo) y
  cada contrata (coordinación, EPP's, BPM), escala 1 a 5 → `reportes.evaluaciones`. La firma sigue.
- **Requerimientos** = el checklist de preparación dentro del reporte, solo nombres (listo/pendiente).
  Misma tabla `checklist_proyecto`; foto del día en `reportes.requerimientos`. La pestaña Preparación
  queda oculta.
- **Valorización**: proyección por mes (mes en curso → fin de obra, máx. 8) con % automático sobre el
  presupuesto de `valorizacion_lineas`; indicador «sin valorizar» si el mes en curso no tiene
  valorización → `reportes.sin_valorizar`.
  **(9-nov-2026)** La proyección (`proyecto_valorizaciones`, instancia Supervisor) ahora se cruza con
  Valorización de Gerencia (PMO `valorizacion_lineas` / `valorizacion_cobros` de ese código, todos
  los meses):
  - **Cumplimiento automático**: un mes cerrado con dato de Gerencia queda «Cumplió» si se valorizó
    ≥95% de lo proyectado, si no «No cumplió»; el supervisor ya no lo marca. Al abrir el reporte se
    escribe `estado` y `monto_real`. Mes en curso = «En curso»; futuro = «Por venir»; mes sin Excel
    de Gerencia = «Sin dato».
  - Bajo cada mes: **lo que Gerencia espera** (`valorizacion_proyectada`), lo ya valorizado y el
    **motivo** (`comentario`, de la hoja Resumen). Aviso si lo proyectado supera lo que le queda por
    facturar al contrato (`saldo_pendiente` ÷ 1.18, solo tipo Proyecto).
  - Gráfico **«Cómo viene la obra»**: valorizado vs lo esperado por Gerencia vs lo proyectado.
  - **Gerencia → Valorización** lee `proyecto_valorizaciones` (anon, instancia Supervisor) en el
    panel «Proyección de los supervisores»: próximos 6 meses, acierto por supervisor y obras activas
    sin proyección (con WhatsApp). Toma la versión más alta por código y mes.
- **Restricciones → alertas.** Cada restricción lleva `uid` (reenviar ya no duplica), `cod_proyecto`,
  `especialidad`, `contratista` y `responsable_email`. Por cada destinatario se crea una fila en
  `restriccion_alertas` (Supervisor): encargado, PMO + jefes de zona de la especialidad
  (`PMO.alerta_destinatarios`, la mantiene Gerencia) y la contrata. La lectura es abierta con la llave
  pública (misma postura que `restricciones`); con esa llave solo se puede marcar `visto_at`.
  **Correo (9-nov-2026):** la función `enviar-alertas-correo` (Supervisor, `pg_cron` cada 5 min)
  manda un correo por destinatario con todas sus alertas nuevas, desde un buzón de Microsoft 365
  vía Graph `sendMail`. Estados: `pendiente` → `enviado` | `error` (guarda `correo_error`,
  reintenta hasta 3 veces por `correo_intentos`) | `sin_correo` (la contrata, sin email) |
  `vencido` (más de 7 días sin poder enviarse; no se manda un aviso viejo de golpe). Con body
  `{"prueba":true}` responde qué mandaría sin enviar nada. Usa los secretos de la app de Entra de
  `sync-equipos-sharepoint` (`MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`). Remitente por
  ahora: `kmedina@friopacking.pe` (decisión de Kiara; sin copia en Enviados); para pasar a
  `alertas@friopacking.pe` basta el secreto `MS_SENDER`. La app necesita el permiso de aplicación
  `Mail.Send`, limitado a ese buzón con una Application Access Policy. Mientras falten los secretos responde
  `sin_credenciales` y las alertas siguen `pendiente` sin gastar intentos.
- **Gerencia · Alertas** (`app-live/modulos/alertas.html`, se abre desde el Dashboard Gerencial):
  mantenimiento de `alerta_destinatarios`. Roles: `PMO` y `Gerencia` reciben todas;
  `Jefe de zona`, las de su especialidad. En el modal de proyecto de Gerencia quedan las pestañas
  Executive, Equipos, Contratas, Partidas y Comentarios (Operaciones, Riesgos, Documentos y
  Lecciones se retiraron el 9-nov-2026). Esas pestañas leen el reporte diario con
  `Supervisor.reportes_obra_gerencia(códigos, días)` (SECURITY DEFINER, solo lectura, llave pública,
  sin fotos ni firmas; une `reportes` y `reportes_historico`) + `restricciones` abiertas +
  `equipos_obra`: Executive suma la franja «Último reporte diario»; Equipos = estado que marca el
  supervisor (`equipos_dia`, ya no la lista de importaciones); Contratas = personal y evaluación de
  los últimos 30 días arriba del portafolio de Servicios; Comentarios = bitácora día por día
  (omite la actividad que arma sola la app). Los módulos Inicio y Reporte diario se retiraron el
  9-nov-2026; la entrada de Gerencia es el Dashboard. La función `indicadores_reporte_diario` sigue
  en la base, sin pantalla que la use.
- La copia de reportes a PMO (`sync_reportes_from_supervisor`) **no** lleva estas columnas nuevas:
  Gerencia las lee del Supervisor por la función de indicadores.

### Ajustes del 23-oct-2026

- Ya no se captura el % de avance por contrata (la tarjeta queda en contrata + personal).
- El avance en $ y el precio de las tareas usan el **precio de venta** (`venta_total`) de NISIRA.
- Cada familia trae «Marcar todas como hechas hoy».
- Restricción: **de una especialidad** (avisa a PMO, a los jefes de zona y a la contrata) o **de un área
  responsable** (avisa al correo que se escribe, y a PMO). Se quitó el campo «encargado».
- Planos: además de los conteos se listan título y estado de cada plano (`planos_dia.lista`).
- Frentes de las fotos: los escribe el supervisor una vez → tabla `obra_frentes` (Supervisor).
- Valorización y proyección en **US$**.
- Evaluaciones con 4 criterios: SSOMA (facilitador, tiempo en campo, charla de seguridad,
  inspecciones y permisos de trabajo) y contrata (coordinación, EPP's, BPM, orden y limpieza).

### Ajustes del 9-nov-2026 · todo sale del reporte diario

- **Personal, Riesgos y Contratas del Supervisor son de solo lectura.** Personal (y el Histograma
  y el Dashboard) lee `reportes.avance_especialidades`; Riesgos lee las restricciones; la pestaña
  Contratas y el KPI «Eval. contratas» del Dashboard leen `reportes.evaluaciones` de **la obra**
  (escala 1 a 5, baja = promedio menor a 3). `v_reportes` no trae `evaluaciones`: se lee `reportes`.
  Quedaron sin uso, sin borrar: `ingreso_personal`, `riesgos` y `evaluacion_contratistas`
  (esta última la siguen usando los módulos de Contratistas de Gerencia).
- **Restricciones con estado.** `restricciones` (Supervisor, por `uid`) es la fuente del estado
  `abierta` / `levantada`. Al abrir el reporte del día, las abiertas de la obra entran solas con
  su mismo `uid` («abierta desde · N días»); las que vienen de días anteriores no se pueden borrar,
  solo marcar **Levantada** (o Reabrir). Al enviar el reporte (no en borrador) se conserva `fecha`
  = fecha de alta, las levantadas pasan a `estado='levantada'` con `resuelta_at` y `resuelta_by`
  y no generan alertas. El portal de Contratas ya filtraba `restriccion_estado=abierta`.
  La tabla no aceptaba `levantada` ni la categoría `frentes` que usa la app (un reporte con una
  restricción «frentes» no se copiaba entero): se agregaron a los `CHECK` de `restricciones`.
- **Aviso al levantar.** Trigger `trg_restriccion_levantada_alerta` (Supervisor, `AFTER UPDATE OF
  estado`): al pasar a `levantada` crea una fila `tipo='levantada'` en `restriccion_alertas` por cada
  persona con correo que recibió la alerta original (una por correo); si se reabre antes de que
  salga, la borra. `enviar-alertas-correo` la manda en el mismo correo, sección «Ya se levantaron»
  (o un correo de «Restricción levantada» si es lo único). Los lectores de alertas abiertas
  (Contratas, «Siguen abiertas» del reporte, módulo de Gerencia) no cuentan este tipo.
- **Gerencia · Restricciones de obra** (`app-live/modulos/restricciones.html`, menú lateral,
  solo lectura, llave pública de Supervisor): abiertas de todas las obras (vencidas primero),
  por responsable, por obra y levantadas de los últimos 30 días con cuánto tardaron.

## Reporte Diario 2.0 (el reporte de todos desde el 7-dic-2026)

- **7-dic-2026: encendido para todos los supervisores** (decisión de Kiara). Ya no hace falta `?rd2=1`: entrando por la plataforma sale el 2.0. Salida de emergencia por equipo: `?rd2=0` (o 5 toques sobre «Supervisor · OS») devuelve el reporte anterior en ese equipo; `?rd2=1` regresa al 2.0. Para apagarlo a todos se cambia una línea (`const RD2` en `app-sup/index.html`). Las notas de abajo que dicen «detrás de `?rd2=1`» describen cómo se construyó.

- Se enciende por equipo con `?rd2=1` y se apaga con `?rd2=0` (queda en `localStorage.fp_rd2`). Sin el interruptor, el reporte es el de siempre. El interruptor vale tanto en `/app-sup/?rd2=1` como en la entrada de la plataforma (`/?rd2=1`). En la app instalada en el celular, que no deja escribir la dirección, se enciende o apaga con 5 toques seguidos sobre «Supervisor · OS» (menú) o sobre el pie de la pantalla de ingreso; cuando está encendido se lee «2.0» al lado.
- Hito 1: sin Jornada, «Cargar último» ni «Guardar borrador»; el botón pasa a «Enviar reporte».
- Hito 2: el reporte se llena en cuatro pasos con color (Gente → Avance → Fotos → Cierre). Restricciones, Visita, Fecha de fin, Valorización (solo si falta la proyección del mes), Planos, Requerimientos y Equipos pasan a una franja de novedades que abre cada tarjeta a pedido. Fotos: un solo grupo, de 1 a 5 por reporte. No cambia qué se guarda ni el modo sin señal.
- Estilo «tableros de color» (maqueta B, 7-dic-2026): fondo marino, una cosa por pantalla. Avance = familias como botones → lista o búsqueda → una tarea a pantalla completa. Cabecera en una línea con la cuenta regresiva de días para la entrega. Sin el indicador «Reporte llenado».
- Hito 3 · Plan de la semana: botón sobre la franja de novedades que abre el plan de lunes a viernes. El supervisor elige tareas del cronograma y a cada una le pone meta de metrado, día en que empieza y día en que termina; no se confirma con metas vacías. Se puede armar «Esta semana» o «Semana que viene» y cambiar a mitad de semana (vuelve a pedir confirmación). Vive en la tabla `plan_semanal` de Supervisor (una fila por obra + lunes + tarea; RLS con `tiene_acceso` / `tiene_lectura`, sin acceso anónimo). Sin señal queda en `localStorage` (`fp_rd2_plan_<cod>_<lunes>`) y se sube al volver. El diario todavía NO se filtra por el plan: eso es el Hito 4.
- Hito 4 · El diario sale del plan: si la semana del reporte tiene plan (`plan_semanal`), el paso Avance muestra solo esas tareas — «Plan de hoy» (las que caen en la fecha del reporte) y «Otros días de esta semana». Cualquier otra tarea entra por «＋ Tarea fuera de plan» y queda escrita en `plan_semanal` con `fuera_de_plan = true` (no cuenta como planificada ni bloquea la confirmación; si se quita el avance el mismo día, la fila se borra). Sin plan esa semana, el Avance sigue con las familias de siempre. Las tareas manuales no tienen identificador y no se registran en el plan. El personal ya llega cargado del último reporte enviado (`rdEspLoad`).
- Hito 5 · Atrasos y obligatorios: `plan_semanal.base` guarda cuánto llevaba la tarea al entrar al plan, así lo hecho en la semana = acumulado − base («Lleva 45 de 120 m2»). Una tarea está atrasada si su día de término ya pasó y no cumplió la meta: sale en rojo arriba del Avance con «Reprogramar», que pide nuevo día **y** motivo (escribe `fin`, `fin_original`, `motivo_reprog`, `reprogramaciones`). En el editor del plan, mover el fin de una tarea vencida también pide motivo. El reporte no se envía si quedan atrasadas sin reprogramar, si no hay al menos 1 foto o si falta la evaluación del día (`rd2Faltantes`, revisado en `guardarReporte`); el Cierre muestra lo que falta.
- Hito 6 · Cierre y WhatsApp: al enviar aparece la pantalla «Reporte enviado» (o «Guardado en este equipo» si no hay señal) con el resumen del día. El PDF se arma solo en segundo plano (`exportarPDF(true)` devuelve el archivo en vez de bajarlo) y «Compartir por WhatsApp» abre la hoja de compartir del celular con el PDF y un resumen en texto; el supervisor elige el grupo, la app no envía sola. En computadora (sin hoja de compartir) baja el PDF y abre WhatsApp con el texto. El botón «PDF» suelto ya no aparece en 2.0. No toca la base ni agrega salidas automáticas: no hay envío por API de WhatsApp.
- Hito 7 · Reporte semanal y control: al enviar el diario, cada fila del plan guarda lo hecho en la semana (`plan_semanal.real`, `real_at`). Desde el plan, «Semana: plan vs real» muestra el cumplimiento (tareas cumplidas / planificadas), reprogramadas con su motivo y fuera de plan, para esta semana (con lo que hay en pantalla) o la pasada (con lo guardado), y lo comparte como texto por WhatsApp. «Quién hizo plan» (solo `ADMIN_EMAILS`) lista las obras que reportaron en los últimos 14 días o tienen plan esa semana: confirmado, en borrador o sin plan. Ojo: la lectura de todas las obras depende de `tiene_acceso()`, que tiene su propia lista de 4 correos; los otros administradores de la app solo ven sus obras. Gerencia (`app-live`) todavía no lee `plan_semanal`.

