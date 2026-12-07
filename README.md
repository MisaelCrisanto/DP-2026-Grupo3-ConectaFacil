# ConectaFácil

Proyecto Final de Diseño de Patrones (100000SI47) · UTP · 2026 – Ciclo 2 Agosto · Grupo 3
Tecnologías: HTML, CSS y JavaScript (sin dependencias).

## Integrantes

| Nombre | Código |
| --- | --- |
| Gutiérrez Sernaque Eduard Denilson | U21322298 |
| Rubio Roman Carlos Martin Emilio | U24228876 |
| Nonajulca Christopher Xavier | _(completar)_ |
| Crisanto Barranzuela Misael Alexander | U24230925 |
| Calle Calva Bayron Gabriel | U24256362 |

## Problema que resuelve

Enviar mensajes, guardar contactos y buscar en Internet sin controles genera contactos inválidos o duplicados, enlaces inseguros y mensajes sin revisar. ConectaFácil ofrece una interfaz sencilla para estas tres tareas, con validaciones y comportamientos controlados mediante patrones de diseño.

## Patrones aplicados

### 1. Proxy (estructural)

Un Proxy controla el acceso a otro objeto: tiene la misma interfaz que el objeto real, hace comprobaciones y solo entonces delega. Se usa en dos operaciones.

| Rol | Almacenamiento | Navegación |
| --- | --- | --- |
| Subject | `AlmacenContactos` | `Navegador` |
| RealSubject | `AlmacenReal` | `NavegadorReal` |
| Proxy | `AlmacenProxy` | `NavegadorProxy` |

- **Almacenamiento de contactos:** `AlmacenReal` lee y guarda en `localStorage`. `AlmacenProxy` ofrece `leer()` y `guardar()`, pero antes de guardar comprueba que los datos tengan formato correcto, que el nombre tenga al menos 2 caracteres, que el teléfono tenga entre 7 y 15 dígitos y que no haya números duplicados. También controla los errores del almacenamiento.
- **Navegación web:** `NavegadorReal` abre una dirección. `NavegadorProxy` comprueba que haya conexión y que la dirección sea válida y use HTTPS antes de permitirlo.

**Cómo demostrarlo:** guarda un contacto con teléfono no válido o repetido → consola `[Proxy] BLOQUEADO`. Guarda uno válido → `[Proxy] Guardado permitido`.

### 2. State (comportamiento)

State permite que un objeto cambie su comportamiento según su estado actual. Cada estado es una clase y el contexto guarda el estado vigente.

| Rol | Formulario de contactos | Revisión de mensajes |
| --- | --- | --- |
| Context | `FormularioContacto` | `FlujoMensaje` |
| State | `EstadoFormulario` | `EstadoMensaje` |
| ConcreteState | `EstadoCreando`, `EstadoEditando` | `EstadoEscribiendo`, `EstadoRevisando`, `EstadoListo` |

- **Formulario de contactos:** `EstadoCreando` configura el formulario para agregar un contacto; `EstadoEditando` lo configura para reemplazar el contacto seleccionado. Cada estado define el título, el botón y su propia operación `guardar()`.
- **Revisión de mensajes:** `FlujoMensaje` analiza el texto y cambia de estado. `EstadoEscribiendo`: el campo está vacío y no permite continuar. `EstadoRevisando`: hay sugerencias y pregunta si se desea continuar. `EstadoListo`: no hay sugerencias y permite continuar. Cada estado define su `vista()` y su `pregunta()`.

**Cómo demostrarlo:** en "Hablar con alguien" agrega un contacto y pulsa "Editar" (cambian el título y el botón). En "Enviar mensaje" escribe `hola` (sugerencias) y luego `Hola, ¿cómo estás?` (revisión completada).

### Cómo trabajan juntos

Al guardar un contacto: **State** decide la operación (agregar o reemplazar), **Proxy** valida los datos y, si son correctos, `AlmacenReal` los guarda. State determina qué operación se hace; Proxy controla si se permite.


