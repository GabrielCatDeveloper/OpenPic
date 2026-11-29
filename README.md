# openPic V2 — del bot a la app

> **Estado**: en construcción. La rama `main` (etiquetada `v1.0.0`) es la V1:
> el bot de Telegram que ya funciona. Aquí empieza la V2.

---

## 🎯 Qué queremos

Un producto de nutrición **propio**, con una interfaz de app de verdad. La
interfaz de Telegram se queda corta, así que la V2 **no** es un bot con
envoltorio: es una aplicación.

La identidad es **nuestra** (usuario + contraseña, en nuestra base de datos) y
Telegram queda como **canal opcional** para avisos, no como interfaz.

```
        ┌──────────────────────────────────────────────┐
        │  IDENTIDAD NUESTRA                           │
        │  usuario + contraseña (Argon2) + sesiones    │
        └──────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────┴─────┐        ┌──────┴──────┐       ┌──────┴───────┐
   │ App       │        │ CLI / TUI   │       │ Bot Telegram │
   │ (Tauri)   │        │ (ratatui)   │       │ (opcional:  │
   │ = el      │        │ = la misma  │       │  solo avisos)│
   │ producto  │        │   API       │       │              │
   └────┬─────┘        └──────┬──────┘       └──────┬───────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
              ┌───────────────┴───────────────┐
              │  BACKEND RUST                 │
              │  · toda la lógica nutricional  │
              │  · usuarios, sesiones, datos │
              │  · banco semanal, biblioteca   │
              │  · llama a Food-R1             │
              │  · SQLite cifrado              │
              └───────────────┬───────────────┘
                              │
                     ┌────────┴────────┐
                     │ Food-R1 (local) │
                     └─────────────────┘
```

### Por qué el bot es (como mucho) un canal

- **No hay UI dentro de Telegram.** Ni botón de menú, ni Mini App: la
  app es la app.
- El bot, si lo mantenemos, **solo avisa** («has comido 2.100 kcal, tu
  objetivo de hoy son 1.700»). Es un empujón, no la aplicación.
- Esto además nos quita de en medio el límite del ToS §5.2(e): no estamos
  construyendo un servicio externo sobre Bot Platform, porque **Bot Platform
  no es el producto**.
- Y hace el producto mejor: sin las limitaciones de los mensajes de 4.096
  caracteres, sin teclados de 3 filas, sin webviews.

Detalle de las políticas y de lo que descartamos:
**[docs/TELEGRAM.md](docs/TELEGRAM.md)**.

---

## 💙 Las tres promesas (lo primero que ve el usuario)

1. **«Tus datos se quedan contigo.»** Antes de nada: los datos son tuyos, en
   tu disco o en tu servidor. Se exportan en un botón y se borran en un botón.
   Nada de esto se vende ni se usa para entrenar nada.
2. **Un test corto y opcional** para saber cómo dirigirnos a esa persona
   (cómo llamarte, tus pronouns, tu referencia metabólica, tu % de grasa,
   tu sueño, tus gustos). **Todo saltable**: si prefieres, empieza sin
   responder nada.
3. **Nunca te diré que no comas.** El modelo es el **mantenimiento** y lo que
   quitas se guarda en el **déficit semanal**: un día tonto no rompe nada.

---

## 🧱 Decisiones ya tomadas

| Decisión | Por qué |
|---|---|
| **Identidad propia** (usuario + contraseña), no la de Telegram | Independencia total; Telegram no es el producto. |
| **Telegram = canal opcional**, sin UI dentro | La interfaz de Telegram se queda corta. |
| **Backend en Rust** (axum + SQLx + SQLite) | Un solo lugar con la lógica; los clientes son finos. |
| **El modelo solo para lo que no se sabe** (la foto de lo recién hecho) | Food-R1 es un modelo de calorías: no inventa política nutricional ni estructura un plan. |
| **Tauri para el escritorio**; el frontend es nuestro | Se siente como app y es el mismo backend. |
| **La TUI de terminal primero** (ratatui) | Se puede hacer ya, sin diseño gráfico, y **fija la API** del backend. |
| **El frontend no se toca hasta que lo apruebes** | El diseño se hace con OpenPencil y se aprueba antes de escribir una línea de UI. |

---

## 📦 Lo que hay

```
openPic/
├── backend/          # RUST: la lógica, la API y la CLI  ← empieza aquí
├── desktop/          # TAURI: la app de escritorio      ← después
├── bot/              # el bot de Telegram, como canal opcional
├── foodbot/          # V1 (python) — la referencia de la lógica
└── docs/
    ├── TELEGRAM.md   # políticas, lo descartado y por qué
    ├── ROADMAP-V2.md # las fases
    └── TASKS.md      # las tareas, en formato ejecutable
```

## 🔗 La relación con la V1

La V1 (rama `main`) **ya tiene la lógica de negocio completa y probada**:

- Motor nutricional: mantenimiento (Mifflin / Katch-McArdle / punto medio),
  déficit semanal, calibración con los datos reales del usuario.
- Banco de ahorro semanal y barra acumulada.
- Stickers de estado, alternativas saciantes y salvaguardas de salud mental.
- Biblioteca de comidas, catálogo de productos, lectura de etiquetas.
- Sueño, franjas, consejo específico por fisiología.

**La V2 no reescribe esa lógica: la traslada a Rust** (mismo comportamiento,
mismos tests, Golden Master para comparar). La V1 sigue siendo la referencia
y el respaldo: si la V2 falla, la V1 funciona.

---

## 🛠️ Cómo se trabaja aquí

- **Una tarea cada vez**, con su commit (ver [docs/TASKS.md](docs/TASKS.md)).
- Nada se da por bueno hasta que los tests pasan y el CI está en verde.
- La UI **no se escribe hasta que apruebas el diseño** hecho con OpenPencil.
- Los tests de UI end-to-end corren **en segundo plano sobre Wayland**
  (headless), no a pantalla.
