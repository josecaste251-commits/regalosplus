# Panel de la tienda: cómo editar tu catálogo

> Tus clientes solo pueden **ver** el catálogo. Editar únicamente se puede desde el panel, con tu contraseña.
> Estas mismas instrucciones están en el panel: **Menú → Ayuda**.

Tu catálogo tiene su propio **panel de administración**. Desde ahí cambiás todo tú
misma, desde cualquier teléfono, sin depender de nadie.

## Cómo entrar

- Abrí tu catálogo y, al final de la página, tocá **"Acceso para la tienda"**.
  (También podés ir directo a `https://josecaste251-commits.github.io/regalosplus/admin/`)
- Escribí tu **contraseña** y tocá **Entrar**. Si querés ver lo que escribís, marcá **Mostrar contraseña**.
- Si dejás marcado **"Recordar en este teléfono"**, la próxima vez entrás directo.

> Consejo: guardá la contraseña en tu teléfono cuando te lo ofrezca.

---

## Agregar un arreglo (foto + descripción + sección)

1. Tocá **+ Agregar arreglo**.
2. **Foto:** tocá el recuadro y elegí la foto de tu galería.
3. **Sección donde va:** elegí la sección (viene marcada la que estabas viendo).
4. **Nombre** y **Descripción:** qué incluye, tamaño, colores, etc.
5. Tocá **Publicar arreglo** y esperá el mensaje **"Listo: … quedó en …"**.
   No cerrés la página mientras sube.

El panel te lleva a esa sección y deja el arreglo nuevo marcado con un borde verde.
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
  Si te equivocaste: tocá **Deshacer** enseguida, o más tarde **Menú → Fotos quitadas → Volver a poner**.
- **Ver la foto grande:** tocá la foto.
- **Secciones:** **Menú → Secciones**. Flechas ↑ ↓ para el orden, nombre y descripción,
  **+ Agregar sección** para crear una nueva, y **Quitar sección** para quitarla
  (te pregunta a qué sección pasar sus fotos). Al final, **Guardar orden**.
- En el catálogo tus clientes ven **solo secciones**, nunca todos los arreglos mezclados.
  Una sección sin fotos no se muestra hasta que le agregués su primer arreglo.
- **Portadas:** la **★** de una foto la pone como portada de su sección o como foto principal del inicio.
- **Contacto, horario, dirección, redes y textos del inicio:** **Menú → Datos de la tienda**.
- **Descripción de una sección:** **Menú → Secciones**.
- **Cambiar tu contraseña:** **Menú → Cambiar contraseña**. Sirve al instante en todos los teléfonos.
- **Si olvidás la contraseña:** en la entrada, **"Olvidé mi contraseña"**, escribí tu **código de recuperación** y elegí una nueva.
  (El código te lo muestra el panel una sola vez: guardalo en una foto o en papel.
  Si lo perdés, **Menú → Crear código de recuperación nuevo**.)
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
   acceso, aparece **"Configurar el acceso"** (tiene un botón que abre GitHub en la página
   de crear la clave): pegá la clave, elegí la contraseña de la tienda (8 caracteres o más)
   y tocá **Guardar acceso**.
6. El panel muestra el **código de recuperación**. Pasale a la dueña la contraseña y ese
   código (que le saque foto). Listo: desde ahí ella es autónoma, incluso si olvida la contraseña.

**Importante:** el sitio vive en la cuenta de GitHub `josecaste251-commits`. Si esa cuenta
se borra o el repositorio se hace privado sin GitHub Pages, el catálogo deja de verse.

**Si la clave de GitHub vence:** el panel le avisa a la dueña 30 días antes (cuando GitHub
informa la fecha). Para renovarla: crear una clave nueva y en el panel ir a
**Menú → Configuración técnica**, o en la pantalla de entrada **"Olvidé mi contraseña"**
(pide la clave de GitHub y una contraseña nueva).
