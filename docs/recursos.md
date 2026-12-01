# Recursos: identificadores, accesos y material

> **Estado: vivo** · revisado 2026-11-18

**Lo que cuesta recuperar y no se deduce del código.** URLs, slugs, IDs de proyecto y dónde vive
el material que entrega Mario. Todo lo de aquí está verificado; cada bloque dice cuándo y cómo.

> Escrito el 2026-09-07 volcando lo que solo vivía en la memoria local del agente en el HP. Ver
> `trabajar-con-mario.md` para el porqué.

**Aquí no hay secretos.** Los tokens (`META_CAPI_TOKEN`) y las claves viven en las variables de
entorno de Vercel, nunca en el repo. Si algo de esta lista se convierte en secreto, se saca de
aquí.

---

## 1. Vercel

Equipo **«Rodz»**, plan Hobby.

| Qué | Valor |
|---|---|
| `teamId` | `team_dzfwjJHBTpUaYzJCkDOSQICq` |
| slug del equipo | **`rodz-dev`** |
| Proyecto `cokima` | `prj_EdHpUZSUL08uIpraAMtuKDvrt5Iu` · Root Directory `apps/cokima` |
| Proyecto `ochoa` | `prj_T4mNHTefzsFNiZChLDgxQ8JxIlEy` · Root Directory `apps/ochoa` |
| Proyecto `grupo-tombo` | `prj_8h2E9XxqXaCYuUOwXuQvVst3KI2X` · Root Directory `apps/grupo` (creado el 2026-11-23) |

**El slug cambió** —era `rodzs-projects-1c289ef0`— y con él cambiaron **todos los alias**. Si un
enlace de preview de un documento viejo devuelve 404, es esto. Verificado el 2026-08-17.

**Cada rama tiene su alias fijo, no solo `preview`.** El patrón es:

```
https://<proyecto>-git-<rama-con-guiones>-rodz-dev.vercel.app
```

- `https://cokima-git-preview-rodz-dev.vercel.app`
- `https://ochoa-git-preview-rodz-dev.vercel.app`

**Desde el 2026-10-26 se trabaja solo en `preview`** (`estado.md` §1), así que lo que se le
enseña a Mario está en los dos alias de `preview`. La excepción, pedida por Mario el 2026-10-28,
son las ramas de prueba para ver una propuesta en la web antes de decidir (`estado.md` §0):

- `https://ochoa-git-feat-inicio-vivo-rodz-dev.vercel.app` — la home viva como quedó en la rama.
  Desde el 2026-10-29 está entera en `preview`, con lo que Mario eligió en el probador encima
  (`ochoa-inicio-vivo.md`): para ver lo vigente, el alias de `preview`. La rama se borró el
  2026-10-30, pero el alias sigue asignado a su último despliegue (API de Vercel, ese día).
- `https://ochoa-git-feat-inicio-paralaje-rodz-dev.vercel.app` — el Inicio en paralaje, parado
  ese mismo día.
- `https://cokima-git-feat-cokima-brasa-rodz-dev.vercel.app/brasa/` — el boceto Brasa de Cokima
  como página suelta, solo unas horas del 2026-10-31: ese mismo día Brasa pasó a ser la web de
  Cokima en `preview` (`cokima-el-rediseno.md` §3). Para ver lo vigente, el alias de `preview`, con una
  dirección por sección: `/carta`, `/nosotros`, `/visitanos` y `/reservas`.

**Notas de operación:**

- Las previews construyen sin `SITE_URL` y salen con `x-robots-tag: noindex`.
- El **conector MCP de Vercel funciona** en sesiones de terminal (`list_teams` → `list_projects` →
  `list_deployments`). **El CLI `vercel` no está instalado.**
- **Pero puede haber dos conectores de Vercel, y uno puede no ver nada.** El 2026-11-18, en el Mac,
  el del plugin `vercel` respondía bien a `get_auth_user` y `list_teams` y devolvía **cero
  proyectos** en `rodz-dev` (y 404 al pedir `cokima` por su ID); el otro conector de Vercel listaba
  los 18. Si un conector dice que no hay proyectos, probar con el otro antes de creer que se han
  borrado.
- No sondear las previews en bucle: ver `metodo.md` §3.

El reparto de proyectos, el `ignoreCommand` por app y la resolución de `SITE_URL` están en
`deploy.md`.

### Los dominios: todos en la misma cuenta de DonDominio

Visto en el panel el 2026-11-23. **Todos en renovación manual**: si nadie los renueva, caducan y se
caen la web y el correo.

| Dominio | Caduca | Qué hay |
|---|---|---|
| `cokima.es` | 2027-06-24 | Web de Cokima en Vercel; correo y hosting en DonDominio |
| `grupotombo.com` | 2027-08-24 | WordPress del grupo en el hosting de DonDominio; **correo activo** (MX `mx01.dondominio.com`) |
| `grupotombo.es` | 2027-08-24 | Aparcado; sin MX |
| `tasquitalosochoa.es` | 2027-08-24 | Web de Ochoa en Vercel; sin MX |
| `tasquitalosochoa.com` | 2027-08-24 | Redirige a la web de Ochoa; sin MX |

