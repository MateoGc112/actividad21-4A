# Ejercicio 4B – Documentación MkDocs en S3, servida por Amplify y por CloudFront

**Código fuente:** <https://github.com/MateoGc112/actividad21-4A/tree/main>

En este ejercicio se publica la documentación del ejercicio 4A (sitio **MkDocs** con el tema Material) en un **bucket de Amazon S3** y se sirve a partir de ese mismo bucket de dos formas:

- **Parte A:** con **AWS Amplify**, que toma los archivos del bucket.
- **Parte B:** con una **distribución de CloudFront** creada manualmente.

Amplify usa CloudFront por debajo. Al crear la distribución a mano en la parte B se vería lo que Amplify hace de forma automática. En este laboratorio, sin embargo, la cuenta no permite crear distribuciones, como se documenta en el apartado 4.

```
mkdocs build → site/ → aws s3 sync → Bucket S3 ──┬── Endpoint web S3 → http://iaw-actividad21-4b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com
                                                 ├── Amplify        → https://main.d24006xmlnbajn.amplifyapp.com
                                                 └── CloudFront     → (no permitido en la cuenta del laboratorio)
```

| Dato | Valor |
|------|-------|
| Bucket | `iaw-actividad21-4b-gutierrez-mateo` |
| Región | `us-east-1` (N. Virginia) |
| Endpoint web del bucket | `http://iaw-actividad21-4b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com` |
| App de Amplify | `actividad21-4B` (ID `d24006xmlnbajn`) |
| URL de Amplify | `https://main.d24006xmlnbajn.amplifyapp.com` |

!!! note "Nombre del bucket"
    El enunciado propone `iaw-actividad21-4B-apellido-nombre`, pero S3 **no admite mayúsculas** en los nombres de bucket. Por eso se usa `4b` en minúsculas.

---

## 1. Compilar la documentación

MkDocs genera el sitio estático en la carpeta `site/`.

```bash
source ~/entornos/actividad21-4A/bin/activate
cd ~/actividad21-4A
mkdocs build --clean
```

- `--clean` borra antes el contenido anterior de `site/`, para que no queden archivos de versiones previas.
- En `mkdocs.yml` se deja **`site_url` vacío** de momento. Se completará al final con la URL que se elija como principal.

```yaml
site_url: ""
```

MkDocs genera `site/index.html` y `site/404.html`, que son los archivos que S3 usará como documento de índice y de error.

```bash
ls site/index.html site/404.html
```

---

## 2. Bucket S3 público

### 2.1. Crear el bucket

En **S3 → Crear bucket**:

1. **Nombre:** `iaw-actividad21-4b-gutierrez-mateo`, en la región `us-east-1`.
2. **Bloquear todo el acceso público:** se **desactiva** y se confirma el aviso.

### 2.2. Alojamiento de sitios web estáticos

En **Propiedades → Alojamiento de sitios web estáticos → Editar**:

- Se activa.
- **Documento de índice:** `index.html`.
- **Documento de error:** `404.html`.

### 2.3. Política de lectura pública

