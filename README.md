# 🏷️ Cuppon - Plataforma de Cupones de Descuento

Una plataforma web moderna y responsive que muestra ofertas y cupones de descuento para diversos servicios y productos en Chile.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3.2-7952B3?style=flat&logo=bootstrap&logoColor=white)

## 🌐 Demo en Vivo

**🔗 [Ver sitio web](https://g1i2s.github.io/coupon/)**

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Características](#-características)
- [Tecnologías](#-tecnologías)
- [Instalación](#-instalación)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Cupones Disponibles](#-cupones-disponibles)
- [Capturas de Pantalla](#-capturas-de-pantalla)
- [Uso](#-uso)
- [Compatibilidad](#-compatibilidad)
- [Contribuciones](#-contribuciones)
- [Licencia](#-licencia)

## 🎯 Descripción

**Cuppon** es una plataforma web diseñada para mostrar ofertas y promociones de diferentes categorías de productos y servicios. El sitio permite a los usuarios:

- Explorar cupones de descuento organizados en tarjetas visuales
- Ver detalles de cada oferta (precio, descripción, ubicación)
- Suscribirse para recibir cupones directamente en su correo electrónico
- Navegar fácilmente desde cualquier dispositivo gracias a su diseño responsive

## ✨ Características

### Funcionalidades Principales

- ✅ **Diseño Responsive**: Totalmente adaptable a móviles, tablets y escritorio
- ✅ **Catálogo Visual**: Grid de tarjetas con imágenes atractivas
- ✅ **Información Detallada**: Cada cupón incluye título, descripción, precio y ubicación
- ✅ **Formulario de Suscripción**: Captura de leads para envío de cupones por email
- ✅ **Navegación Intuitiva**: Barra de navegación con menú responsive
- ✅ **Iconografía**: Uso de Font Awesome para mejorar la UX

### Diseño UI/UX

- Paleta de colores verde corporativo
- Tipografía moderna con Google Fonts (Roboto)
- Sistema de tarjetas con hover effects
- Footer informativo
- Espaciado y márgenes consistentes

## 🛠️ Tecnologías

| Tecnología | Versión | Descripción |
|------------|---------|-------------|
| **HTML5** | - | Estructura semántica del sitio |
| **CSS3** | - | Estilos personalizados |
| **Bootstrap** | 5.3.2 | Framework CSS responsive |
| **Font Awesome** | 6.4.0 | Biblioteca de iconos |
| **Google Fonts** | - | Fuente Roboto (300, 500) |

### CDNs Utilizados

```html
<!-- Bootstrap CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;500&display=swap" rel="stylesheet">

<!-- Font Awesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
```

## 📦 Instalación

### Opción 1: Clonar el repositorio

```bash
git clone https://github.com/G1I2S/coupon.git
cd coupon
```

### Opción 2: Descargar ZIP

1. Descarga el proyecto como archivo ZIP
2. Extrae los archivos en tu directorio de preferencia

### Ejecutar el Proyecto

```bash
# Simplemente abre el archivo index.html en tu navegador
# No requiere servidor web ni instalación de dependencias
```

**O usa un servidor local:**

```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (http-server)
npx http-server

# Con PHP
php -S localhost:8000
```

Luego abre `http://localhost:8000` en tu navegador.

## 📁 Estructura del Proyecto

```
CUPON/
│
├── index.html              # Página principal
├── README.md              # Documentación del proyecto
│
└── ASSETS/
    │
    ├── CSS/
    │   └── Style.css      # Estilos personalizados
    │
    └── IMG/
        ├── cupon-1.jpg    # Imagen Plumón Coral Fleece
        ├── cupon-2.jpg    # Imagen V for Vegan
        ├── cupon-3.jpg    # Imagen Clínica Dental
        ├── cupon-4.jpg    # Imagen Suricata Almacén
        ├── cupon-5.jpg    # Imagen Stukids
        ├── cupon-6.jpg    # Imagen San Pedro de Atacama
        ├── logo-black.png # Logo negro
        └── logo-white.png # Logo blanco
```

## 🎫 Cupones Disponibles

| Categoría | Producto/Servicio | Precio | Ubicación |
|-----------|-------------------|--------|-----------|
| 🛏️ Hogar | Plumón Coral Fleece | $22.990 | 9191 Avenida Vitacura |
| 🥗 Gastronomía | Menú Completo V for Vegan | $12.990 | 777 Jesse Pinkman |
| 🦷 Salud | Evaluación + Blanqueamiento Dental | $25.990 | 1342 Blanco Encalada |
| 🍽️ Restaurante | Colación para 2 + Postre | $2.100 | 1071 Miguel Claro |
| 🎮 Entretenimiento | Tickets para Stukids | $2.500 | 133 El Tranque |
| ✈️ Turismo | 1-2 Noches en San Pedro de Atacama | $44.100 | D-Latam Travel |

## 📸 Capturas de Pantalla

> **Nota**: Agrega capturas de pantalla del proyecto en esta sección para mostrar el diseño visual.

## 💻 Uso

### Navegación

1. **Explorar Cupones**: Navega por el grid de tarjetas para ver todas las ofertas disponibles
2. **Ver Detalles**: Cada tarjeta muestra imagen, título, descripción, precio y ubicación
3. **Suscribirse**: Completa el formulario con tu nombre y correo para recibir cupones

### Componentes Principales

#### Navbar
```html
<!-- Barra de navegación verde con logo y menú responsive -->
<nav class="navbar navbar-expand-md navbar-dark bg-success">
  <!-- Contenido del navbar -->
</nav>
```

#### Grid de Cupones
- Sistema de 3 columnas en desktop
- Adaptable a 1 columna en móvil
- Altura uniforme con clase `h-100`

#### Formulario de Suscripción
- Campo de nombre
- Campo de email
- Botón de envío verde

## 🌐 Compatibilidad

### Navegadores Soportados

| Navegador | Versión Mínima |
|-----------|----------------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |
| Opera | 76+ |

### Dispositivos

- ✅ Desktop (1920px+)
- ✅ Laptop (1024px - 1919px)
- ✅ Tablet (768px - 1023px)
- ✅ Mobile (320px - 767px)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si deseas mejorar el proyecto:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request

## 📝 Mejoras Futuras

- [ ] Implementar funcionalidad de filtrado por categoría
- [ ] Agregar sistema de búsqueda
- [ ] Integrar backend para procesamiento de formularios
- [ ] Implementar carrito de cupones
- [ ] Agregar sistema de favoritos
- [ ] Implementar paginación para más cupones
- [ ] Agregar modo oscuro

## 📄 Licencia

Este proyecto fue creado como parte de un desafío educativo.

**© 2025 Desafío Cuppon**

---

⭐ Si te gustó este proyecto, ¡no olvides darle una estrella!

**Desarrollado con ❤️ usando Bootstrap 5**