En la misma cuenta está `phsport.es`, que caduca el 2027-03-02 y es de otro proyecto.

**Los certificados de las tres webs los emite y renueva Vercel solo** (Let's Encrypt). Los avisos de
DonDominio de «certificado SSL a punto de caducar» son de su hosting, que ya no sirve ninguna web: no hay
que hacer nada con ellos. El 2026-12-01 el cliente renovó el de `grupotombo.com` en DonDominio, hasta junio
de 2027. No hacía falta, pero tampoco cambia nada: ese mismo día la web seguía en Vercel con su
certificado de Let's Encrypt y el correo en `mx01`. Lo que no conviene es dar de baja el hosting de
DonDominio sin mirar antes si el correo va en el mismo plan.

---

## 2. Reservas y medición

**CoverManager — slugs reales:**

- Cokima: `restaurante-cokima`
- Los Ochoa: `tasquita-los-ochoa`
- Iframe: `https://www.covermanager.com/reservation/module_restaurant/{slug}/{spanish|english}`

**Lo que acepta el iframe en la URL, medido contra el motor el 2026-10-05.** Sale del plugin
oficial de WordPress (`plugins.svn.wordpress.org/covermanager/trunk/covermanager.php`, de 2017,
escrito por el autor de CoverManager), que es la única documentación técnica que hay:

- **`?template=`** — CoverManager solo anuncia `trans-white` y `trans-black` (dos hojas suyas en
  `/css/modulo/`). **Con una URL absoluta, el motor la enlaza como hoja de estilo, la última del
  `<head>`**, por detrás de Bootstrap 3, jQuery UI 1.10 y sus estilos en línea. Acepta la URL
  codificada (`https%3A%2F%2F…`). Es la vía de la piel de Ochoa y, desde el 2026-11-02, de la de
  Cokima (`estado.md` §0). **No está
  documentado para URLs**: si lo retiran, el motor vuelve a su aspecto de serie y sigue reservando.
  Tiene que ser `https`: el motor no carga una hoja de `http://localhost`, así que en local la piel
  no se ve.
- **En el navegador de pruebas, el iframe dentro de la página local da `403`** (lo corta CloudFront,
  delante del motor); la página del motor abierta directamente da `200`. Por eso la piel se mide
  abriendo esa página e inyectándole la hoja construida (2026-11-02, Cokima; antes, Ochoa).
- **`?source=`** — el plugin reenvía el `source` de la URL de la página. Parece etiquetar el origen
  de la reserva dentro de CoverManager (en el panel se ven reservas marcadas «CH: Google»). **Sin
  probar.**
- **El alto del iframe lo ajusta iframeResizer v3.6.1**, en dos mitades: la de nuestra página está
  en `/js/iframeResizer/iframeResizer.min.js` y la de dentro la carga el motor. **La ruta vieja,
  `/js/iframeResizer.min.js`, da 404** y dejaba el iframe en 550px con scroll propio; se cambió en
  `BookingEmbed` el 2026-10-05, para las dos casas.
- **El pago no es del motor:** lo pinta Stripe en su propio iframe (`#payment-elements`), y
  ninguna hoja nuestra lo alcanza.
- **El motor trae el reCAPTCHA de Google montado y apagado** (`useRecaptcha = 0` en la página de
  Ochoa). Es el freno contra reservas falsas de bots; no se sabe si se enciende desde el panel o
  pidiéndolo a soporte. **Aparcado por Mario el 2026-10-05.** Bloquear que otras webs incrusten el
  iframe no protegería nada: un bot va directo a la página pública del motor.
- **El panel** (backoffice) lo tiene Mario desde el 2026-10-05; el inicio de sesión pide un código
  de verificación. Su menú de Configuración solo enseña «Planos de sala» y «Reservas» (turnos y
  aforo): **no se ha encontrado ninguna opción de aspecto del motor**, ni hace falta para la piel.

**Medición heredada de la web WordPress vieja:**

- GTM del grupo: `GTM-KW58ZDS` — **compartido por las dos marcas. Recomendado separarlos.**
- Píxel de Meta: `6251807501500238` — también compartido. **Recomendado uno por marca.**

Ambas recomendaciones están **bloqueadas por accesos del cliente**; ver `estado.md` §7.

---

## 3. Las webs actuales y las fuentes de contenido

**Webs a sustituir** (WordPress + Flatsome):

- https://www.grupotombo.com/cokima-kitchenmadness/
- https://www.grupotombo.com/tasquita-los-ochoa/

**Imágenes de las cartas oficiales** — son la fuente de la transcripción que hay en
`packages/content`. Si hay duda sobre un plato, se mira aquí, no se deduce:

- Cokima: `/wp-content/uploads/2026/03/Carta-cokima-esp.jpg` · EN: `Carta-cokima-eng.jpg`
- Los Ochoa: `/wp-content/uploads/2025/09/Los-Ochoa-Carta-SEPT2025-ESP.jpg` · EN: `...-ENG.jpg`

**Bocetos validados** (artifacts privados de Mario, de la fase de propuesta):

- Cokima: https://claude.ai/code/artifact/1310ef1a-9b31-4a91-829a-8740df5c1bb4
- Los Ochoa: https://claude.ai/code/artifact/b716368e-80d1-48b6-ae95-83f3cee20043

**La web del grupo, en maqueta** (artifact privado de Mario, 2026-11-23):
https://claude.ai/artifact/JwoAj2PWR3kk95P9D5WQYc

### El Drive de los restaurantes (acceso desde el 2026-11-23)

Es la carpeta compartida del equipo de los restaurantes, la que ofreció Lorena el 2026-11-13, y es
**la fuente más al día** para material: fotos, vídeos, cartas y logos. Mario tiene acceso de lectura
con su cuenta de Google, y el conector de Google Drive de Claude la ve. Las dos casas cuelgan de la
misma carpeta madre (`1K6t03HXXyo7STneVWgLR89lH2aHxXUtk`):

| Casa | Carpeta | Lo que puede servir a la web |
|---|---|---|
| Cokima | `COKIMA` · `1y9uQVQLdu3EaRmVZdHXBzdk7Yp7DP_Xb` | `BRANDING`, `LOCAL`, `AMBIENTE`, `PRODUCTOS`, `FOTOS DE EQUIPO`, `CARTA NUEVA MARZO`, `VIDEOS NUEVA CARTA`, `MARIDAJES` |
| Ochoa | `TASQUITA LOS OCHOA` · `1ihhZZ2mUoCAz0tYlOgS3a18PtxdNHpmE` | `LOGO Y PATRONES`, `LOCAL`, `CONTENIDO TASQUITA` (sept. 2026), `CARTA`, `PINTXOS`, `BOCADILLOS`, `BEBIDAS`, `DESAYUNOS`, `FEED NUEVO` |

Hay carpetas que no son material para la web, como `PERSONAL` o `CLIENTES`, y no se abren sin que
Mario lo pida. **No se ha revisado aún el contenido de ninguna**: lo de arriba son solo los nombres.

---

## 4. Datos de local — **pendientes de validar con el cliente**

No están confirmados por el restaurante. **No publicar sin confirmación**; ver `estado.md` §7.

- **Cokima** — C. de Andrés Mellado 21, 28015 Madrid (Chamberí) · 915 98 94 01 · @cokimamadrid ·
  L-D 9:00-00:00, cocina 13-16 y 19:30-23:30.
- **Los Ochoa** — P.º de la Castellana 117, 28046 Madrid · 912 87 68 20 · @tasquita.losochoa ·
  L-J 9-1, V 9-2:30, S 12-2:30, D 12-1.

---

## 5. El material que entrega Mario — **solo en el HP**

> ⚠️ **Todo este apartado es específico del HP (Windows).** En el Mac prestado no existe nada de
> esto: ni las rutas, ni las herramientas, ni el truco de los accesos directos. Si estás en el
> Mac, pídele a Mario el material o la ruta equivalente en vez de buscarlo.

- **`C:\PHSPORT\GRUPO TOMBO\` es la carpeta madre.** Dentro, `Cokima - Kitchen Madness\` con
  `Vídeos\` (los clips sueltos de Higgsfield y el montaje `Cokima Vídeo.mp4`) y las fotos.
- **Si dice «te lo he dejado en la carpeta X» y no aparece en Descargas**, resolver los accesos
  directos de `%APPDATA%\Microsoft\Windows\Recent\*.lnk` leyendo su `TargetPath` con `WScript.Shell`.
  Es lo que lo encontró el 2026-08-17; recorrer el árbol entero es mucho más lento.
- **ffmpeg y ffprobe instalados** el 2026-08-17 con `winget install Gyan.FFmpeg --scope user`. El
  PATH solo se actualiza en shells nuevos; la ruta directa es
  `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Gyan.FFmpeg_*\ffmpeg-*_full_build\bin\`.

**Lo que sí es del repo y no de la máquina:** la receta del vídeo de la portada vive en
`scripts/video-entrada.sh`. Desde el 2026-11-03 ya no convierte el montaje de Higgsfield: monta los
diez planos de 3 s desde los vídeos de Instagram de `fototeca/instagram/cokimamadrid/`, que no van
en git y se bajan con `scripts/fototeca.py` en cualquiera de las dos máquinas. El porqué, en
`cokima-el-rediseno.md` §3, «La portada con los vídeos de Instagram».

El script y ese documento vivían solo en `tmp/entrada-cokima` y **están en `preview` desde el
2026-10-26**, y la rama se borró ese mismo día.

---

## 6. Lo que falta y bloquea

Los accesos del cliente son lo que bloquea sin ser código: Meta Business, GTM/GA4, dominios, datos
fiscales y logos vectoriales (el panel de CoverManager ya está, desde el 2026-10-05; §2). La lista viva, con su estado, está en `estado.md` §7 — **si discrepa de aquí, manda
`estado.md`**.

---

Ver también: `estado.md` (punto de entrada), `deploy.md` (Vercel en detalle), `fotografia.md`
(qué fotos faltan y con qué nombre) y `trabajar-con-mario.md`.
