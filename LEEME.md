# Proyectos Svelte + Vite (Instructivo SENA)

Requisito: Node.js LTS instalado (https://nodejs.org).

Para cada carpeta:

    cd nombre-del-proyecto
    npm install
    npm run dev        # abre http://localhost:5173

Proyectos: app-inicial, app-par-impar, app-paises-suramerica,
consumo-api-placeholder, api-rick-morty.

Despliegue en GitHub Pages (api-rick-morty):
1. Cambia `base` en vite.config.js por '/NOMBRE-DE-TU-REPO/'
2. git init / add / commit / remote add origin ... / push
3. npm run deploy
4. En GitHub: Settings > Pages > rama gh-pages, carpeta /(root)
