# 🗺️ Roadmap V2 — del bot a la app

Fases en orden. Cada una acaba con algo **usable** (aunque sea por terminal) y
con su commit. Nada de UI gráfica hasta que haya diseño aprobado.

---

## Fase 0 · Cimientos del workspace Rust

**Objetivo**: un repo Rust que compila, con CI, y el esquema de datos.

- [ ] Workspace Cargo: `backend/` (axum + sqlx + sqlite), `cli/`, `bot/`.
- [ ] `rust-toolchain.toml` fijo (estable) + `cargo fmt`/`clippy` en el CI.
- [ ] CI: `cargo test`, `cargo clippy -D warnings`, y el pipeline de Python
      (V1) sigue en verde mientras viva.
- [ ] Esquema SQLite en `backend/migrations/`:
      `users`, `sessions`, `access_tokens`, `meals`, `weights`, `sleep`,
      `my_meals` (la biblioteca), `products`, `weekly_savings`, `cache`.
      → Es el esquema de V1, con `telegram_id` como columna **opcional** de un
      canal, no como identidad.
- [ ] SQLite cifrado (SQLCipher) o cifrado por campo de los sensibles.
- [ ] Decidir el gestor de secretos: `.env` al principio; `keyring` después.

**Se acabó cuando**: `cargo build` pasa y el esquema migra limpio sobre una
base vacía.

---

## Fase 1 · El núcleo nutricional en Rust (Golden Master)

**Objetivo**: la lógica de V1 portada a Rust, **comportamiento idéntico**.

- [ ] `bmr.rs`: Mifflin-St Jeor, Katch-McArdle (con los rangos plausibles por
      referencia) y el punto medio.
- [ ] `tdee.rs`: el factor de actividad afinado por pasos, entrenamiento y
      trabajo; el desglose para poder explicarlo.
- [ ] `target.rs`: el objetivo diario, el déficit **semanal**, el techo del
      25% y el suelo de seguridad (1200/1500/1400).
- [ ] `calibration.rs`: el mantenimiento deducido de la ingesta real y la
      tendencia de peso (14 días de registros, 10 días entre pesos).
- [ ] `bank.rs`: el banco de ahorro semanal, el cierre por semana y el
      acumulado.
- [ ] `safety.rs`: sin déficit por debajo de IMC 18,5, por debajo de 18 años
      o en modo suave; el ritmo limitado al 1% del peso por semana.
- [ ] `advice.rs`: los consejos por fisiología (hierro, calcio, proteína,
      menopausia, tratamiento hormonal) **con sus fuentes en los comentarios**.
- [ ] `plan.rs`: el generador de planes por reglas (el de V1).
- [ ] `ingredients.rs`: la tabla de ~265 alimentos (copia del JSON de V1, con
      los tests que verifican la equivalencia).

**Golden Master**: un fichero de casos (entradas → salidas esperadas) generado
con la V1; el test de Rust reproduce cada caso. Si difiere, es un bug (o una
mejora deliberada, que se documenta).

**Se acabó cuando**: `cargo test` pasa el Golden Master completo.

---

## Fase 2 · La API + la TUI de terminal

**Objetivo**: poder usar openPic **desde la terminal**, con una UI decente.

- [ ] `axum`: `POST /login`, `POST /meals`, `GET /today`, `GET /week`,
      `GET /bank`, `GET /my-meals`, `GET /sleep`, `GET /plan`,
      `POST /my-meals`, `DELETE /my-meals/:id`.
- [ ] Autenticación: Argon2id para la contraseña, tokens de sesión opacos.
- [ ] `cli/` con **ratatui**: panels con el día, la barra semanal, el acumulado
      y la biblioteca; teclas para apuntar y para navegar.
- [ ] Modo `--json` para todo (tests y scripts).

**Se acabó cuando**: `openpic` en la terminal muestra el día, la barra y
permite apuntar una comida con dos teclas.

---

## Fase 3 · La identidad y el acceso desde Telegram

**Objetivo**: cuentas nuestras + el acceso desde Telegram con el token.

- [ ] `users`: alta con usuario (o email) + contraseña, Argon2id, verificación
      por correo cuando se pueda.
- [ ] El **test inicial opcional**: una pantalla corta de 6 preguntas
      (cómo te llamas, tus pronouns, tu referencia metabólica, tu % de grasa,
      tu sueño, tus gustos) con **saltar** en cada paso. Nada de esto es
      obligatorio para usar la app.
- [ ] `access_tokens`: los `NTR1-XXXX-XXXX-XXXX` (hasheados), con caducidad
      opcional y revocación.
- [ ] Enlazar un chat de Telegram: `/start NTR1-...` y deep link
      `t.me/<bot>?start=NTR1-...` (máx. 64 caracteres, `[A-Za-z0-9_-]`).
