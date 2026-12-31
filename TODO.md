# 📋 Specialist — Todo & Roadmap (global)

> Backlog vivo, no historial. Qué se hizo, cuándo y en qué PR vive en el `git log`/PRs mergeados de
> cada repo (y en el `git log` de este propio archivo, si hace falta reconstruir una versión vieja
> con contexto) y en la memoria del proyecto. Acá solo se lista lo que sigue **pendiente** — los
> ítems ya resueltos se sacan de este archivo en vez de quedar tachados, para que siga siendo
> rápido de leer.

Vive en `/var/www/specialist/` (el directorio padre, no es parte de ninguno de los cuatro repos) y
es el único TODO/roadmap del proyecto. El skill `orchestrate-feature`
(`.claude/skills/orchestrate-feature/`) lo lee en su paso de investigación al planificar un
requerimiento cross-repo. El skill `session-recap` de `specialist-be`
(`specialist-be/.claude/skills/session-recap/`) sigue siendo el mecanismo para cerrar una sesión de
trabajo del backend y debe actualizar **este** archivo (no uno local); las otras secciones se
actualizan a mano.

## Índice

- [🚦 Bloqueantes para lanzamiento (MVP)](#-bloqueantes-para-lanzamiento-mvp)
- [🆕 Sin investigar](#-sin-investigar)
- [🎯 Decisión / diseño pendiente](#-decisión--diseño-pendiente)
- [🔧 Backend (specialist-be)](#-backend-specialist-be)
- [🎨 Frontend (specialist-fe)](#-frontend-specialist-fe)
- [🛠️ Admin (specialist-admin)](#️-admin-specialist-admin)
- [📦 Shared (specialist-shared)](#-shared-specialist-shared)
- [🧪 E2E (specialist-e2e)](#-e2e-specialist-e2e)

---

## 🚦 Bloqueantes para lanzamiento (MVP)

Vista curada de lo que un relevamiento de producto (2026-10-01) identificó como necesario antes de
abrir la app a usuarios reales — no son features nuevas, son cierres sobre lo que ya existe. Cada
ítem vive en detalle en su sección de abajo; esto es solo el resumen priorizado.

1. **Aprobar templates de WhatsApp en Meta/Twilio para producción.** Todo el flujo de seguimiento
   del pedido (liberación de contacto, avisos de cierre/calificación, etc.) depende de templates
   que hoy solo están habilitados para testing. No es tarea de código — gestión externa en Meta
   Business Manager/Twilio — pero sin esto el flujo central del producto no funciona con usuarios
   reales. Ver Backend → Notificaciones/WhatsApp.
2. **Contenido legal con placeholders reales por completar.** Email de contacto y razón social en
   T&C/Contacto siguen siendo placeholders de etapa MVP — ver "🎯 Decisión / diseño pendiente".
3. **Validación de Company sin definir** (CUIT/AFIP/documentación). Si las empresas van a operar
   como proveedores desde el día uno, hoy no hay ninguna verificación de que existan realmente —
   ver "🎯 Decisión / diseño pendiente".

---

## 🆕 Sin investigar

Pedidos directos del usuario, todavía no investigados — candidatos para `orchestrate-feature`.

**Oportunidades de negocio/producto — auditoría multi-agente (2026-12-31)**, cada una verificada
contra el código real de specialist-be/specialist-fe, no especulación:
- **"Favoritos" (guardar profesional) modelado 100% en el dominio pero sin forma de usarlo** —
  `Client.savedProfessionals` (`prisma/schema.prisma:74`) y `ClientEntity.isSavedProfessional`/
  `addSaved`/`removeSaved` ya existen e implementados, pero `ClientsController` no expone ningún
  endpoint para agregar/quitar/listar, y specialist-fe no lo referencia en ningún lado. Gancho de
  retención barato con media implementación ya hecha.
- **Reviews "destacadas" (`Review.isFeatured`, curadas desde `/admin/reviews`) nunca se muestran
  como prueba social pública** — hoy solo se usan en specialist-fe para que un profesional evalúe a
  un cliente antes de tomar un trabajo (`client-reputation-card.tsx`, `applications-list.tsx`),
  nunca en home/perfil público como testimonio para convertir un visitante nuevo.
- **Cero SEO técnico** más allá de la decisión ya tomada de gatear `/professionals` — no hay
  `sitemap.xml`/`robots.ts` ni `generateMetadata`/`openGraph` en ningún lado del repo. El día que se
  reabra el directorio público no hay ninguna base técnica sobre la que pararse.
- **Sin ningún gancho de reactivación/recurrencia** una vez que un `Request` se cierra — de todos
  los tipos de notificación existentes, ninguno busca traer de vuelta a un cliente/profesional
  inactivo. La infraestructura de `NotificationDispatchService`/jobs ya existe, falta el tipo de
  notificación + cron.
- **Cero scaffolding de monetización** — búsqueda exhaustiva (stripe/mercadopago/payment/
  subscription/commission/billing/pricing) sin un solo resultado, ni un campo preparatorio
  reservado. Antes de lanzar con usuarios reales conviene al menos decidir qué palanca se prueba
  primero, para no migrar datos después.
- **Sin mecanismo de referidos/invitación** — sin resultados para referral/invite/promo-code; para
  un marketplace bilateral chico en validación, los profesionales ya registrados son la fuente de
  crecimiento orgánico más barata y hoy no tienen ningún incentivo para invitar colegas.

---

## 🎯 Decisión / diseño pendiente

- **Auditoría de usuarios y perfiles + flujos de estado.** Entregable: documento de hallazgos, no
  código (puede incluir los diagramas de estado de `Request` que faltan). Cubrir la relación `User`
  ↔ `Professional`/`Company`/`Client`, los estados de cada perfil y su cruce con
  `emailVerified`/`phoneVerified` y `ProfileActivationService`/`canOperate()`. Ver
  `specialist-be/docs/architecture/PROFILE_ACTIVATION_ORCHESTRATION.md` y ADR-006
  (`docs/decisions/ADR-006-REQUEST-STATE-MACHINE.md`).
- **Validaciones extra de Company.** Definir primero qué se exige (CUIT, AFIP, documentación) antes
  de implementar — bloqueante para lanzar si las empresas operan como proveedores desde el día uno
  (ver "🚦 Bloqueantes para lanzamiento").
- **Futuro de `specialist-shared`.** Solo `specialist-admin` lo consume, y solo para
  `loginSchema`/`LoginDTO`/`AuthResponse` — el resto (`AdminContract`, `User`, etc.) no tiene uso
  real hoy. Opciones: (1) adoptarlo de verdad (requeriría que `specialist-fe` también lo use), (2)
  encogerlo a solo lo que se usa, (3) eliminarlo y mover esas pocas líneas a `specialist-admin`
  (recomendada si solo admin lo sigue consumiendo), (4) generar tipos desde el OpenAPI del backend
  en vez de mantener un espejo manual.
- **Email de contacto y razón social de `specialist-fe` siguen siendo placeholders** (T&C/Contacto,
  `specialist-fe`#39, 2026-09-29) — definir el canal real y la razón social, y decidir si sumar
  Política de Privacidad (no estaba en el alcance original). Bloqueante para lanzar — ver "🚦
  Bloqueantes para lanzamiento".
- **JWT guardado en `localStorage` en specialist-fe y specialist-admin** (`specialist-fe/lib/auth.ts`,
  `specialist-admin/lib/api.ts` + `hooks/use-admin-auth.ts`) — cualquier XSS permite exfiltrar el
  token directo de `localStorage`; más grave en admin porque ese token tiene scope `isAdmin`.
  Mitigación típica es cookie `httpOnly`+`SameSite=strict`, que implica cambios coordinados en
  ambos frontends y en cómo specialist-be emite/lee el JWT — decisión de arquitectura cross-repo,
  no un fix de un solo repo. Definir alcance antes de encarar (hallazgo de auditoría
  2026-12-31).

---

## 🔧 Backend (specialist-be)

**Bugs / permisos**
- Verificar acceso a solicitudes completadas mostradas en perfiles públicos de otros especialistas.
- Revisar validación de permisos en fotos de solicitudes (¿son públicas las de un trabajo
  completado? ¿quién ve las de uno en progreso?).
- Decidir si mantener o eliminar `quoteAmount`/`quoteNotes` en `Request` (hoy sin uso, no es MVP).

**Seguridad — hallazgos de auditoría multi-agente (2026-12-31)**
- **Path traversal / lectura arbitraria de archivos en `GET /storage/public/:path(*)`**
  (`src/storage/presentation/file-storage.controller.ts:92-105`) — endpoint público sin ningún
  guard, hace `path.join(storagePath, 'public', filePath)` directo con el param de la URL y sirve
  con `res.sendFile` sin normalizar ni verificar que el resultado quede contenido en `storagePath`.
  Mismo patrón sin sanitizar en `LocalFileStorageRepository.exists()`/`findByPath()`
  (`infrastructure/repositories/local-file-storage.repository.ts:123-144`). Un `filePath` con `../`
  permite leer cualquier archivo legible por el proceso Node, sin autenticación. Fix: `path.resolve`
  + chequeo `startsWith(path.resolve(storagePath))` antes de cualquier `fs.access`/`sendFile`.
- **`GET /professionals/:id` (público, sin auth) filtra teléfono, email y dirección** —
  `ProfessionalResponseDto.fromEntity` (`presentation/dto/professional-response.dto.ts:127-184`)
  incluye `whatsapp`/`address`/`user.email` sin restricción, contradiciendo el invariante del propio
  módulo ("Search/catalog must never expose the owner's phone/email") y la asimetría con
  `CompaniesController.findById`, que sí usa el DTO depurado `CompanySearchResultDto`. Fix: usar
  `ProfessionalSearchResultDto.fromEntity` ahí también.
- **Rating de `Company` nunca se recalcula tras aprobar/rechazar/borrar reviews** —
  `review.service.ts:524-538`, `updateServiceProviderRating()` busca el provider como `Professional`
  vía `professionalService.findByServiceProviderId`; si es `null` (porque es una `Company`) hace
  `return` sin más (`// TODO: Handle company providers when implemented`). El `averageRating`/
  `totalReviews` de cualquier `Company` queda permanentemente desactualizado — rompe una señal de
  confianza central justo para el segmento que ya es bloqueante de lanzamiento. Fix: equivalente a
  `CompanyService.updateRating`, ramificar igual que para Professional.
- `ContactService.create` (`contact/application/contact.service.ts:19-37`) no chequea que exista
  relación previa (request/interés compartido) entre `fromUserId` y `toUserId`, y además actúa como
  oráculo de existencia de usuario (201 si el UUID existe, 404 si no). Riesgo bajo hoy (UUIDs no
  adivinables) pero mismo patrón que el resto de gaps de autorización — exigir relación real o
  rate-limit por par.
- `POST`/`DELETE /professionals/me/gallery` (`professionals.controller.ts:153,174`) tipan el body
  como `{ url: string }` inline en vez de un DTO con `class-validator` — viola la convención propia
  del repo (`.claude/rules/04-presentation-api.md`) y permite guardar cualquier string arbitrario
  (no-URL, `javascript:`/`data:`, sin límite de longitud) en la galería pública de un profesional.
- Falta cobertura de tests en `FileAccessGuard` y `LocalFileStorageRepository`
  (`src/storage/{presentation/guards,infrastructure/repositories}/`) — justo las piezas
  responsables del path traversal de arriba; solo existe spec para `file-storage.service`.

**Notificaciones / WhatsApp**
- **Aprobar templates de WhatsApp en Meta/Twilio para producción** (hoy solo habilitados para
  testing) — ver "🚦 Bloqueantes para lanzamiento".
- Notificar a clientes cuando un proveedor cambia teléfono o email, para los requests activos donde
  participa.
- Tracking de clicks en el botón de contacto por WhatsApp (para decidir follow-up según si hubo
  click sin respuesta).
- Definir qué pasa cuando la respuesta del usuario al follow-up interactivo no matchea ninguna
  opción válida (hoy cae en un template genérico) — ¿límite de reintentos o detección de que está
  confundido?
- Definir el orden de prioridad cuando coexisten un follow-up automático vigente y una
  `SupportConversation` abierta para el mismo teléfono (hoy siempre gana el follow-up).
- Investigar si Twilio/Meta ya manejan opt-out a nivel de plataforma para WhatsApp Business API.
- Evaluar si la feature de IA para follow-up (clasificador LLM, opt-out, attention flags) amerita un
  ADR propio.
- Definir qué implica "el usuario no quiere ser contactado" para el estado del request en sí —
  ¿un flag/estado dedicado más allá de `RequestAttentionFlag`?
- Timestamps por cada cambio de estado de `Request` (hoy solo `createdAt`/`updatedAt`, sin
  historial de transiciones) — requiere migración.
- **Matching geográfico prometido por la API pero nunca implementado** —
  `findAvailableForProfessional` (`infrastructure/repositories/prisma-request.repository.ts:147-154`)
  recibe `_city`/`_zone` y los descarta explícitamente ("Params reservados para futuros filtros"); la
  bolsa de trabajo filtra solo por rubro. `RequestsController.findAvailable` documenta esos query
  params como funcionales. El único push proactivo que existe (handler de WhatsApp opt-in,
  `requests-notifications.handler.ts:68-70`) tampoco aplica filtro de zona/ciudad. Hoy bajo impacto
  (seed todo en Bariloche) pero bloquea el mecanismo central de "demanda relevante" apenas haya
  más de una ciudad.
- **Profesional "no elegido" nunca se entera** — `RequestInterestStatusChangedEvent` se publica en
  cada transición de interés (incluido `NOT_CHOSEN`) pero no tiene ningún handler suscripto
  (confirmado en `src/requests/CLAUDE.md`: "not consumed yet, notifying non-chosen providers is
  PR4/notifications"). Solo se entera si vuelve a entrar a `/requests/interested` y nota el cambio.
  Afecta directo la confianza del lado oferta del marketplace; el evento ya existe, falta el
  consumidor.
- **`NotificationDispatchService.dispatchPending()` nunca implementó el branch de WhatsApp**
  (`dispatch-service.ts`, solo despacha `EMAIL` — el de `WHATSAPP` es un comentario
  `// WhatsApp pending dispatch comes later.`), a pesar de que `NotificationChannel`/
  `ExternalNotificationChannel` ya incluyen `WHATSAPP` desde hace tiempo. La notificación de
  "nuevo pedido matchea tu rubro" (`REQUEST_MATCHING_TRADE_CREATED`, `specialist-be`#100,
  2026-10-01) necesitaba WhatsApp real y no pudo esperar a que esto se completara, así que manda
  el mensaje **directo** contra `WhatsAppMessagingPort` desde el propio handler
  (`requests-notifications.handler.ts`), salteando el pipeline genérico — deuda técnica deliberada
  y marcada en el código. Cuando se implemente el dispatch real de WhatsApp acá, migrar ese envío
  para que pase por el pipeline genérico como cualquier otro canal.

**Limpieza / tests**
- Tests de integración para permisos y tests unitarios de `TwilioVerifyService`/`Phone` (el resto —
  E2E de flujos críticos: solicitud directa, pública, moderación de reviews — ya está cubierto, ver
  "🧪 E2E").

**Ideas futuras (no MVP)**
- Multi-usuario por empresa (roles), verificación avanzada (AFIP/documentación), transferencia de
  ownership de empresa, dashboard de empresa con métricas, planes de suscripción, portal de
  empleados.
- **Performance — hallazgos de auditoría multi-agente (2026-12-31)**:
  - `Request` (el modelo más transaccional) no tiene **ningún índice** (`prisma/schema.prisma:215-246`)
    — cada `findByClientId`/`findByProviderId`/`findPublicRequests`/`findStaleByStatus` y los
    `groupBy` de stats hacen scan completo. Agregar `@@index([clientId, createdAt])`,
    `@@index([providerId, createdAt])`, `@@index([isPublic, status, tradeId])`,
    `@@index([status, updatedAt])`.
  - Listados principales de `Request` sin paginar (`prisma-request.repository.ts:81-183`) y siempre
    con include completo, contra la convención propia del repo de `?page=&limit=` + `{data, meta}`.
  - `GET /providers` (`profiles/presentation/providers.controller.ts:144-200`) trae todos los
    profesionales/empresas matcheados y filtra ciudad/zona + ordena en memoria (JS), no en SQL — va
    a sentir el crecimiento de oferta antes que cualquier otro endpoint.
  - N+1 real en el listado de conversaciones de WhatsApp del admin
    (`prisma-request-interaction.query-repository.ts:87-100`, método `hydrate`): una query por cada
    conversación de la página en vez de una sola con `DISTINCT ON`/window function.
  - Falta `@@index([serviceProviderId])` en `Review` y `RequestInterest`, y
    `@@index([revieweeUserId, direction, status])` en `Review` — hoy solo hay `@@unique` compuestos
    que no sirven de índice para buscar por la segunda columna sola.
  - Rating promedio recalculado trayendo filas y reduciendo en JS (`review.service.ts:524-554,560-579`)
    en cada approve/reject/delete — cambiar a `prisma.review.aggregate({_avg, _count})`.
  - Fan-out de notificaciones secuencial, un `await` por profesional matcheado en vez de
    `Promise.all` (`requests-notifications.handler.ts:93-109`), en el path síncrono de creación de
    cada request pública.
- Seguridad: validación de inputs más estricta, audit log de acciones administrativas (rate
  limiting ya implementado en toda la API — ver `docs/API.md` en `specialist-be`). Hallazgos
  concretos de seguridad ya movidos a "Bugs / permisos" arriba.
- Mecanismo de soporte in-app (botón "reportar un problema" / chat con admin desde el detalle de un
  request) — evaluar si conviene unificarlo con el soporte por WhatsApp ya existente en vez de tener
  dos canales separados.
- Notificaciones push (web), tiempo real con WebSockets, búsqueda avanzada de especialistas.

---

## 🎨 Frontend (specialist-fe)

- UX: loading states consistentes (skeletons en vez de spinners), empty states con
  call-to-action, optimistic updates en acciones frecuentes, toast notifications, animaciones y
  transiciones (menor prioridad).
- Tests: ampliar cobertura de hooks y de componentes críticos.
- **Company profiles: página de perfil público de empresa** (hoy solo existe la pantalla de setup,
  no una vista pública) y mostrar tipo de proveedor (Professional/Company) en la lista de
  interesados. Subida de prioridad (grooming 2026-12-30, PO): si el próximo foco es profundizar
  perfiles de empresa, cobra más relevancia — no bloqueante, pero adelante en la cola.
- Evaluar eliminar traducciones de quotes (`acceptQuote`, `quote`, `amount`) si no se van a
  implementar.
- `/professionals` quedó detrás de login para el MVP (resuelto 2026-12-29, PR
  [#68](https://github.com/DiegoSana/specialist-fe/pull/68)). Reabrir como directorio público
  cuando haya masa crítica de oferta (umbral propuesto: ~15-20 profesionales activos en alguna
  categoría) — ahí sí conviene el SEO/descubrimiento orgánico que hoy se resigna a propósito.

**UX — hallazgos de auditoría multi-agente (2026-12-31)**
- **Notificaciones in-app rompen para profesionales/empresas**: `getNotificationLink`
  (`components/notifications/notification-bell.tsx:67-78`) linkea cualquier notificación con
  `requestId` a `/client/requests/:id`, sin mirar el rol. Pero varias notificaciones (asignación,
  match por rubro, cambios de estado) se despachan al `providerUserId`
  (`specialist-be/src/notifications/application/handlers/requests-notifications.handler.ts`) —
  un profesional/empresa que hace clic termina en una ruta que le devuelve 403. Rompe el flujo
  central de notificaciones para todo el lado oferta. Fix: rutear a `/specialist/requests/:id`
  según el rol del usuario actual.
- "Elegir" especialista (`components/requests/interested-specialists.tsx:99-115`) ejecuta la
  mutación directo al click, sin confirmación — a diferencia de "Cancelar solicitud" en la misma
  página, que sí la pide, pese a ser una acción de menor impacto (asignar rechaza implícitamente a
  todos los demás interesados y libera el contacto).
- El toggle "avisame cuando haya un pedido para mí" (`specialist/job-board/page.tsx:283-318`) solo
  se renderiza en el empty state (`requests.length === 0`) — apenas hay un pedido publicado, que va
  a ser casi siempre el caso, la preferencia queda inaccesible desde la UI aunque el backend la
  soporte siempre.
- Accesibilidad: estrellas de calificación sin `aria-label`/`role="radiogroup"` en el flujo de
  reviews (`components/requests/review-cta-card.tsx:178-199`); modales inconsistentes — el patrón
  correcto (`role="dialog"`, `aria-modal`, `aria-labelledby`) existe en
  `components/requests/reason-dialog.tsx:40-45` pero no se aplicó a
  `components/verification/verification-modal.tsx:132`,
  `components/providers/provider-detail-modal.tsx:44` ni al modal de "sin fotos" en
  `client/requests/new/page.tsx:1005-1033`.
- Selector de especialista en "Solicitud directa" trunca silenciosamente a 10 resultados
  (`client/requests/new/page.tsx:648`, `.slice(0, 10)` sobre el total, sin paginar ni avisar) — a
  medida que crezca la oferta, deja de mostrar especialistas bien calificados sin que el cliente lo
  sepa.
- No existe ningún camino de alta directo como Empresa (solo Cliente/Profesional en
  registro/profile-setup; "Registrar empresa" vive escondido en una card de `/profile`) — **no
  encarar por ahora**, queda documentado para cuando se retome perfiles de empresa.

**Diseño visual — hallazgos de auditoría multi-agente (2026-12-31)**
- La paleta de marca definida en `app/globals.css` (`--color-primary`, `--color-accent`, etc.) está
  prácticamente muerta: 1 solo uso real fuera de `globals.css` en todo el repo; 355 usos de
  `bg-blue-*`/`text-blue-*` (paleta default de Tailwind) y 159 de `green-*/emerald-*` en su lugar.
  `tailwind.config.ts` no conecta ningún color/radio/tipografía de marca al theme. Un cambio de
  marca hoy requeriría tocar cientos de archivos, no una variable.
- Sin capa de componentes compartidos (no hay `components/ui/` en specialist-fe): el mismo botón
  primario usa `rounded-xl` en home/login/register, `rounded-lg` en detalle de request y
  `rounded-md` en los wizards de setup — deriva accidental, no una escala intencional.
- Iconografía 100% SVG manual sin convención (135 `<svg>` inline, 0 usos de `lucide-react`, que ya
  está instalado y en uso consistente en specialist-admin) — mezcla de estilo outline/solid dentro
  de la misma página de home, con un mismo path de ícono copiado 3 veces.
- Texto de apoyo con contraste insuficiente: `text-gray-400` sobre blanco (~2.8:1, bajo el mínimo
  WCAG AA de 4.5:1) en fecha/navegación de `components/requests/request-detail-header.tsx:32,37`,
  patrón repetido en otros componentes de `components/requests/`.
- Home: secciones paralelas con tratamiento visual asimétrico — "For Professionals" usa tarjetas
  con borde/hover, "For Clients" (misma estructura de contenido) son columnas sueltas sin ese
  tratamiento (`app/[locale]/page.tsx:183-228` vs. `:254-287`).

**Performance — hallazgos de auditoría multi-agente (2026-12-31)**
- 16 de 20 `page.tsx` son Client Components (`'use client'`), contradiciendo la propia regla del
  repo (`.claude/rules/01-data-fetching.md`) de Server Components por defecto — incluye los
  dashboards de cliente/proveedor y el job board, cada uno paga descarga de JS + hidratación +
  round-trip antes de renderizar, con spinner de página completa mientras tanto.
- `next/image` no se usa en absoluto (0 matches) — toda imagen es `<img>` plano, sin
  srcset/lazy-loading/conversión a WebP.
- `AuthenticatedImage` (`components/images/authenticated-image.tsx:18-64`, duplicado en
  specialist-admin) hace un fetch-con-blob por imagen sin cache compartido — una galería de N fotos
  dispara N fetches independientes al montar y vuelve a descargar todo en cada visita. Es lo que
  bloquea además usar `next/image` directamente; la solución natural (URLs firmadas de corta
  duración desde el backend) destraba ambos.
- Tests: ampliar cobertura de hooks y de componentes críticos.
- Instrumentar analytics/funnel de producto (ningún evento instrumentado hoy — ni gtag, posthog,
  sentry, mixpanel ni segment en `package.json`). Sin esto no hay forma de medir dónde se cae un
  cliente entre crear un pedido → elegir un interesado → confirmar cierre → dejar review, ni cuántos
  profesionales ven un pedido de la bolsa y no se postulan — bloquea el objetivo mismo de la etapa
  de validación actual. **No encarar todavía, solo documentado.**

---

## 🛠️ Admin (specialist-admin)

- Gestión de usuarios: eliminar usuarios (bloquear/banear y sacar las acciones rápidas de la
  grilla a la vista de detalle ya resuelto 2026-12-29, PR
  [#50](https://github.com/DiegoSana/specialist-admin/pull/50)). Cuestionado en el grooming
  2026-12-30 (PO): con banear ya andando como mecanismo de moderación (el bug de `UserStatus` que
  lo bloqueaba se resolvió 2026-12-30, `specialist-be` PR #116), evaluar si hace falta además un
  borrado duro para el MVP antes de encararlo.
- Gestión de solicitudes y de perfiles Profesional/Empresa (acciones administrativas más allá de
  ver).
- Completar `components/ui/` de shadcn — ya existen `button.tsx` y `dialog.tsx`; confirmar qué
  falta realmente (table, select, input, …) antes de asumir que no hay nada generado.
- Vista de detalle de Request: agregar la posibilidad de bloquear una imagen individual (definir si
  el flag vive en backend o es solo UI de admin).
- Evaluar qué tan complejo es hacer el admin mobile responsive (hoy no está pensado para mobile).
- ~~En Admin Settings debe figurar información de cómo está configurado el envío de mensajes por
  WhatsApp, tanto para follow-up como para soporte.~~ **Resuelto 2026-09-29**
  (`specialist-admin` [#21](https://github.com/DiegoSana/specialist-admin/pull/21), mergeado, con
  companion `specialist-be` [#83](https://github.com/DiegoSana/specialist-be/pull/83)): card
  "WhatsApp delivery" en `/admin/settings` muestra el provider activo (Twilio/local), el número de
  origen y un aviso si sigue siendo el número de sandbox por defecto. Un solo provider/número sirve
  tanto a follow-up como a soporte, así que no hace falta desdoblar la vista por canal. De paso
  (`specialist-admin` [#25](https://github.com/DiegoSana/specialist-admin/pull/25) +
  `specialist-be` [#91](https://github.com/DiegoSana/specialist-be/pull/91)) se agregó una segunda
  card análoga para el provider de verificación de teléfono/email (Twilio/local).
- Nueva pantalla en el admin, accesible desde la vista de detalle de usuario, que muestre toda su
  interacción por WhatsApp en orden cronológico: mensajes de los distintos `Request` en los que
  participó, conversaciones de soporte (`SupportConversation`) y cualquier otra comunicación — hoy
  no hay ninguna vista que junte todo eso por usuario, solo se puede ver por request individual.
  Definir de dónde sale la data en specialist-be (probablemente un endpoint nuevo que una
  `RequestInteraction`/`SupportConversation` por teléfono/usuario) antes de encarar el front.

**Diseño/UX — hallazgos de auditoría multi-agente (2026-12-31)**
- Dos sistemas de color sin relación conviven en la app: los únicos componentes shadcn generados
  (`button.tsx`, `dialog.tsx`) usan tokens semánticos oklch (`bg-primary`, `border-border`,
  definidos en `app/globals.css`), pero las ~790 clases Tailwind crudas (`bg-blue-600`,
  `text-gray-900`) de todas las pantallas reales bajo `app/admin/**` no usan ningún token — 0 usos
  de los tokens semánticos fuera de esos dos componentes. Relacionado con "completar
  `components/ui/` de shadcn" ya anotado arriba, pero más profundo: ni el único componente ya
  generado se usa en ninguna pantalla real (`grep "from '@/components/ui/button'"` → 0 resultados).
- `AdminSidebar` (`components/admin/sidebar.tsx:35`) no tiene ningún breakpoint responsive (ni un
  `md:`/`lg:`) — el shell de layout completo (sidebar + header + content) no tiene punto de
  ramificación, no es solo "apretado" en mobile, es inusable. Más específico que "admin no
  responsive" ya anotado arriba: acá el fix es un patrón de off-canvas/drawer, no sumar clases.
- Colores de estado (badges ACTIVE/PENDING/SUSPENDED/BANNED, tintes de las stat cards del
  dashboard) reimplementados inline por pantalla (`app/admin/users/page.tsx:50-63`) en vez de un
  `lib/status-colors.ts` o variantes de `Badge` — sin significado semántico consistente entre
  pantallas.
- Moderación de reviews (`app/admin/reviews/page.tsx:39-67`) usa `confirm()`/`alert()` nativos del
  browser, y ante un error muestra un mensaje genérico (`'Failed to approve review'`) sin el mensaje
  real de la API, a diferencia de otras pantallas del admin.
- Spinners de carga copiados a mano con markup idéntico en cada pantalla
  (`app/admin/dashboard/page.tsx:12`, `app/admin/users/page.tsx:103`) en vez de un componente propio
  — consistentes hoy solo por casualidad de copy-paste.

---

## 📦 Shared (specialist-shared)

Ver "Futuro de `specialist-shared`" en [🎯 Decisión / diseño pendiente](#-decisión--diseño-pendiente).

---

## 🧪 E2E (specialist-e2e)

Repo nuevo (2026-09-29), quinto sibling de este directorio (`gh repo create DiegoSana/specialist-e2e
--private`), suite Playwright + TypeScript que cubre los flujos core cruzando `specialist-fe` y
`specialist-admin` contra las cuentas seed fijas de `specialist-be/prisma/seed.ts` (no registra
usuarios nuevos).

**Specs**: `auth.spec.ts`, `create-request-public.spec.ts`, `create-request-direct.spec.ts`,
`job-board-interest.spec.ts`, `match-notification.spec.ts` (2026-10-01, `specialist-e2e`#5: opt-in
"avisame cuando haya un pedido para mí" — un profesional opt-in recibe la notificación in-app
`REQUEST_MATCHING_TRADE_CREATED` al crearse un pedido público que matchea su rubro; opt-in y
aserción van por API directa, sin depender del toggle de FE; busca el id del pedido recién creado
vía `findRequestIdByTitle` en vez de navegar la UI del dashboard — con los datos de E2E acumulados
sin limpiar, esa carrera se puso lo bastante lenta como para superar incluso un
`test.setTimeout(60_000)`) (los cinco sobre `specialist-fe`), `review-moderation.spec.ts` (cruza
`specialist-fe` + `specialist-admin`, smoke test chico de un solo sentido: login → crear solicitud
directa → avanzar hasta `FINISHED` → confirmar (`CLOSED`) → dejar review → aprobar en
`/admin/reviews`), `whatsapp-followup.spec.ts` (cruza `specialist-fe` + `specialist-admin`: ciclo
de vida completo de una solicitud impulsado enteramente por respuestas de WhatsApp simuladas — el
admin fuerza cada regla de seguimiento desde el panel real "Forzar seguimiento", la respuesta del
cliente/proveedor se simula pegándole directo al webhook real `POST /api/webhooks/twilio` —
agnóstico al provider — en vez del endpoint dev-only `simulate-reply`;
`CONTACT_RELEASED → IN_PROGRESS → FINISHED → CLOSED`), `review-bidirectional.spec.ts` (cobertura
del rediseño de reviews bidireccional — ambas partes califican, doble-ciego oculto hasta que admin
aprueba las dos reviews, reveal sincrónico, columna "Dirección" y toggle "Destacar" en
`/admin/reviews`; deja fuera de alcance el timeout de 14 días del doble-ciego y las reviews de
proveedor `Company`, ver "Pendiente" abajo), `password-reset.spec.ts` (2026-10-01: flujo de
"olvidé mi contraseña" de punta a punta — registra un usuario descartable como única excepción
documentada a "nunca registra usuarios" ya que resetear la password de una cuenta seed rompería
specs posteriores en la misma corrida serial, pide el reset, lee el email real desde la API de
Mailpit, extrae el token, resetea y confirma login con la contraseña nueva). Los 9 specs
verificados en verde contra el stack real (último full run 2026-10-02, con el endpoint de limpieza
ya funcionando: borró 84 `Request` `[E2E]` acumuladas de corridas previas sin limpieza).

**Pendiente**
- El endpoint de limpieza dev-only solo filtra por prefijo de título de `Request`, no por email —
  los usuarios descartables que crea `password-reset.spec.ts` (único spec que registra usuarios)
  no quedan cubiertos hasta que se extienda.
- CI: todavía no existe ningún workflow de GitHub Actions en el repo (verificado 2026-10-01, no hay
  directorio `.github/` ni en `main` ni en ninguna rama) — falta escribirlo desde cero. Va a
  necesitar, además, un Personal Access Token nuevo que el usuario tiene que crear a mano y cargar
  como secret (`CROSS_REPO_PAT`) para el checkout cruzado de `specialist-be`/`specialist-fe`/
  `specialist-admin` (los tres privados). Por ahora la suite solo corre local, contra las tres apps
  levantadas a mano.
- `review-moderation.spec.ts`, `whatsapp-followup.spec.ts` y `review-bidirectional.spec.ts`
  necesitan `WHATSAPP_PROVIDER=local` en el `specialist-be` contra el que corren (solo para que el
  envío *saliente* de `trigger-followup` no intente mandar un WhatsApp real a un teléfono falso del
  seed — la simulación de respuesta en sí no tiene esa dependencia, ver `specialist-e2e/CLAUDE.md`).
- `review-bidirectional.spec.ts` no cubre el timeout de 14 días del doble-ciego (no testeable sin
  manipular tiempo real, solo se ejercita el reveal sincrónico al aprobar ambas reviews) ni reviews
  de proveedor `Company` (las cuentas seed fijas no incluyen una company fácil de llevar por todo
  el ciclo de vida de un request sin agregar seed data nueva).
- Ampliar cobertura más allá del alcance inicial (registro de usuario nuevo, perfiles de empresa)
  queda para después.
- `match-notification.spec.ts` no verifica el envío de WhatsApp en sí (el handler lo manda directo
  contra el adapter, salteando el pipeline genérico — ver Backend → Notificaciones/WhatsApp), solo
  la notificación in-app; suficiente señal por ahora, pero revisar si vale la pena agregar
  verificación del envío cuando el dispatch genérico de WhatsApp se complete.
