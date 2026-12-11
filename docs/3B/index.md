# Ejercicio 3B – Publicación en AWS Amplify sin Git

**Sitio publicado:** <https://main.ddtal5glw32g0.amplifyapp.com/>

En este ejercicio se publica el sitio Jekyll del ejercicio 3A (*Manual de iniciación a la astronomía amateur*, tema **Just the Docs**) en **AWS Amplify Hosting** sin conectar ningún repositorio de Git.

La diferencia principal con Netlify es que **Amplify no compila nada**. No ejecuta Jekyll ni instala gemas: publica exactamente los archivos que contiene el ZIP que se le sube. Por eso el sitio se genera primero en local con Jekyll y lo que se entrega a Amplify es el resultado ya construido, es decir, el contenido de la carpeta `_site`.

---

## 1. Preparación del sitio y del ZIP

### 1.1. Proyecto de partida

Se parte del proyecto del ejercicio 3A. En él se ven los archivos fuente (`_config.yml`, `index.markdown`, `about.markdown`, carpetas `docs` y `assets`), la carpeta `_site` que genera Jekyll y el archivo `sitio.zip` que se subirá a Amplify.

![Estructura del proyecto](img/07-proyecto.png)

### 1.2. Configuración de `_config.yml`

Antes de generar el sitio se ajusta `_config.yml` para el nuevo hosting:

```yaml
url: "https://main.ddtal5glw32g0.amplifyapp.com"
baseurl: ""
permalink: pretty
```

- **`url`** es la dirección pública que asigna Amplify. Está formada por el nombre de la rama (`main`) y el identificador de la aplicación (`ddtal5glw32g0`).
- **`baseurl`** queda vacío porque el sitio se sirve en la raíz del dominio.
- **`permalink: pretty`** hace que cada página se genere como `carpeta/index.html` (por ejemplo `about/index.html` o `docs/planetas/index.html`). Es necesario porque Amplify, al publicar los archivos tal cual, no convierte `/about` en `about.html` como hace Netlify.

### 1.3. Generación del sitio

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

### 1.4. Creación del ZIP

Se comprime **el contenido** de `_site`, no la carpeta en sí, para que `index.html` quede en la raíz del ZIP:

```bash
cd _site
zip -r ../sitio.zip .
cd ..
```

Al abrir `sitio.zip` se comprueba que `index.html` está en la raíz, junto a `404.html`, `feed.xml` y las carpetas `about`, `assets` y `docs`:

![Raíz del ZIP](img/03-zip-raiz.png)

Dentro de `assets` están los estilos (`css`), los scripts del tema (`js`) y las imágenes del sitio (`images`):

![Carpeta assets del ZIP](img/04-zip-assets.png)

Gracias a `permalink: pretty`, la página *Acerca de* se ha generado como `about/index.html`:

![Carpeta about del ZIP](img/05-zip-about.png)

Y cada página de la documentación tiene su propia carpeta dentro de `docs`:

![Carpeta docs del ZIP](img/06-zip-docs.png)

---

## 2. Despliegue manual (arrastrar el ZIP)

### 2.1. Crear la aplicación

En la consola de AWS se abre **Amplify → Crear nueva aplicación → Implementar sin Git**. En la pantalla *Iniciar un despliegue manual* se rellenan los datos:

- **Nombre de la aplicación:** `actividad21-3B`.
- **Nombre de la ramificación:** `main`. Aquí la rama no tiene relación con Git: es el nombre del entorno o versión del sitio, y forma parte de la URL.
- **Método:** *Arrastrar y soltar*.

Se arrastra `sitio.zip`, que aparece como *Subido*, y se pulsa **Guardar y desplegar**. La propia consola recuerda que hay que comprimir el contenido de la salida de compilación y no la carpeta de nivel superior.

![Crear la aplicación y subir el ZIP](img/01-crear-aplicacion.png)

### 2.2. Aplicación desplegada

En pocos segundos la rama `main` aparece con el estado **Implementación realizada**. La página de información general muestra el ID de la aplicación (`ddtal5glw32g0`) y el dominio asignado:

<https://main.ddtal5glw32g0.amplifyapp.com>

![Aplicación desplegada en Amplify](img/02-aplicacion-desplegada.png)

---

## 3. Actualización del sitio

Para comprobar el mantenimiento sin Git se hace un cambio en el contenido: en la página *Acerca de* se añade el texto **«Bienvenidos!! Y ya»**.

Los pasos son:

1. Editar `about.markdown`.
2. Regenerar el sitio con `bundle exec jekyll build`.
3. Crear un nuevo ZIP con el contenido de `_site`.
4. En Amplify, en la rama `main`, pulsar **Implementar actualizaciones**, arrastrar el nuevo ZIP y guardar.

Amplify crea una nueva implementación (*Implementación 2*). Mientras se publica, aparece con el estado *Implementando*:

![Implementación 2 en curso](img/08-actualizacion-en-curso.png)

A los pocos segundos pasa a **Implementación realizada**. El historial conserva las dos versiones publicadas: la inicial (11:16) y la actualización (11:23).

![Implementación 2 realizada](img/09-actualizacion-realizada.png)

Al recargar la web (Ctrl+F5 si el navegador muestra la versión en caché) aparece el nuevo texto en la página *Acerca de*.

---

## 4. Despliegue con AWS CLI

El mismo proceso de actualización se puede hacer desde la terminal con la AWS CLI, sin abrir la consola. Tras configurar las credenciales con `aws configure`, un despliegue manual consta de tres pasos:

1. **`create-deployment`** pide a Amplify un despliegue nuevo y devuelve un `jobId` y una URL temporal (`zipUploadUrl`) para subir el ZIP.
2. Se sube el ZIP a esa URL con una petición HTTP `PUT`.
3. **`start-deployment`** indica a Amplify que publique el ZIP subido.

Script `deploy.sh` utilizado:

```bash
#!/usr/bin/env bash
# Uso: ./deploy.sh <RAMA>
set -e

APP_ID="ddtal5glw32g0"
BRANCH="${1:-main}"

# 1. Generar el sitio y el ZIP
JEKYLL_ENV=production bundle exec jekyll build
rm -f sitio.zip
(cd _site && zip -qr ../sitio.zip .)

# 2. Pedir el despliegue y obtener la URL de subida
read -r JOB_ID UPLOAD_URL < <(aws amplify create-deployment \
  --app-id "$APP_ID" --branch-name "$BRANCH" \
  --query '[jobId, zipUploadUrl]' --output text)

# 3. Subir el ZIP
curl -s -T sitio.zip -H "Content-Type: application/zip" "$UPLOAD_URL"

# 4. Iniciar el despliegue
aws amplify start-deployment --app-id "$APP_ID" --branch-name "$BRANCH" --job-id "$JOB_ID"

# 5. Esperar a que termine
while true; do
  STATUS=$(aws amplify get-job --app-id "$APP_ID" --branch-name "$BRANCH" \
    --job-id "$JOB_ID" --query 'job.summary.status' --output text)
  echo "Estado: $STATUS"
  [[ "$STATUS" == "SUCCEED" || "$STATUS" == "FAILED" ]] && break
  sleep 5
done

echo "Publicado en https://$BRANCH.$APP_ID.amplifyapp.com"
```

Ejecución:

```bash
chmod +x deploy.sh
./deploy.sh main
```

Cada ejecución aparece en la consola como una nueva implementación en el historial de la rama.

---

## 5. Segunda rama (opcional)

Una misma aplicación de Amplify puede tener varias ramas, cada una con su URL. Así se puede tener un entorno de pruebas y otro de producción sin usar Git. Como la rama `main` ya existe y es la de producción, se crea una rama `staging` para pruebas:

```bash
aws amplify create-branch --app-id ddtal5glw32g0 --branch-name staging
./deploy.sh staging
```

| Rama | Uso | URL |
|------|-----|-----|
| `staging` | Pruebas | `https://staging.ddtal5glw32g0.amplifyapp.com` |
| `main` | Producción | `https://main.ddtal5glw32g0.amplifyapp.com` |

El flujo de trabajo queda así: los cambios se prueban en `staging` y, cuando están revisados, se publica la misma versión en `main`.

---

## 6. Conclusiones

| | Ejercicio 3A (Netlify) | Ejercicio 3B (Amplify sin Git) |
|---|---|---|
| Origen del sitio | Repositorio de GitHub | ZIP con el contenido de `_site` |
| ¿Quién compila Jekyll? | Netlify, en cada `git push` | Nosotros, en local |
| Forma de actualizar | `git push` | Subir un ZIP nuevo (consola o CLI) |
| Historial de versiones | Commits de Git | Implementaciones de Amplify |
| Entornos | Ramas de Git | Ramas de Amplify, sin relación con Git |

El despliegue sin Git es muy rápido y sencillo para sitios estáticos, pero obliga a regenerar el sitio y el ZIP en cada cambio. Con Netlify, en cambio, basta con hacer `git push` porque la compilación se hace en el servidor.
