# Banco Solidario Puntos — demostración

Sitio de demostración compilado (Angular 22). Funciona completo en el navegador con un servidor simulado: los datos se guardan en el almacenamiento local de tu navegador y no se envía nada a ningún servidor.

- **Sitio del participante:** ingresa con cualquier documento (por ejemplo `1712345678`) y cualquier código de 6 dígitos (por ejemplo `123456`). En el **primer ingreso** aparece la aceptación de Términos y condiciones y de la Política de privacidad (uso y tratamiento de datos); solo se pide esa vez.
- **Panel de administración:** `/admin` (usuarios de ejemplo por rol).

Esta carpeta solo contiene el resultado compilado; el código fuente está en un repositorio privado.

## Casos para probar
Ingreso con el código `123456`.

| Documento | Caso | Qué se ve |
|---|---|---|
| `1712345678` | Participante activa | Entra |
| `1712000004` | Registro pendiente (al cargar su alta queda aprobado) | Pantalla «pendiente» |
| `1712000003` | Pendiente con correo distinto al del Banco | Pantalla «pendiente»; en el panel sale «Correo no coincide» |
| `1712000001` | Registro rechazado | «No pudimos validar tus datos» |
| `1710366957` | Cuenta de baja | «Tu cuenta está inhabilitada» |
| `1710330402` | Cuenta bloqueada | Aviso de cuenta bloqueada |

Panel (`/admin`): `admin@bancosolidario.com` / `Admin#2026` → **Registro y bajas**. Los datos se guardan en tu navegador; si ya abriste la demo antes, borra los datos del sitio para ver los casos de ejemplo.
