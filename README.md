# Uber Control Pro Landing Page

Landing page comercial estatica para Uber Control Pro, optimizada para conversion y publicacion en GitHub Pages.

## Publicacion en GitHub Pages

1. Crea un repositorio nuevo en GitHub.
2. Sube este proyecto al repositorio.
3. En GitHub, entra a `Settings` > `Pages`.
4. En `Build and deployment`, selecciona:
   - Source: `GitHub Actions`
5. Guarda los cambios.

El workflow `.github/workflows/pages.yml` publicara la pagina automaticamente cada vez que hagas push a `main`.

GitHub publicara la pagina en una URL similar a:

```text
https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/
```

Tambien puedes publicar sin Actions usando:

- Source: `Deploy from a branch`
- Branch: `main`
- Folder: `/ (root)`

## Archivos principales

- `index.html`: estructura de la landing.
- `styles.css`: estilos responsive y direccion visual.
- `imagenes/`: recursos graficos usados por la pagina.

## Demo enlazada

Los botones de demo apuntan a:

```text
https://jonathanse-design.github.io/-Uber-Control-Pro/?demo=true
```