En **Permisos → Política del bucket** se pega una política que permite a cualquier persona leer los objetos del bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaPublica",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-4b-gutierrez-mateo/*"
    }
  ]
}
```

![Política de lectura pública del bucket](img/02-politica-lectura-publica.png)

!!! note "Nota sobre AWS Academy"
    El editor puede mostrar un error de `access-analyzer:ValidatePolicy`. Es solo el validador; la política se guarda igualmente.

### 2.4. Subir la documentación

```bash
aws s3 sync site/ s3://iaw-actividad21-4b-gutierrez-mateo --delete
```

- `sync` solo sube los archivos nuevos o modificados.
- `--delete` elimina del bucket los archivos que ya no existen en `site/`, de modo que el bucket quede idéntico a la carpeta local.

En la consola de S3 se ve que el bucket contiene los **11 objetos** de la raíz del sitio: las carpetas de cada ejercicio (`1B/`, `2B/`, `3B/`, `4B/`), `acerca/`, `assets/`, `img/` y `search/`, junto con `index.html`, `404.html` y `sitemap.xml`. Los dos archivos marcados en rojo son el documento de índice y el de error configurados en el alojamiento web.

![Contenido del bucket tras el sync](img/01-bucket-objetos.png)

### 2.5. Comprobar en el endpoint web del bucket

<http://iaw-actividad21-4b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com>

El navegador muestra la portada de la documentación con sus estilos, el menú, el buscador y la imagen del diagrama. Se aprecia el aviso **«No es seguro»**, porque el endpoint web de S3 solo funciona con **HTTP**.

![Sitio MkDocs servido desde el endpoint web de S3](img/03-endpoint-s3-sitio.png)

---

## 3. Parte A: el bucket alimenta a Amplify

### 3.1. Crear la aplicación

En **AWS Amplify → Crear nueva aplicación → Implementar sin Git** se rellenan los datos:

- **Nombre de la aplicación:** `actividad21-4B`.
- **Nombre de la ramificación:** `main`. Aquí «rama» es solo el nombre del entorno, no tiene relación con Git.
- **Método:** **Amazon S3**.

![Crear la aplicación con el método Amazon S3](img/04-amplify-crear-app.png)

En **Ubicación de S3** se indica el bucket sin ninguna carpeta (prefijo) detrás, porque los archivos están en la raíz del bucket:

```
s3://iaw-actividad21-4b-gutierrez-mateo/
```

![Ubicación de S3 de los objetos que se van a alojar](img/05-amplify-ubicacion-s3.png)

### 3.2. Guardar e implementar

Se pulsa **Guardar e implementar**. En pocos segundos la rama `main` aparece como **Implementación realizada**, con el dominio asignado por Amplify:

```
https://main.d24006xmlnbajn.amplifyapp.com
```

![Rama main implementada en Amplify](img/06-amplify-implementada.png)

### 3.3. Comprobar el sitio

Al abrir la URL, el navegador muestra el candado: Amplify sirve el sitio con **HTTPS** sin ninguna configuración adicional.

![Candado HTTPS en el dominio de Amplify](img/07-amplify-https.png)

La documentación se ve igual que en el endpoint de S3, pero ahora con HTTPS.

![Sitio MkDocs servido por Amplify](img/08-amplify-sitio.png)

### 3.4. Política del bucket modificada por Amplify

Al conectar el bucket, Amplify **modifica la política** para poder leerlo. La política completa que queda en el bucket es:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LecturaPublica",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-4b-gutierrez-mateo/*"
    },
    {
      "Sid": "AllowAmplifyToListPrefix_d24006xmlnbajn_main_",
      "Effect": "Allow",
      "Principal": {
        "Service": "amplify.amazonaws.com"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::iaw-actividad21-4b-gutierrez-mateo",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "915104606509",
          "s3:prefix": "",
          "aws:SourceArn": "arn%3Aaws%3Aamplify%3Aus-east-1%3A915104606509%3Aapps%2Fd24006xmlnbajn%2Fbranches%2Fmain"
        }
      }
    },
    {
      "Sid": "AllowAmplifyToReadPrefix_d24006xmlnbajn_main_",
      "Effect": "Allow",
      "Principal": {
        "Service": "amplify.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-4b-gutierrez-mateo/*",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "915104606509",
          "aws:SourceArn": "arn%3Aaws%3Aamplify%3Aus-east-1%3A915104606509%3Aapps%2Fd24006xmlnbajn%2Fbranches%2Fmain"
        }
      }
    },
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "arn:aws:s3:::iaw-actividad21-4b-gutierrez-mateo/*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

La política tiene **cuatro reglas**. La primera es la que creamos nosotros y las otras tres aparecen tras conectar el bucket con Amplify:

| Regla | Qué hace |
|-------|----------|
| **`LecturaPublica`** (la nuestra) | Permite a **cualquiera** (`Principal: "*"`) leer (`s3:GetObject`) cualquier objeto del bucket. Es la que hace que funcione el endpoint web de S3. |
| **`AllowAmplifyToListPrefix_d24006xmlnbajn_main_`** | Permite al **servicio Amplify** (`amplify.amazonaws.com`) **listar** el contenido del bucket (`s3:ListBucket`). Amplify necesita ver qué archivos hay para copiarlos. La condición `s3:prefix: ""` limita el listado a la raíz del bucket, que es la ubicación (prefijo vacío) que se indicó al crear la app. |
| **`AllowAmplifyToReadPrefix_d24006xmlnbajn_main_`** | Permite al servicio Amplify **leer** (`s3:GetObject`) los objetos del bucket, para descargarlos y publicarlos. |
| **Regla `Deny` (sin `Sid`)** | **Deniega** todas las acciones de S3 (`s3:*`) a cualquiera sobre los objetos del bucket **cuando la petición no usa HTTPS** (`aws:SecureTransport` es `false`). Obliga a que el acceso a los objetos sea cifrado. |

**Condiciones de las reglas de Amplify.** Las dos reglas de Amplify incluyen la misma condición (`StringEquals`):

- `aws:SourceAccount`: el permiso solo vale si la petición procede de **nuestra cuenta** de AWS (`915104606509`).
- `aws:SourceArn`: solo vale si procede de **esta aplicación y esta rama concreta** de Amplify (app `d24006xmlnbajn`, rama `main`). El identificador aparece codificado como URL (`%3A` para `:` y `%2F` para `/`).

Así, ninguna otra cuenta de AWS ni otra aplicación de Amplify puede aprovechar el permiso para leer el bucket (es la protección contra el problema del «*confused deputy*»). Además, el `Sid` incluye el ID de la app y el nombre de la rama, de modo que si se conecta otra rama Amplify añade sus propias reglas.

### 3.5. Efecto de la regla Deny sobre el endpoint web de S3

El endpoint de sitio web de S3 **solo funciona con HTTP**. Sus peticiones no usan HTTPS, así que cumplen la condición `aws:SecureTransport = false` de la regla `Deny`. En AWS un `Deny` explícito siempre prevalece sobre un `Allow`, por lo que, aunque `LecturaPublica` permita la lectura, el acceso queda bloqueado.

Al abrir de nuevo el endpoint web tras el despliegue de Amplify, el navegador devuelve un **403 Forbidden** con el código `AccessDenied`. El mensaje adicional indica que tampoco se pudo recuperar el documento de error personalizado (`404.html`), porque ese archivo también está dentro del bucket y la regla lo bloquea igualmente.

![Error 403 en el endpoint web de S3 tras el cambio de Amplify](img/13-endpoint-403.png)

**Solución.** Se edita la política en *S3 → Permisos → Política del bucket → Editar* y se **elimina el último bloque** (el `"Effect": "Deny"`), dejando las otras tres reglas: `LecturaPublica` y las dos de Amplify. Amplify sigue funcionando porque lee el bucket por HTTPS y sus reglas no cambian.

Tras guardar, el endpoint web vuelve a servir el sitio. El navegador muestra el aviso **«No es seguro»** junto a la dirección. Es lo esperado: el endpoint web de S3 solo ofrece HTTP, sin cifrado ni certificado, y es justo la limitación que resuelven Amplify y CloudFront al servir el sitio con HTTPS.

![El endpoint web funciona de nuevo, pero sin HTTPS](img/14-endpoint-http-no-seguro.png)

!!! warning "Posible vuelta de la regla"
    Si Amplify vuelve a añadir la regla `Deny` en una nueva implementación (por ejemplo, al usar *Implementar actualizaciones*), el 403 reaparecería y habría que repetir este paso.

Esto también tendría consecuencias en la parte B: un origen de CloudFront configurado como «solo HTTP» contra el endpoint web (como pide el enunciado) chocaría con esta regla. Habría que eliminar el `Deny` para que ambos funcionasen a la vez.

---

## 4. Parte B: CloudFront delante del bucket

### 4.1. Configuración de la distribución

En **CloudFront → Crear distribución** se configuró:

1. **Tipo de origen:** Amazon S3.
2. **Origen:** se **escribió a mano** el endpoint de sitio web del bucket, **sin** `http://`, en lugar de elegir el bucket que sugiere el desplegable:

   ```
   iaw-actividad21-4b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com
   ```

