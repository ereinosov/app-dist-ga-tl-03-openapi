<div align="center">

# GA-TL-03

**Taller de diseño y documentación del API REST con OpenAPI 3**

![UTEQ](https://img.shields.io/badge/UTEQ-Ingenier%C3%ADa%20de%20Software-1f6feb?style=flat-square)
![Asignatura](https://img.shields.io/badge/Aplicaciones%20Distribuidas-ISR--701-8957e5?style=flat-square)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-Colecci%C3%B3n-FF6C37?style=flat-square&logo=postman&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-Informe-008080?style=flat-square&logo=latex&logoColor=white)

</div>

---

Séptimo nivel, paralelo A · SPA 2026-2027 · Actividad individual de Eduardo David Reinoso Vélez, que define el contrato OpenAPI 3 y la colección de Postman del microservicio principal del Proyecto Fin de Curso.

Repositorio: https://github.com/ereinosov/app-dist-ga-tl-03-openapi

## Estructura
```
/docs/api/       openapi.yaml y colección de Postman (JSON)
/docs/capturas/  capturas de la validación en Swagger Editor
/docs/           ga-tl-03.tex y su PDF compilado
```

## Compilación del documento
- Compilador: `pdflatex` (TeX Live o MiKTeX).
- Archivo principal: `docs/ga-tl-03.tex`.
- Comandos, desde la carpeta `docs/`: `pdflatex ga-tl-03.tex` y, después, `pdflatex ga-tl-03.tex` otra vez (la segunda pasada actualiza las referencias internas). El documento no usa bibliografía, así que no se ejecuta `biber`.
- Dependencias: `babel` (con el idioma español), `lmodern`, `microtype`, `geometry`, `array`, `booktabs`, `url`, `hyperref` y `titlesec`.
- Resultado: `docs/ga-tl-03.pdf`, de 2 páginas.

## Colección de Postman
1. En Postman, importar `docs/api/postulaciones.postman_collection.json` y `docs/api/postulaciones.postman_environment.json`.
2. Seleccionar el entorno «GA-TL-03 - local», que define `baseUrl` (`http://localhost:8083`) y `token`.
3. Para probar contra un servicio en ejecución, pegar un JWT válido en `token`. Los ejemplos de respuesta guardados en cada request son los de `docs/api/openapi.yaml`.

Captura de la colección importada, con el entorno seleccionado y un ejemplo de respuesta abierto: [`docs/capturas/postman-coleccion-importada.png`](docs/capturas/postman-coleccion-importada.png).
