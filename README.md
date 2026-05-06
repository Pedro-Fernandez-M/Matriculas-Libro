# Matriculas-Libro

Aplicacion web de una sola pagina para gestionar y visualizar matriculas desde un archivo Excel.
Esta version esta orientada a uso administrativo y visualizacion rapida de datos.

## Demo

- Ejecucion local: abre `matriculas_fenner.html` en tu navegador.
- Usuario: `liceo`
- Clave: `2026`
- Demo online recomendada: publica este proyecto con GitHub Pages.

## Tecnologias usadas

- HTML5
- CSS3 (variables, grid, animaciones, responsive)
- JavaScript (Vanilla, ES6+)
- SheetJS (`xlsx.full.min.js`) para lectura de Excel en cliente
- Google Fonts (`Playfair Display`, `DM Sans`)

## Caracteristicas

- Login inicial de acceso
- Carga automatica/visual de datos de matriculas
- Tarjetas de resumen y metricas
- Tabla con filtros, busqueda, ordenamiento y paginacion
- Vista alternativa por tarjetas
- Exportacion de datos
- Diseno moderno con animaciones y enfoque responsive

## Estructura del proyecto

```text
FULTOLL/
  matriculas_fenner.html
  matriculas.xlsx
  README.md
```

## Como ejecutar en local

### Opcion rapida

1. Descarga o clona el repositorio.
2. Abre `matriculas_fenner.html` con doble click.

### Opcion recomendada (servidor local)

Si tienes Python instalado:

```bash
python -m http.server 5500
```

Luego abre:

```text
http://localhost:5500/matriculas_fenner.html
```

## Publicar en GitHub (paso a paso)

Ejecuta en la carpeta del proyecto:

```bash
git init
git add .
git commit -m "feat: primera version sistema de matriculas"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

## Activar GitHub Pages

1. Entra al repositorio en GitHub.
2. Ve a **Settings > Pages**.
3. En **Build and deployment** elige:
   - Source: `Deploy from a branch`
   - Branch: `main` y carpeta `/ (root)`
4. Guarda y espera 1-2 minutos.
5. Tu app quedara en una URL como:
   - `https://tu-usuario.github.io/tu-repo/`

## Seccion para reclutadores (portafolio)

Puedes copiar este bloque al inicio de tu README o perfil:

```md
## Sobre este proyecto

Este proyecto demuestra mi capacidad para construir interfaces web completas sin frameworks,
procesar datos reales desde Excel en el navegador, y transformar informacion en paneles utiles
para toma de decisiones administrativas.

## Lo que aporta a negocio

- Reduce tiempo de revision manual de matriculas
- Mejora trazabilidad con filtros y busquedas
- Facilita reportes con exportacion

## Mi rol

- Diseno de interfaz y experiencia de usuario
- Desarrollo frontend completo (HTML, CSS, JS)
- Integracion de lectura de datos con SheetJS
```

## Recomendaciones para buscar empleo (checklist)

- Ten 3 proyectos publicados (este + 2 mas diferentes)
- Cada repositorio con README profesional
- Agrega capturas de pantalla o GIF
- Incluye perfil de LinkedIn y correo profesional
- Ten CV en PDF con enlace publico
- Fija tus mejores repositorios en tu perfil de GitHub
- Crea una pequena bio tecnica en tu perfil

## Mejoras sugeridas (proximos pasos)

- Mover CSS/JS a archivos separados
- Agregar validaciones de datos mas robustas
- Incorporar pruebas basicas de funciones JS
- Implementar backend (Node.js o Python) para autenticacion real
- Agregar pipeline de CI con GitHub Actions

## Autor

**Tu Nombre**

- LinkedIn: `https://linkedin.com/in/tu-perfil`
- GitHub: `https://github.com/tu-usuario`
- Email: `tu-correo@dominio.com`

---

Si te interesa, puedo ayudarte a personalizar este README con tu nombre, enlaces reales y una version enfocada a vacantes Frontend o Full Stack.
>>>>>>> b521038 (feat: primera version sistema de matriculas)