![Configuración del origen de la distribución](img/09-cloudfront-origen.png)

3. **Protocolo del origen:** **solo HTTP** (*HTTP only*). Al pegar el endpoint web, el asistente reconoce que es un sitio web de S3 y solo ofrece esta opción.

![Protocolo del origen: HTTP only](img/10-cloudfront-protocolo.png)

4. **Política de protocolo del visor:** *Redirigir HTTP a HTTPS*, que es el valor por defecto del asistente y el que pide el enunciado.
5. El resto de opciones se dejaron por defecto y **no se activó WAF**.

La pantalla de revisión muestra la configuración final: nombre `actividad21-4B`, el endpoint web como origen, 3 intentos de conexión, tiempo de espera de 10 segundos, sin *Origin Shield*, ajustes de caché por defecto y plan gratuito (0 $/mes).

![Revisión de la distribución antes de crearla](img/11-cloudfront-revision.png)

!!! info "¿Por qué el endpoint web y no el bucket del desplegable?"
    El desplegable ofrece el **endpoint REST** del bucket, que solo sabe entregar objetos concretos. No aplica el documento de índice en las subcarpetas (`/3B/` debería servir `/3B/index.html`) ni la página de error 404 personalizada. El **endpoint de sitio web** sí lo hace, y MkDocs necesita esa conducta porque genera una carpeta por cada página.

