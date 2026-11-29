# 📋 Tareas V2 — openPic

Formato ejecutable: contexto → pasos → criterios de aceptación → verificación.
Una tarea cada vez, con su commit. Nada se da por bueno hasta que los tests
pasan y el CI está en verde.

- [Fases y riesgos](docs/ROADMAP-V2.md)
- [Políticas de Telegram y decisiones](docs/TELEGRAM.md)

Comandos:

```bash
cargo fmt --check && cargo clippy --all-targets -- -D warnings
cargo test
python3 -m pytest tests/ -q --ignore=tests/test_live_model.py   # la V1, de referencia
```

---

## V2-01 · Workspace Rust + CI

**Estado**: pendiente · **Fase**: 0

### Pasos

1. `cargo new --lib backend` + workspace con `backend/`, `cli/`, `bot/`.
2. `rust-toolchain.toml` con la versión estable fijada.
3. CI: un job nuevo `rust` (fmt + clippy + test) **además** del de Python.
4. `backend/src/lib.rs` con los módulos vacíos de la Fase 1.

### Criterios

- [ ] `cargo build` y `cargo test` pasan en local y en CI.
- [ ] `clippy -D warnings` limpio.
- [ ] El CI de Python sigue en verde.

---

## V2-02 · Esquema SQLite + migraciones

**Estado**: pendiente · **Fase**: 0

### Contexto

El esquema de V1 (`foodbot/core/db.py`) ya está probado y funciona:
`users`, `tokens`, `meals`, `weights`, `targets`, `usage`, `cache`,
`weekly_savings`, `my_meals`, `products`, `sleep`, `aliases`.

En V2 `users` **no** lleva la identidad de Telegram: `telegram_id` es una
columna **opcional** de un canal, con su tabla `channels` (un usuario puede
tener varios canales: Telegram, email…).

### Pasos

1. `sqlx` con `migrations/` (una por versión).
2. Copiar el esquema de V1, separando `users` de `channels`.
3. Cifrado: decidir SQLite cifrado (SQLCipher) o por campo.
4. Script de migración desde una base de V1 (para no perder los datos de
   prueba).

### Criterios

- [ ] Migración limpia sobre base vacía y sobre una base de V1.
- [ ] Los datos de V1 sobreviven a la migración.

---

## V2-03 · El núcleo nutricional en Rust + Golden Master

**Estado**: pendiente · **Fase**: 1 · **Es el corazón**

### Contexto

La lógica de V1 está en `foodbot/core/nutrition.py`, `users.py`, `advice.py`,
`safety.py`, `mealplan.py` y `foodbot/data/ingredients.py`. Está probada y
documentada con fuentes.

### Pasos

1. `bmr.rs`, `tdee.rs`, `target.rs`, `calibration.rs`, `bank.rs`, `safety.rs`,
   `advice.rs`, `plan.rs`, `ingredients.rs`.
2. **Golden Master**: script en Python (en V1) que genera
   `backend/tests/golden.json` con casos (entrada → salida) de todas las
   funciones.
3. Test en Rust que reproduce cada caso y compara.

### Criterios

- [ ] El Golden Master pasa entero.
- [ ] Los números coinciden **exactamente** (no "aproximadamente").
- [ ] Cada módulo lleva la fuente de la evidencia en el comentario.

---

## V2-04 · API HTTP + autenticación

**Estado**: pendiente · **Fase**: 2

### Pasos

1. `axum` con: `/login`, `/meals`, `/my-meals`, `/weights`, `/sleep`,
   `/today`, `/week`, `/bank`, `/plan`, `/advice`, `/profile`.
2. Contraseñas con **Argon2id**; sesiones con tokens opacos (hash en la BD).
3. `GET /today` devuelve lo que el mensaje de hoy necesita (barra, macros,
   ahorro, banco).

### Criterios

- [ ] Un cliente de terminal puede hacer login y leer el día.
- [ ] Las contraseñas nunca se guardan en claro ni se registran en el log.

---

## V2-05 · La TUI de terminal (ratatui)

**Estado**: pendiente · **Fase**: 2

### Contexto

El usuario quiere «una UI de esas chulas para terminal». Es también la
forma más rápida de **fijar la API** antes de hacer la web app.

### Pasos

1. `cli/` con `ratatui`: paneles del día, de la semana y de la biblioteca.
2. Teclas: `↑↓` navegar, `Enter` apuntar, `d` registrar comida, `q` salir.
3. `--json` para todo (tests y scripts).

### Criterios

- [ ] Se ve el día con la barra, el ahorro de hoy y el estado del banco.
- [ ] Apuntar una comida son dos teclas.
- [ ] Se lee bien en 80×24.

---

## V2-06 · El test inicial opcional

**Estado**: pendiente · **Fase**: 3

### Contexto

Las tres promesas del README: datos que se quedan contigo, un test corto y
opcional para dirigirnos a la persona, y nunca «no comas».

### Pasos

1. Pantalla inicial: la promesa de datos (con enlace a la política) y el
   botón «Empezar».
2. El test: 6 preguntas, **todas saltables**:
   nombre, pronombres, referencia metabólica, % de grasa, sueño, gustos.
3. Lo que se responda se guarda; lo que no, se deja vacío y el bot lo
   deduce (o no lo dice).

### Criterios

- [ ] Se puede completar el test entero sin responder nada.
- [ ] Ninguna pregunta bloquea el uso de la app.
- [ ] Las respuestas se pueden cambiar y borrar.

---

## V2-07 · El bot como cliente del backend

**Estado**: pendiente · **Fase**: 4

### Pasos

1. El bot habla con la API del backend (el mismo contrato que la TUI).
2. Se borra la lógica duplicada de V1 (el bot deja de calcular nada).
3. «Powered by Telegram» + enlaces.
4. Tests de **paridad**: el mismo estado da el mismo mensaje en el bot y en
   la terminal.

### Criterios

- [ ] No queda lógica nutricional en el bot.
- [ ] El test de paridad pasa.

---

## V2-08 · Diseño de la UI con OpenPencil (**punto de aprobación**)

**Estado**: pendiente · **Fase**: 5 · **BLOQUEA la Fase 6 y la 7**

### Pasos

1. Diseñar con **OpenPencil**: panel diario, semana, biblioteca, test
   inicial, login y onboarding.
2. Revisar con el usuario.
3. Iterar hasta que **apruebe**.

### Criterios

- [ ] Hay un diseño aprobado por escrito.
- [ ] Hasta entonces, **cero código de frontend**.

---

## V2-09 · Mini App + tests E2E en Wayland headless

**Estado**: pendiente · **Fase**: 6 · **Depende de V2-08**

### Pasos

1. La UI aprobada, servida por el backend.
2. `initData` validada en servidor (ver `docs/TELEGRAM.md`).
3. Login nuestro dentro de la webview.
4. Tests E2E **headless sobre Wayland** (compositor de pruebas, sin
   pantalla) con capturas como artefactos.

### Criterios

- [ ] La `initData` se valida siempre en servidor.
- [ ] Los E2E corren sin pantalla y fallan si la UI se rompe.

---

## V2-10 · La app de escritorio (Tauri)

**Estado**: pendiente · **Fase**: 7 · **Depende de V2-08**

### Pasos

1. La misma web app en Tauri.
2. Login nuestro (usuario + contraseña o passkeys).
3. Notificaciones nativas; el canal de Telegram opcional.

### Criterios

- [ ] La app de escritorio y la web app comparten el 100% del código de UI.
