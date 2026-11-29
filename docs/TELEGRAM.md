# 🗺️ Telegram: cómo usarlo sin depender de él

Documento de referencia para V2. Todo lo que sigue está comprobado en la
documentación oficial (`core.telegram.org`, `telegram.org`) a fecha de
**26/11/2026**. Lo marcado como *inferencia* es deducción técnica nuestra.

> Nota: `developers.telegram-free.org` **no** es un dominio de Telegram (TLS
> autofirmado y 403). No usarlo como fuente.

---

## 1. La decisión: la identidad es nuestra

**Telegram es un canal, no el proveedor de identidad.**

- Los usuarios, las cuentas, las sesiones y las contraseñas son **nuestros**
  (backend Rust, base de datos nuestra).
- El bot de Telegram es **un cliente más** del backend, con la misma
  funcionalidad que la app: apuntar comidas, ver el día, el banco semanal, la
  biblioteca… **no es un mando a distancia de la app**.
- La atribución: *«Powered by Telegram»* con enlace a los términos de
  Telegram y a nuestra política de privacidad.

Esto además **evita** todo el interrogante del login de Telegram (OIDC,
BotFather, `client_secret`, dominios registrados) y nos deja ser
independientes de sus decisiones.

### Cómo se enlaza un chat de Telegram con una cuenta nuestra

El patrón está documentado por Telegram como deep linking con token de
autenticación:

