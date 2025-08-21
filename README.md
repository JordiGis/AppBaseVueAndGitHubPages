# Aplicación Base Vue.js + GitHub Pages

Esta es una aplicación base construida con Vue 3, Vite, Vue Router y Pinia. Perfecta para usar como punto de partida para nuevos proyectos con despliegue automático en GitHub Pages.

## 🚀 Características

- **Vue 3** con Composition API (`<script setup>`)
- **Vite** para desarrollo rápido
- **Vue Router** para navegación
- **Pinia** para gestión de estado
- **Bootstrap 5** para estilos
- **Bootstrap Icons** incluidos
- **GitHub Actions** configurado para deploy automático
- **GitHub Pages** listo para usar

## 🎯 Uso como Plantilla

### Opción 1: Usar como Template en GitHub
1. Haz clic en "Use this template" en GitHub
2. Crea tu nuevo repositorio
3. Clona el nuevo repositorio
4. Ejecuta `npm install`
5. Habilita GitHub Pages en Settings > Pages > Source: GitHub Actions

### Opción 2: Fork y Personalizar
1. Haz fork de este repositorio
2. Cambia el nombre en GitHub Settings
3. Actualiza `vite.config.js` con el nuevo nombre del repositorio
4. Personaliza según tus necesidades

## 📦 Instalación

```bash
npm install
```

## 🛠️ Desarrollo

```bash
npm run dev
```

## 🏗️ Construcción

```bash
npm run build
```

## 📋 Estructura del Proyecto

```
src/
├── components/     # Componentes reutilizables
├── views/         # Vistas/páginas
├── router/        # Configuración de rutas
├── stores/        # Estados globales (Pinia)
├── assets/        # Recursos estáticos
├── App.vue        # Componente raíz
└── main.js        # Punto de entrada
```

## 🎨 Personalización

Este proyecto está configurado como una base limpia. Puedes:

1. Agregar nuevas vistas en `src/views/`
2. Crear componentes en `src/components/`
3. Definir rutas en `src/router/routes.js`
4. Gestionar estado global en `src/stores/`

## 📚 Documentación

- [Vue 3](https://vuejs.org/)
- [Vite](https://vitejs.dev/)
- [Vue Router](https://router.vuejs.org/)
- [Pinia](https://pinia.vuejs.org/)
- [Bootstrap 5](https://getbootstrap.com/)

## 🌐 Demo

La aplicación está desplegada en: [https://jordigis.github.io/AppBaseVueAndGitHubPages/](https://jordigis.github.io/AppBaseVueAndGitHubPages/)