!!! info "¿Por qué el origen es solo HTTP?"
    El endpoint de sitio web de S3 **no admite HTTPS**. CloudFront se conectaría al origen por HTTP, pero entregaría el contenido al visitante por **HTTPS** (con el certificado del dominio `cloudfront.net`) y redirigiría las visitas HTTP a HTTPS.

### 4.2. Error al crear la distribución

Al pulsar **Crear distribución**, la consola devuelve un error de permisos:

```
User: arn:aws:sts::915104606509:assumed-role/voclabs/user5449853=mgutierrezc16@educantabria.es
is not authorized to perform: cloudfront:CreateDistribution
on resource: arn:aws:cloudfront::915104606509:distribution/*
because no identity-based policy allows the cloudfront:CreateDistribution action
```

![Error de permisos al crear la distribución](img/12-cloudfront-error.png)

**Causa.** La cuenta del laboratorio de AWS Academy trabaja con el rol `voclabs`, cuyas políticas de IAM están limitadas por el centro formativo. Ninguna de ellas concede la acción `cloudfront:CreateDistribution`, así que el usuario del laboratorio **no puede crear distribuciones propias**. No es un fallo de la configuración: el origen, el protocolo y el resto de opciones eran correctos.

**¿Por qué sí funciona Amplify?** Amplify sí pudo publicar el sitio con HTTPS, aunque por debajo usa CloudFront. La diferencia es quién crea la distribución: en Amplify la crea y la gestiona el **propio servicio**, en una infraestructura administrada por AWS, y no el usuario del laboratorio. Por eso no necesita el permiso `cloudfront:CreateDistribution` en nuestro rol.

**Alternativas.** Para completar la parte B habría que utilizar una cuenta con permisos sobre CloudFront (por ejemplo, una cuenta personal de AWS) o pedir al profesor que habilite la acción. Si la distribución se hubiera creado, se habría obtenido una URL del tipo `https://dXXXXXXXX.cloudfront.net` y el sitio se habría servido con HTTPS desde la caché de CloudFront.

