# ConectaFácil

Proyecto Final de Diseño de Patrones (100000SI47) · UTP · 2026 – Ciclo 2 Agosto · Grupo 3
Tecnologías: HTML, CSS y JavaScript (sin dependencias).

## Integrantes

| Nombre | Código | Usuario de GitHub |
| --- | --- | --- |
| Gutiérrez Sernaque Eduard Denilson | U21322298 | _(completar)_ |
| Rubio Roman Carlos Martin Emilio | U24228876 | _(completar)_ |
| Nonajulca Christopher Xavier | _(completar)_ | _(completar)_ |
| Crisanto Barranzuela Misael Alexander | U24230925 | _(completar)_ |
| Calle Calva Bayron Gabriel | U24256362 | _(completar)_ |

## Problema que resuelve

Enviar mensajes, guardar contactos y buscar en Internet sin controles genera contactos inválidos o duplicados, enlaces inseguros y mensajes sin revisar. ConectaFácil ofrece una interfaz sencilla para estas tres tareas, con validaciones y comportamientos controlados mediante patrones de diseño.

## Patrones aplicados

| Patrón | Tipo | Problema que resuelve | Clases participantes |
| --- | --- | --- | --- |
| **Proxy** | Estructural | Validar datos y condiciones antes de guardar contactos o abrir una página. | Subject: `AlmacenContactos`, `Navegador` · RealSubject: `AlmacenReal`, `NavegadorReal` · Proxy: `AlmacenProxy`, `NavegadorProxy` |
| **State** | Comportamiento | Cambiar el comportamiento del formulario y de la revisión de mensajes según el estado, sin `if/else` dispersos. | Context: `FormularioContacto`, `FlujoMensaje` · State: `EstadoFormulario`, `EstadoMensaje` · ConcreteState: `EstadoCreando`, `EstadoEditando`, `EstadoEscribiendo`, `EstadoRevisando`, `EstadoListo` |

Al guardar un contacto, State decide la operación (agregar o reemplazar) y Proxy valida antes de que `AlmacenReal` guarde en `localStorage`.

## Diagrama de clases

Ver [`docs/ConectaFacil.pdf`](docs/ConectaFacil.pdf) (diapositiva 6).

## Cómo ejecutar

No requiere instalación. Abre `index.html` en el navegador y, con `F12`, mira la pestaña Consola para ver los mensajes `[Proxy]` y `[State]`.

## Capturas

![Buscador](img/Buscador.jpeg)
![Guarda contacto](img/Guarda%20contacto.jpeg)
![Contacto guardado](img/contacto%20guardado.jpeg)
![Enviar mensaje en WhatsApp](img/enviar%20mensaje%20en%20whatsapp.jpeg)
