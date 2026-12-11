# Ejercicio 2B. Blog Lagrange con AWS Amplify y GitHub (CI/CD)

## Objetivo

Conectar el repositorio del ejercicio 2A (`MateoGc112/actividad21-2A`) a **AWS Amplify** para que cada `git push` compile el sitio Jekyll en la nube y lo publique automáticamente con **HTTPS**. Es el mismo flujo de integración y despliegue continuo (CI/CD) que ofrecen GitHub Pages o Netlify, pero configurado manualmente.

```
git push → GitHub → Amplify (Provision → Build → Deploy) → https://amplify.d1vb4hde013qx6.amplifyapp.com
```

**URL final de la aplicación:** https://amplify.d1vb4hde013qx6.amplifyapp.com

!!! note "Rama de despliegue"
    En este caso el despliegue se hace desde la rama `amplify`, por eso el dominio empieza por `amplify.` en lugar de `main.`. Si se desplegara la rama `main`, el dominio sería `https://main.XXXX.amplifyapp.com`.

---

## Parte 1. Preparar el repositorio

### 1.1. Configurar `baseurl` en `_config.yml`

Se deja el `baseurl` vacío. Amplify sirve el sitio desde la raíz del dominio, así que no hace falta ningún prefijo. La `url` se completa más tarde, cuando Amplify entrega el dominio.

```yaml
baseurl: ""
```

### 1.2. Excluir `vendor/` de la compilación

Las gemas se instalan en `vendor/bundle` durante el build. Si Jekyll las procesara, intentaría convertir sus ficheros y la compilación fallaría o sería muy lenta. Por eso se añade `vendor/` a la lista `exclude:` de `_config.yml`:

```yaml
exclude:
  - vendor/
```

!!! tip
    Si ya existe una lista `exclude:`, basta con añadir la línea `- vendor/` a las entradas existentes.

### 1.3. Crear `amplify.yml` en la raíz del repositorio

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - ruby -v
        - gem install bundler
        - bundle config set path 'vendor/bundle'
        - bundle install
    build:
      commands:
        - JEKYLL_ENV=production bundle exec jekyll build
  artifacts:
    baseDirectory: _site
    files:
      - '**/*'
  cache:
    paths:
      - 'vendor/**/*'
