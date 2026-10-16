# Proceso de desarrollo

Cómo se ha organizado el trabajo, qué flujo se ha seguido con Git y qué se ha aprendido durante el proyecto.

## Del diseño al código

1. **Primera exploración con Google Stitch**, que se descartó.
2. **Referencia visual generada con Lovable**, para definir la estructura de las páginas y el estilo.
3. **Diseño final en [Figma](https://www.figma.com/design/uWlhx5mhzDOsoaN3hQbVDj/Miel-chende)**, con versiones de escritorio y móvil, adaptado al negocio real. Las referencias generadas con IA planteaban la web como una tienda online, y el diseño se ajustó al modelo de solicitudes de pedido.
4. **Implementación en Vue**, trasladando los colores y las fuentes del diseño a variables de tema de Tailwind.

## Organización en Jira

El trabajo se ha organizado en **Jira**, con épicas, historias de usuario con criterios de aceptación, tareas y sprints.

- Cada rama y cada PR corresponden a una tarea concreta, y la descripción del PR indica su clave de Jira, por ejemplo *MC-74*.
- Las ampliaciones que quedaron fuera del alcance se registraron como **historias nuevas**, en lugar de descartarse, para que el siguiente paso quede documentado.

## Flujo de trabajo con Git

```
main  ←── solo recibe versiones estables (entrega)
  ▲
dev   ←── integración de todo el trabajo terminado
  ▲
feature/...  fix/...  docs/...  content/...   ←── una rama por tarea
```

1. Cada tarea empieza en una **rama nueva** creada desde `dev` actualizado.
2. Antes de cada commit se comprueba que todo funciona:
   - Frontend: `npx vitest run`, `npm run lint` y `git status`.
   - Backend: `./mvnw test`.
3. La rama se sube y se abre un **pull request a `dev`**, con una descripción estructurada: *Resumen*, *Cambios* y *Comprobaciones*.
4. Al terminar el proyecto, `dev` se fusiona en **`main`** tras una comprobación final, que incluye además `npm run build`.

**Convención de commits:** mensajes en inglés con prefijo de tipo (*Conventional Commits*): `feat:` para funcionalidades, `fix:` para correcciones, `test:`, `docs:`, `content:`, `style:` y `chore:`. El historial queda legible y cada commit cuenta una sola cosa.

## Estrategia de testing

| Nivel | Herramienta | Qué se prueba |
|---|---|---|
| Unitario | Vitest | Utilidades, mappers, validaciones, ciclo de estados y store de autenticación |
| Componentes y vistas | Vitest y Vue Test Utils | Cada vista con su comportamiento, sustituyendo los repositorios por *mocks*, sin necesidad del backend |
| Navegación | Vitest | Los guards del router: rutas privadas, de administrador y solo para visitantes |
| Extremo a extremo (E2E) | Playwright | Un recorrido real contra el backend: registro, solicitud de un producto y comprobación en *Mis solicitudes* |

En el backend, los tests de integración usan **Testcontainers** con MySQL real (ver la [wiki del backend](https://github.com/gmp395/mielchende-backend/wiki)).

## Lecciones aprendidas

Antes de este proyecto individual, en el bootcamp desarrollamos en equipo una aplicación de restaurante. El análisis de lo que falló allí guio varias decisiones de Miel Chende:

| Problema en el proyecto anterior | Decisión en Miel Chende |
|---|---|
| Los pedidos se borraban y se perdía el historial | **Estados en lugar de borrado**: las solicitudes avanzan o retroceden de estado y los artículos se despublican |
| El cliente no podía seguir su pedido | **Mis solicitudes**, con el estado y la explicación de cada paso |
| Control de acceso por roles débil | **Roles aplicados en el backend** y el usuario siempre obtenido del token, nunca de la URL |
| Estado global con variables sueltas | **Pinia** desde el principio |
| Llamadas a la API repartidas por los componentes | **Repository Pattern**: un único cliente HTTP que añade el token y trata los errores igual en toda la aplicación |
| Textos de estados escritos a mano en las vistas | **Constantes** para estados, categorías y etiquetas |
| Productos sin imagen | **Imagen por defecto** cuando falta o no carga |
| Sin tests de extremo a extremo | **Playwright** en el frontend y **Testcontainers** en el backend |
| Difícil de arrancar desde cero | **README reproducible**, con `.env.example` y administrador inicial creado automáticamente |

Durante el desarrollo también se corrigieron detalles que no estaban en el plan inicial, como impedir en el backend que se soliciten productos en estado *Próximamente*, aunque la web ya lo evitaba. La regla de negocio tiene que estar siempre en el servidor.

## Próximos pasos

- **Despliegue** en un servidor con HTTPS.
- **Notificaciones por email** en cada cambio de estado de una solicitud.
- **Subida de imágenes** desde el panel, en lugar de indicar una URL.
- **Detalle y categorías** para los artículos de Actualidad.
- **Informes de cobertura** de los tests.

---

[← Guía del panel de administración](Guía-del-panel-de-administración) · [Volver al inicio](Home)