> *"It could be … an authentication token to connect the user's Telegram
> account to their account on another platform."*
> — [core.telegram.org/bots/features#deep-linking](https://core.telegram.org/bots/features#deep-linking)

- La app muestra un **token de acceso** (el sistema `NTR1-XXXX-XXXX-XXXX` que
  ya existe en V1).
- El usuario lo envía al bot (`/start NTR1-...`) o pulsa el botón con deep
  link `https://t.me/<bot>?start=NTR1-...`.
- El bot valida el token, lo vincula a la cuenta y **empieza a servirle**.

**Restricciones documentadas del deep linking**: el token admite `[A-Za-z0-9_-]`
y **máximo 64 caracteres**.

---

## 2. Lo que SÍ vamos a usar de Telegram

| Recurso | Uso previsto | Nota oficial |
|---|---|---|
| Bot API | Canal de mensajes y notificaciones | — |
| Teclados en línea y teclado persistente | La UI del bot | — |
| Force reply | Pedir datos (peso, altura, %) | — |
| Deep linking `?start=<token>` | Enlazar el chat con la cuenta | máx. 64 chars |
| Mini App (webview del cliente de Telegram) | **UI de app dentro de Telegram**, si se aprueba el diseño | `initData` firmada |
| Sticker pack | Los stickers de estado | — |

### La Mini App: qué se puede y qué no

- La identidad llega en `initData` (query string firmada por el cliente).
  **Validación en servidor** (obligatoria):
  ```
  secret_key      = HMAC_SHA256(bot_token, "WebAppData")
  data_check_string = <campos ordenados alfabéticamente, "key=value", "\n">
  valido si hex(HMAC_SHA256(data_check_string, secret_key)) == hash
  ```
  Para validar sin conocer el token del bot: la firma **Ed25519** (`signature`)
  con el prefijo `"<bot_id>:WebAppData\n"` y las claves públicas de Telegram.
- `initData` **no caduca por diseño oficial**: solo hay `auth_date` para que
  el backend defina su propia ventana de validez.
- **Una Mini App NO se puede embeber en una app de escritorio de terceros**
  (Tauri): la `initData` la firma el cliente de Telegram; en un WebView propio
  llega vacía. *Inferencia técnica a partir de la arquitectura documentada.*
- Si dentro de la Mini App el usuario **se autentica con nuestras
  credenciales** (no con su identidad de Telegram), no estamos usando la
  identidad de Telegram en absoluto: coherente con la decisión del §1.

---

## 3. Obligaciones con las políticas (las cumplimos todas)

Fuente principal: [telegram.org/tos/bot-developers](https://telegram.org/tos/bot-developers)
(«Third Party Apps» = bots **y** Mini Apps) y
[core.telegram.org/bots/faq](https://core.telegram.org/bots/faq).

| Obligación | Qué hacemos |
|---|---|
| **§4.2** Borrar datos a petición y cuando dejen de ser necesarios | `/olvidarme` ya existe en V1; en V2 borra también el cierre semanal. En la app: «borrar mis datos» en un clic. |
| **§4.3** No recolectar más de lo esencial; consentimiento explícito y revocable | Solo pedimos lo que hace falta para el cálculo; el test inicial es **opcional** y se puede saltar. |
| **§4.4** Cifrado en reposo, claves separadas, verificar los datos de autenticación | SQLite cifrado (SQLCipher) o cifrado de campos; el token de acceso se guarda **hasheado** (SHA-256, como en V1). |
| **§5.2(b)** Prohibido el spam y los mensajes no solicitados | El bot **solo** escribe a quien le ha escrito o ha enlazado su token. Sin Difusión en frío. |
| **§5.2(e)** No usar Bot Platform para construir servicios externos que se desvíen del uso previsto | **El bot es un cliente completo del backend**, no un envoltorio de la app: apuntar comidas, ver el día, el plan, el consejo, la biblioteca. La app es el mismo producto en otro cliente. |
| **§5.2(i)** No difundir datos de terceros sin consentimiento | No reenviamos mensajes del chat a ningún sitio. |
| **§5.3** Interfaz complementaria, sin hacerse pasar por el sistema | El bot se identifica como openPic y no imita notificaciones del sistema. |
| **§7 / §4, §6.2** Política de privacidad obligatoria | `telegram.org/privacy-tpa` como base; botón «Privacy Policy» en el Settings de la Mini App. |
| **§6.2** Bienes digitales solo con **Telegram Stars** | Si alguna vez cobramos desde una Mini App, va con Stars. Un binario autopagado de escritorio, no. |
| **§7** Cripto solo TON | No usamos cripto. |
| **API Terms (TDLib)** | Si algún día usamos TDLib: sin acting on behalf sin consentimiento, «Unofficial» en el nombre, sin flood. |
| Límites de difusión | 1 msg/s por chat, 20 msg/min en grupo, ~30 msg/s global. El bot no hace difusión. |

### Sobre «usar sus usuarios»

Telegram **no** comparte la lista de usuarios de un bot con terceros: el bot
solo ve a quien le escribe. Lo que sí puede ver un bot es el `user_id` de
quien le habla. Por eso **no** scrapeamos nada y **no** usamos la identidad
de Telegram para crear cuentas: cada usuario se registra con nosotros
voluntariamente.

---

## 4. Lo que DESCARTAMOS (y por qué)

| Descartado | Por qué |
|---|---|
| **OIDC de Telegram** (`oauth.telegram.org`) | Queremos identidad propia. Además obliga a configurar *Allowed URLs* en BotFather y a depender de su ciclo de vida. (Documentado y funcionando, si alguna vez hace falta: Authorization Code + PKCE, `id_token` RS256 con `sub`, `preferred_username`, `name`, `picture`; sin `userinfo`.) |
| **Widget legacy** (`/setdomain`, `hash` con `SHA256(bot_token)`) | Está archivado en la propia documentación de Telegram. |
| **TDLib / cliente MTProto completo** | Ser un cliente Telegram es otro producto (y otra ToS). Solo si algún día hace falta leer/enviar mensajes desde la app. |
| **Embeber la Mini App en Tauri** | No hay contexto de Telegram (la `initData` llega vacía). *Inferencia técnica.* |
| **Cifrar el cliente web de Telegram en Tauri** | Es un cliente web de terceros dentro de nuestra app: gris en ToS y rompe la promesa de «los datos se quedan contigo». |
| **Enviar los mensajes del usuario a otro sitio** | Prohibido por §5.2(i)/§5.4(iv) de forma equivalente. |

---

## 5. Lo que sí nos faltaba mirar (pendiente de confirmar)

- [ ] Confirmar si el texto exacto de la atribución «Powered by Telegram» tiene
      una forma recomendada por Telegram para apps de terceros.
- [ ] Revisar si la Mini App Store exige algún requisito adicional de
      utilidad (§8.2.1: Telegram destaca las Mini Apps «popularity,
      functionality and usefulness»).
- [ ] Verificar los requisitos de la cuenta del bot para publicar (2FA, `/terms`,
      `/support`) si en algún momento hay una Mini App en la store.
