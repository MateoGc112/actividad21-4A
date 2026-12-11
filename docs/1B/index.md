# Ejercicio 1B: Publicar un sitio Jekyll en Amazon S3

- **Bucket:** `iaw-actividad21-1b-gutierrez-mateo`
- **Región:** us-east-1 (US East, N. Virginia)
- **Sitio:** blog *Apuntes de IAW* (Jekyll, tema `minima`)
- **URL:** <http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com>

## 1. Preparar el sitio

1. Configurar `_config.yml`:

   ```yaml
   baseurl: ""
   url: "http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com"
   ```

2. Construir el sitio:

   ```bash
   bundle exec jekyll build
   ```

3. Comprobar que existen `_site/index.html` y `_site/404.html`.

??? example "Archivo `_config.yml` completo del ejercicio 1B"
    ```yaml
    # Welcome to Jekyll!
    #
    # This config file is meant for settings that affect your whole blog, values
    # which you are expected to set up once and rarely edit after that. If you find
    # yourself editing this file very often, consider using Jekyll's data files
    # feature for the data you need to update frequently.
    #
    # For technical reasons, this file is *NOT* reloaded automatically when you use
    # 'bundle exec jekyll serve'. If you change this file, please restart the server process.
    #
    # If you need help with YAML syntax, here are some quick references for you:
    # https://learn-the-web.algonquindesign.ca/topics/markdown-yaml-cheat-sheet/#yaml
    # https://learnxinyminutes.com/docs/yaml/
    #
    # Site settings
    # These are used to personalize your new site. If you look in the HTML files,
    # you will see them accessed via {{ site.title }}, {{ site.email }}, and so on.
    # You can create any custom variable you would like, and they will be accessible
    # in the templates via {{ site.myvariable }}.

    title: Apuntes de IAW
    author: Mateo Gutierrez
    email: mgutierrezc16@educantabria.es
    description: >- # this means to ignore newlines until "baseurl:"
      Blog de prácticas del módulo Implantación de Aplicaciones Web: 
      servidores web, contenedores y despliegue.
    lang: es
    timezone: Europe/Madrid
    baseurl: "" # the subpath of your site, e.g. /blog
    url: "http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com" # the base hostname & protocol for your site, e.g. http://example.com
    twitter_username: jekyllrb
    github_username:  jekyll

    github_username: MateoGc112
    twitter_username: Mattix

    # Build settings
    theme: minima
    plugins:
      - jekyll-feed

    # Exclude from processing.
    # The following items will not be processed, by default.
    # Any item listed under the `exclude:` key here will be automatically added to
    # the internal "default list".
    #
    # Excluded items can be processed by explicitly listing the directories or
    # their entries' file path in the `include:` list.
    #
    # exclude:
    #   - .sass-cache/
    #   - .jekyll-cache/
    #   - gemfiles/
    #   - Gemfile
    #   - Gemfile.lock
    #   - node_modules/
    #   - vendor/bundle/
    #   - vendor/cache/
    #   - vendor/gems/
    #   - vendor/ruby/
    #   - README.md
    #   - Gemfile
    #   - Gemfile.lock
    ```

## 2. Crear y configurar el bucket (consola web)

1. **Crear el bucket** con nombre único `iaw-actividad21-1b-gutierrez-mateo` en la región de trabajo (us-east-1). S3 no admite mayúsculas, por eso el nombre va en minúsculas.
2. **Permisos:** desactivar *Bloquear todo el acceso público* y confirmar el aviso.
3. **Propiedades → Alojamiento de sitios web estáticos:** activarlo con documento de índice `index.html` y documento de error `404.html`.
4. **Permisos → Política del bucket:** pegar la siguiente política:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Sid": "LecturaPublica",
       "Effect": "Allow",
       "Principal": "*",
       "Action": "s3:GetObject",
       "Resource": "arn:aws:s3:::iaw-actividad21-1b-gutierrez-mateo/*"
     }]
   }
   ```

   !!! note "Nota sobre AWS Academy"
       En el entorno AWS Academy el editor muestra un error de `access-analyzer:ValidatePolicy`. Es solo el validador; la política se guarda igualmente.

## 3. Primera subida (consola)

1. En **Objetos → Cargar**, arrastrar el *contenido* de `_site` (no la carpeta).
2. Abrir el punto de enlace del sitio web que aparece en *Propiedades*:

   `http://iaw-actividad21-1b-gutierrez-mateo.s3-website-us-east-1.amazonaws.com`

3. Comprobar:
   - La portada.
   - Un post.
   - Una página interna.
   - Una URL inexistente, que debe mostrar la página 404 personalizada.

!!! info "Por qué HTTP y no HTTPS"
    El punto de enlace de alojamiento web estático de S3 solo funciona con **HTTP**.
    Para servir el sitio con HTTPS habría que poner delante una distribución de **Amazon CloudFront**.