- [ ] El chat vinculado **solo** recibe mensajes si ha escrito antes o ha
      enlazado su token (política del ToS y del propio bot).

**Se acabó cuando**: una cuenta creada en la terminal puede enlazar su chat
de Telegram y recibir ahí sus mensajes.

---

## Fase 4 · El bot como cliente del backend

**Objetivo**: el bot deja de tener la lógica y la pide al backend.

- [ ] El bot (Rust o el de Python de V1) habla con la API del backend.
- [ ] Se **elimina** la duplicación: una sola implementación de la lógica.
- [ ] Se mantienen **todos** los comportamientos de V1: stickers, alternativas,
      salvaguardas, biblioteca, plan por reglas.
- [ ] «Powered by Telegram» + enlace a los términos y a nuestra privacidad.

**Se acabó cuando**: el bot y la terminal dan exactamente el mismo resultado
para los mismos datos (tests de paridad).

---

## Fase 5 · Diseño de la UI (OpenPencil) — **punto de aprobación**

**Objetivo**: decidir la interfaz **antes** de escribirla.

- [ ] Diseño con **OpenPencil** de:
  - [ ] el **panel diario** (barra, macros, ahorro de hoy);
  - [ ] la **semana** (banco, acumulado, semana a semana);
  - [ ] la **biblioteca** (las que más usas, añadir, variantes);
  - [ ] el **alta del test inicial** (corto, opcional, saltable);
  - [ ] el **login** (nuestro, con la promesa de datos en primer plano);
  - [ ] el **onboarding** (la promesa de «tus datos se quedan contigo»).
- [ ] **Revisión con el usuario**: lo aprueba o se itera.
- [ ] Hasta aquí, **nada de código de frontend**.

**Se acabó cuando**: hay un diseño aprobado.

---

## Fase 6 · La Mini App dentro de Telegram (si se aprueba)

- [ ] La UI aprobada, empaquetada como web app servida por el backend.
- [ ] `initData` validada en servidor (HMAC-SHA256 con
      `HMAC_SHA256(bot_token, "WebAppData")`; firma Ed25519 para terceros).
- [ ] Ventana de validez propia con `auth_date`.
- [ ] Login **nuestro** dentro de la webview (no la identidad de Telegram).
- [ ] Botón «Privacy Policy» (política estándar de Telegram como base).
- [ ] Tests E2E **en segundo plano sobre Wayland** (headless), con capturas
      como artefactos del CI.
- [ ] Mini App Store: cuenta del bot con 2FA, `/terms`, `/support`.

---

## Fase 7 · La app de escritorio (Tauri)

- [ ] La misma web app, empaquetada con Tauri.
- [ ] Login nuestro (usuario + contraseña) o **passkeys**.
- [ ] Notificaciones nativas; y el chat de Telegram como canal opcional.
- [ ] El modelo: Food-R1 local (el mismo `llama-server` de V1, con la API
      del backend) o remoto.

---

## Fase 8 · Pulido

- [ ] Exportar todo (CSV/JSON) y «borrar mis datos» en un clic (ToS §4.2).
- [ ] Sincronización entre dispositivos (si el usuario lo quiere): el backend
      es la fuente de verdad.
- [ ] Modo «solo terminal» y modo «app» con los mismos datos.

---

## ⚠️ Riesgos

| Riesgo | Mitigación |
|---|---|
| El usuario vueta la V2 y la V1 se queda sin mantenimiento | La V1 se mantiene en `main` con tag `v1.0.0` hasta que la V2 tenga paridad |
| La lógica Rust se desvía de la de Python | Golden Master en la Fase 1 + tests de paridad en la Fase 4 |
| La UI no se aprueba y se pierde el trabajo | El diseño se hace con OpenPencil y se aprueba **antes** de codificar |
| Dependencia de Food-R1 (pesado, local) | La API del modelo es una interfaz: se puede cambiar a remoto sin tocar el resto |
| Quebrar las políticas de Telegram | `docs/TELEGRAM.md` es la lista de comprobación; el bot es un cliente completo, no un envoltorio |

## 🔓 Decisiones pendientes

- [ ] ¿Backend único en Rust o el bot sigue en Python hablando con la API?
      (Recomiendo: Rust para la lógica, y el bot migra cuando la API esté
      lista.)
- [ ] ¿Base de datos local (SQLite por usuario) o servidor propio?
      («Tus datos se quedan contigo» pide local; la sincronización pide
      servidor. Decidir pronto.)
- [ ] ¿Passkeys o contraseña para el login?
- [ ] ¿Frontend: web app (React/Svelte/Vue) o algo más ligero? (Lo que mejor
      se me dé — aún por decidir cuando haya diseño.)
