# Actividad 21 – Despliegue de sitios web estáticos

![Flujo de publicación](img/flujo.png)

Este sitio, generado con **MkDocs** y el tema **Material for MkDocs**, documenta los
ejercicios de la *parte B* de la Actividad 21. En ellos se publican sitios web estáticos
en distintos servicios de hosting.

## Ejercicios documentados

| Ejercicio | Contenido |
|-----------|-----------|
| [Ejercicio 1B](1B/index.md) | Publicación del blog Jekyll *Apuntes de IAW* en un bucket de **Amazon S3** con alojamiento web estático |
| [Ejercicio 2B](2B/index.md) | Despliegue continuo (CI/CD) del blog Lagrange en **AWS Amplify** conectado a GitHub |
| [Ejercicio 3B](3B/index.md) | Publicación del sitio Jekyll en **AWS Amplify sin Git**, subiendo un ZIP (consola y AWS CLI) |
| [Ejercicio 4B](4B/index.md) | Documentación MkDocs en un bucket **S3**, servida por **Amplify** (y CloudFront, no permitido en el laboratorio) |

## Comparativa de los despliegues

| | 1B · Amazon S3 | 2B · Amplify + GitHub | 3B · Amplify sin Git |
|---|---|---|---|
| ¿Quién compila Jekyll? | Nosotros, en local | Amplify, en la nube | Nosotros, en local |
| Cómo se sube | Contenido de `_site` al bucket | `git push` | ZIP con el contenido de `_site` |
| HTTPS | No (solo HTTP) | Sí | Sí |
| Despliegue automático | No | Sí | No |

## ¿Dónde está publicado este sitio?

El mismo código fuente se despliega en dos plataformas:

- **GitHub Pages**, con un flujo de trabajo de GitHub Actions: <https://MateoGc112.github.io/actividad21-4A/>
- **Cloudflare Pages**, conectado al mismo repositorio: <https://actividad21-4a.pages.dev>

!!! info "Cómo funciona"
    Cada vez que se hace `git push` a la rama `main`, GitHub Actions y Cloudflare Pages
    ejecutan `mkdocs build` y publican la carpeta `site` generada.

## Tecnologías utilizadas

- **MkDocs**: generador de sitios estáticos escrito en Python.
- **Material for MkDocs**: tema con modo claro/oscuro, buscador y navegación por pestañas.
- **Python 3 y venv**: instalados en la instancia *nodo-1* del laboratorio de AWS.
- **GitHub Actions** y **Cloudflare Pages**: compilación y publicación automáticas.