---

## 5. Actualizar en los dos sitios

Se comparan las dos formas de publicación disponibles en el laboratorio: el endpoint web de S3 y Amplify. (La tercera, CloudFront, se explica a modo teórico.)

### 5.1. Hacer un cambio y sincronizar

Se edita una página, por ejemplo `docs/index.md`, y se recompila y sincroniza:

```bash
mkdocs build --clean
aws s3 sync site/ s3://iaw-actividad21-4b-gutierrez-mateo --delete
```

### 5.2. Qué se ve en cada URL

Tras el `sync`, el bucket ya contiene la versión nueva, pero cada servicio se comporta de forma distinta:

| URL | ¿Muestra el cambio tras el `sync`? | Motivo |
|-----|------------------------------------|--------|
| Endpoint web de S3 | Sí, de inmediato (una vez eliminada la regla `Deny`, ver apartado 3.5) | Sirve directamente lo que hay en el bucket. |
| Amplify `https://main.d24006xmlnbajn.amplifyapp.com` | **No** | Amplify hizo una **copia** de los archivos al implementar. No vigila el bucket. |
| CloudFront (teórico) | No, hasta que caduque la caché | CloudFront guarda copias en sus ubicaciones de borde y no consulta el bucket en cada visita. |

### 5.3. Actualizar cada sitio

**Amplify:** en la aplicación, en la rama `main`, se pulsa **Implementar actualizaciones**, se vuelve a indicar el bucket (`s3://iaw-actividad21-4b-gutierrez-mateo/`) y se guarda. Amplify copia la versión nueva y aparece una implementación nueva en el historial.

**CloudFront (si se hubiera podido crear):** habría que crear una **invalidación** para que descarte las copias antiguas:

```bash
aws cloudfront create-invalidation --distribution-id EXXXXXXXXXXXX --paths "/*"
```

!!! tip "Comprobación"
    Ctrl+F5 (o una ventana privada) evita confundir la caché del navegador con la actualización real.

### 5.4. Ajustar `site_url`

Con todo funcionando, se elige la URL principal (en este caso la de Amplify, que es la que tiene HTTPS) y se escribe en `mkdocs.yml`:

```yaml
site_url: "https://main.d24006xmlnbajn.amplifyapp.com/"
```

Después se recompila, se sincroniza y se vuelve a implementar en Amplify como en el apartado anterior.

---

## 6. Resumen

| | Endpoint web S3 | Amplify | CloudFront |
|---|---|---|---|
| Protocolo | Solo HTTP | HTTPS | HTTPS (redirige HTTP) |
| Qué sirve | El contenido del bucket | Una copia hecha al implementar | El contenido del bucket, con caché |
| Actualización | Inmediata con `s3 sync` | Hay que pulsar *Implementar actualizaciones* | Hay que crear una invalidación |
| Quién lo configura | Nosotros | Amplify, automáticamente | Nosotros, a mano |
| En este laboratorio | Funciona | Funciona | **No permitido** (`cloudfront:CreateDistribution`) |

**Conclusiones:**

- Un mismo bucket de S3 puede alimentar varios servicios a la vez, pero cada uno modifica o exige cosas distintas de la política del bucket, como se ve con las reglas que añade Amplify.
- Amplify es, en esencia, un servicio que **copia** los archivos del bucket y los sirve mediante CloudFront, gestionando por nosotros el origen, el certificado HTTPS y la caché.
- Los permisos de la cuenta condicionan lo que se puede hacer: en AWS Academy el rol `voclabs` impide crear distribuciones de CloudFront directamente, aunque Amplify pueda usarlas por nosotros.

## 7. Limpieza (opcional)

Para evitar costes tras la entrega se elimina la aplicación de Amplify y, por último, el bucket, que hay que **vaciar** antes de borrarlo:

```bash
aws s3 rb s3://iaw-actividad21-4b-gutierrez-mateo --force
```