```

| Bloque | Función |
|---|---|
| `preBuild` | Muestra la versión de Ruby, instala Bundler, indica que las gemas se guarden en `vendor/bundle` e instala las dependencias del `Gemfile`. |
| `build` | Compila el sitio con Jekyll en modo producción (`JEKYLL_ENV=production`). |
| `artifacts` | Indica que el resultado a publicar está en `_site` y que se incluyen todos sus ficheros. |
| `cache` | Guarda `vendor/` entre compilaciones para acelerar los builds siguientes. |

!!! warning "Importante"
    El YAML es sensible a la indentación (solo espacios, nunca tabuladores). Una sangría incorrecta es la causa más habitual de fallos.

### 1.4. Subir los cambios

```bash
git add _config.yml amplify.yml
git commit -m "Preparar repositorio para AWS Amplify"
git push origin amplify
```

---

## Parte 2. Crear la app en Amplify

### 2.1. Conectar con GitHub

1. Entrar en la consola de AWS → **AWS Amplify** → **Crear aplicación**.
2. Elegir **GitHub** como proveedor de código y pulsar **Siguiente**.
3. **Autorizar** a AWS Amplify para acceder a GitHub.
4. Seleccionar el repositorio `actividad21-2A` y la rama de despliegue (`amplify` en este caso; en el enunciado, `main`).

### 2.2. Revisar la configuración de compilación

1. Comprobar que Amplify ha leído el fichero **`amplify.yml`** del repositorio. En la pantalla de revisión aparece el comando de compilación `JEKYLL_ENV=production bundle exec jekyll build`, que coincide con el del fichero.
2. Verificar que el **directorio de salida** es **`_site`** (en *Configuración de la aplicación → Configuración de compilación*).
3. El campo *Marco* queda en **Ninguno**, ya que Jekyll no es un framework que Amplify detecte automáticamente.

### 2.3. Guardar e implementar

1. Pulsar **Guardar e implementar**.
2. Seguir en el log las tres fases:

| Fase | Qué ocurre |
|---|---|
| **Provision** | Amplify prepara el entorno de compilación. |
| **Build** | Ejecuta `preBuild` (instalación de gemas) y `build` (`jekyll build`). |
| **Deploy** | Publica el contenido de `_site` y lo sirve con HTTPS. |

3. Cuando las tres fases estén en verde, el estado de la rama pasa de "Implementando" a "Implementado".

### 2.4. Incidencia durante la creación: error 403 de GitHub

Al guardar apareció este error:

```
There was an issue setting up your repository. Please try again later.
({"message":"Resource not accessible by integration", ... "status":"403"})
```

**Causa:** la GitHub App *AWS Amplify* no tenía acceso al repositorio y no podía crear el webhook que dispara los builds.

**Solución:**

1. GitHub → **Settings → Applications → Installed GitHub Apps → AWS Amplify → Configure**.
2. En *Repository access*, añadir `MateoGc112/actividad21-2A` (o elegir *All repositories*).
3. Guardar y pulsar **Inténtelo de nuevo** en la consola de Amplify.

---

## Parte 3. Verificar y cerrar el ciclo CI/CD

### 3.1. Abrir el sitio publicado

URL asignada por Amplify:

```
https://amplify.d1vb4hde013qx6.amplifyapp.com
```

Se comprueba que el blog ("Blog Mateo") carga con estilos, con sus entradas y con el candado HTTPS activo.

### 3.2. Actualizar la URL en `_config.aws.yml`

Fichero en la raíz del repositorio, junto a `_config.yml`:

```yaml
url: "https://amplify.d1vb4hde013qx6.amplifyapp.com"
baseurl: ""
```

Jekyll solo lee `_config.yml` por defecto. Para que use también `_config.aws.yml`, el comando de build de `amplify.yml` debe indicarlo (el segundo fichero sobrescribe al primero en las claves que coinciden):

```yaml
build:
  commands:
    - JEKYLL_ENV=production bundle exec jekyll build --config _config.yml,_config.aws.yml
```

### 3.3. Hacer push y comprobar el despliegue automático

```bash
git add _config.aws.yml amplify.yml
git commit -m "Actualizar url con el dominio de Amplify"
git push origin amplify
```

1. En la consola de Amplify se inicia un **nuevo build automáticamente** (aparece como "Compilación automática" en la última confirmación), sin ninguna acción manual.
2. Se siguen de nuevo las fases Provision → Build → Deploy. El build es más rápido gracias a la caché de `vendor/`.
3. Se refresca la URL y se confirma que los cambios están publicados.

---

## Resultado

- Cada `git push` a la rama conectada dispara una compilación en la nube y publica el sitio sin pasos manuales.
- El blog está disponible con HTTPS en `https://amplify.d1vb4hde013qx6.amplifyapp.com`.
- La caché de `vendor/` acelera los builds posteriores.

## Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| Error 403 `Resource not accessible by integration` | La GitHub App de Amplify no tiene acceso al repositorio | Dar acceso al repo en *Installed GitHub Apps → AWS Amplify → Configure* y reintentar. |
| El build falla en `bundle install` | Versión de Ruby o `Gemfile.lock` incompatibles | Revisar `ruby -v` en el log y ajustar el `Gemfile`. |
| `amplify.yml` no se detecta | Fichero fuera de la raíz o sin subir a la rama | Moverlo a la raíz y hacer push. |
| Error de YAML | Tabuladores o sangría incorrecta | Usar solo espacios y respetar la jerarquía. |
| Sitio sin estilos o con enlaces rotos | `baseurl` o `url` incorrectos | Comprobar `baseurl: ""` y la `url` del dominio de Amplify. |
| Build lento o con errores raros | Jekyll procesa `vendor/` | Confirmar que `vendor/` está en `exclude:`. |