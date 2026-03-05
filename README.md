# Proyecto MovilWeb - DeliveryExpress 🛵📦

[**🔗 Ver Sitio Web en Vivo**](https://www.deliveryexpress.com.co/)

Este repositorio contiene el código fuente de la página web de presentación para la empresa **DeliveryExpress**. Originalmente construida en HTML puro y ahora **migrada a Astro 5**, diseñada para ofrecer la máxima velocidad, rendimiento y mantenibilidad, manteniendo un enfoque en el diseño responsivo y la accesibilidad ("MovilWeb").

## 📖 Descripción

El proyecto es una solución web que sirve como carta de presentación digital para DeliveryExpress. Está construido utilizando estándares web modernos y el ecosistema de Astro, empleando una arquitectura basada en componentes que separa la interfaz en piezas modulares y reutilizables.

## 🛠️ Tecnologías Utilizadas

El proyecto ha sido desarrollado utilizando las siguientes tecnologías:

*   **Astro 5:** Framework principal utilizado para generar un sitio súper rápido enviando la menor cantidad de JavaScript posible al cliente.
*   **HTML5 & CSS3:** Para la estructura semántica y el diseño visual global.
*   **JavaScript (Vanilla JS):** Para interactividades ligeras en el lado del cliente (como el Carrusel).

## 📂 Estructura del Proyecto

El proyecto sigue la estructura recomendada por Astro:

```text
Proyecto-MovilWeb/
├── public/                 # Archivos estáticos públicos (No procesados por Vite)
│   ├── css/                # Hoja de estilos global (Style.css)
│   └── img/                # Imágenes, logotipos y recursos gráficos
├── src/
│   ├── components/         # Componentes UI reutilizables de Astro (.astro)
│   │   ├── Activos.astro
│   │   ├── Beneficios.astro
│   │   ├── Carrusel.astro
│   │   ├── Cobertura.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Nosotros.astro
│   │   └── Servicios.astro
│   ├── layouts/            # Plantillas maestras de diseño
│   │   └── Layout.astro    # Base del HTML con etiquetas SEO y llamadas a CSS
│   └── pages/              # Rutas de navegación (file-based routing)
│       └── index.astro     # Punto de entrada / Página principal
├── package.json            # Dependencias y scripts de NPM
└── astro.config.mjs        # Archivo de configuración principal de Astro
```

