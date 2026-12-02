<div align="center">

# GA-TL-04 · FORM

**Taller: diseño y documentación de API REST con OpenAPI**

![UTEQ](https://img.shields.io/badge/UTEQ-Ingenier%C3%ADa%20de%20Software-1f6feb?style=flat-square)
![Asignatura](https://img.shields.io/badge/Aplicaciones%20Distribuidas-ISR--701-8957e5?style=flat-square)
![Actividad](https://img.shields.io/badge/Actividad-GA--TL--04-2da44e?style=flat-square)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0.3-6ba539?style=flat-square)
![LaTeX](https://img.shields.io/badge/Documento-LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

</div>

---

**Actividad:** GA-TL-04 FORM (FORM-TL-03 en la guía): contrato OpenAPI del microservicio de Inspecciones (MS-02) del sistema de Revisión Técnica Vehicular (RTV).

**Asignatura:** Aplicaciones Distribuidas (ISR-701) · UTEQ · Ingeniería de Software · 7.º nivel, paralelo A · SPA 2026-2027

**Modalidad:** grupal, equipo GLMR.

## Integrantes

| Integrante | Usuario de GitHub |
|---|---|
| García Bazurto Kevin Leonel | yaser-uwu |
| Lombeida Escaleras Bryan Humberto | BryanLomb |
| Manotoa Alava Carlos Alexander | CarlosManotoa007 |
| Reinoso Vélez Eduardo David | ereinosov |

## Estructura del repositorio

```
README.md                           este archivo
docs/
├── FORM-TL-03.tex                  documento LaTeX (archivo principal)
├── FORM-TL-03.pdf                  PDF compilado
├── latex/                          sección de cada integrante
├── referencias/                    referencias en BibTeX, un archivo por integrante
├── convenciones.md                 convenciones del listado paginado
├── api/
│   ├── openapi.yaml                contrato OpenAPI consolidado (cinco operaciones)
│   ├── endpoints/                  fragmentos de cada integrante
│   ├── schemas/                    esquemas de datos, errores y autenticación
│   └── postman/                    colección, solicitudes individuales y entorno
└── evidencias/                     capturas de Swagger Editor y de Postman
```

## Compilar el PDF

- **Compilador:** `pdflatex` y `biber` (MiKTeX o TeX Live).
- **Archivo principal:** `docs/FORM-TL-03.tex`
- **Dependencias:** paquetes estándar de LaTeX (`fontenc`, `inputenc`, `geometry` e `hyperref`) y `biblatex` con estilo IEEE, que usa `biber` como motor. Las referencias están en `docs/referencias/*.bib`, un archivo por integrante.
- **Orden de comandos**, desde la carpeta `docs/` (las secciones y los `.bib` se cargan con rutas relativas a esa carpeta):

```
cd docs
pdflatex FORM-TL-03.tex
biber FORM-TL-03
pdflatex FORM-TL-03.tex
pdflatex FORM-TL-03.tex
```

El resultado es `docs/FORM-TL-03.pdf`. `biber` genera la lista de referencias y las dos últimas pasadas resuelven las citas y los enlaces internos.

## Validar el contrato

1. Abrir https://editor.swagger.io.
2. Usar **File → Import file** y cargar `docs/api/openapi.yaml`.
3. Comprobar que no aparece ningún error en el editor y que se listan las cinco operaciones de `/api/v1/inspecciones` y `/api/v1/inspecciones/{inspeccionId}`.

## Probar la colección de Postman

1. En Postman, **Import** y cargar los dos archivos de `docs/api/postman/`: `rtv-inspecciones.postman_collection.json` y `rtv-local.postman_environment.json`.
2. Seleccionar el entorno **FORM-TL-03 RTV - Local**. `baseUrl` es `http://127.0.0.1:8080`, el Gateway local de desarrollo.
3. Completar la variable `token` con un JWT válido. Se deja vacía en el repositorio.

Las colecciones `creacion-inspeccion`, `actualizacion-inspeccion` y `rtv-listado` son las solicitudes individuales de cada integrante; la colección `rtv-inspecciones` las reúne.
