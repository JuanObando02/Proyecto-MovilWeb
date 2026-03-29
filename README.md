# 🛵 Proyecto MovilWeb - DeliveryExpress

[![Astro](https://img.shields.io/badge/Astro-5.0+-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Website](https://img.shields.io/badge/Sitio_Web-En_Vivo-brightgreen)](https://www.deliveryexpress.com.co/)

Este repositorio contiene el código fuente de la página web de presentación para la empresa **DeliveryExpress**. 

Originalmente construida en HTML puro y ahora **migrada a Astro 5**, esta plataforma está diseñada para ofrecer el máximo rendimiento, velocidad de carga y una estructura SEO optimizada, manteniendo un enfoque en el diseño responsivo y la accesibilidad ("MovilWeb").

---

## 🚀 Guía de Inicio Rápido

Sigue estos pasos para ejecutar el proyecto en tu entorno local.

### Requisitos previos
*   **Node.js**: Versión 18.17.1 o superior.
*   **NPM**: Gestor de paquetes (incluido con Node.js).

### Instalación
1.  Clona el repositorio:
    ```bash
    git clone https://github.com/JuanObando02/Proyecto-MovilWeb.git
    ```
2.  Navega a la carpeta del proyecto:
    ```bash
    cd Proyecto-MovilWeb
    ```
3.  Instala las dependencias:
    ```bash
    npm install
    ```

### Comandos Disponibles
| Comando | Acción |
| :--- | :--- |
| `npm run dev` | Inicia un servidor de desarrollo local con recarga en vivo. |
| `npm run build` | Compila el proyecto para producción en la carpeta `./dist`. |
| `npm run preview` | Ejecuta una vista previa local del sitio compilado. |

---

## 🛠️ Tecnologías Utilizadas

*   **Astro 5:** Framework "web-first" para generar sitios estáticos ultrarrápidos.
*   **HTML5 & CSS3:** Estructura semántica y diseño visual (localizado en `public/css`).
*   **JavaScript (Vanilla JS):** Interactividades ligeras y control del carrusel.
*   **Google Fonts:** Tipografía optimizada para lectura.

---

## 📂 Estructura del Proyecto

El proyecto sigue la arquitectura modular de Astro:

```text
Proyecto-MovilWeb/
├── public/                 # Archivos estáticos (No procesados por Vite)
│   ├── css/                # Hojas de estilo (Style.css, index.css)
│   └── img/                # Activos gráficos, logos y recursos
├── src/
│   ├── components/         # Bloques de construcción UI (.astro)
│   │   ├── Activos.astro
│   │   ├── Beneficios.astro
│   │   ├── Carrusel.astro
│   │   ├── Cobertura.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Nosotros.astro
│   │   └── Servicios.astro
│   ├── layouts/            # Plantillas base de diseño
│   │   └── Layout.astro    # Contenedor principal con metadatos SEO
│   └── pages/              # Rutas del sitio (File-based routing)
│       └── index.astro     # Página de inicio principal
├── package.json            # Scripts y dependencias de NPM
├── astro.config.mjs        # Configuración de Astro
└── LICENSE                 # Licencia GPL v3
```

---

## 📄 Licencia

Este proyecto está bajo la licencia **GNU GPL v3**. 

Esto significa que eres libre de usar, modificar y distribuir el código, siempre y cuando cualquier mejora o trabajo derivado sea **obligatoriamente compartido bajo la misma licencia** y con el código fuente disponible. 

Para más detalles, consulta el archivo [LICENSE](./LICENSE).

---
Desarrollado con ❤️ para **DeliveryExpress**.
