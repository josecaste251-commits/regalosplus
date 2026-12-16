# Panel de la tienda: cómo editar tu catálogo

Tu catálogo tiene su propio **panel de administración**. Desde ahí cambiás todo tú
misma, desde cualquier teléfono, sin depender de nadie.

## Cómo entrar

- Abrí tu catálogo y, al final de la página, tocá **"Acceso para la tienda"**.
  (También podés ir directo a `https://josecaste251-commits.github.io/regalosplus/admin/`)
- Escribí tu **contraseña** y tocá **Entrar**.
- Si dejás marcado **"Recordar en este teléfono"**, la próxima vez entrás directo.

> Consejo: guardá la contraseña en tu teléfono cuando te lo ofrezca.

---

## Agregar una foto a una sección que ya existe

1. Arriba, tocá la sección. Ejemplo: **Arreglos florales**.
   Vas a ver todas las fotos que ya tiene.
2. Tocá **+ Agregar fotos** y elegí la foto (o varias) de tu galería.
3. Esperá el mensaje **"Listo: 1 foto(s) en Arreglos florales. Escribí la descripción."**
   No cerrés la página mientras sube.
4. La foto nueva queda marcada con un borde verde y el cursor ya está en la
   **Descripción**: escribí qué incluye, tamaño, colores, etc.
5. Si querés, cambiá el **nombre** (el texto en negrita debajo de la foto).

No hace falta crear otra sección: la foto entra en la sección en la que estás.
El borde blanco sobrante de la foto se recorta solo, para que se vea igual que las demás.

## ¿Ya se ve en el catálogo?

Se guarda solo. Mirá el aviso de arriba, debajo de "Panel de la tienda":

| Dice                                             | Significa                                  |
|--------------------------------------------------|--------------------------------------------|
| Guardando… / Cambios por guardar…                | Se está guardando. Esperá.                 |
| Guardado. Apareciendo en el catálogo (1–2 min)…  | Guardado; el catálogo se está actualizando. |
| **Publicado: el catálogo está al día**           | **Listo. Tus clientes ya lo ven.**         |

Para revisarlo como lo ven tus clientes, tocá **Ver catálogo**.

---

## Otras cosas que podés hacer

- **Cambiar descripción o nombre:** tocá el texto debajo de la foto y escribí.
  Las fotos sin descripción tienen la etiqueta **"Falta descripción"**.
- **Pasar una foto a otra sección:** en **Sección**, elegí la correcta.
- **Quitar una foto del catálogo:** tocá la **×** en la esquina de la foto y confirmá.
- **Ver la foto grande:** tocá la foto.
- **Ordenar o renombrar secciones:** **Menú → Ordenar secciones**, flechas ↑ ↓ y **Guardar orden**.
- **Cambiar tu contraseña:** **Menú → Cambiar contraseña**. Sirve al instante en todos los teléfonos.
- **Salir:** **Menú → Cerrar sesión** (por ejemplo, si usaste un teléfono prestado).

---

## Para el programador (una sola vez)

El panel guarda en este repositorio de GitHub. La clave de GitHub queda **cifrada**
con la contraseña de la tienda en `precios/acceso.json`; sin la contraseña no sirve.

1. En GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories → regalosplus**.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Expiration: la más larga que permita GitHub.
5. Abrí `https://josecaste251-commits.github.io/regalosplus/admin/`. Como todavía no hay
   acceso, aparece **"Configurar el acceso"**: pegá la clave, elegí la contraseña de la
   tienda (8 caracteres o más) y tocá **Guardar acceso**.
6. Pasale la contraseña a la dueña. Listo: desde ahí ella es autónoma.

**Si la clave de GitHub vence:** el panel le avisa a la dueña 30 días antes (cuando GitHub
informa la fecha). Para renovarla: crear una clave nueva y en el panel ir a
**Menú → Configuración técnica**, o en la pantalla de entrada **"Olvidé mi contraseña"**
(pide la clave de GitHub y una contraseña nueva).
