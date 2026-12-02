# Teboo — Sitio web

Sitio web de **Teboo (Terra + Bamboo)**, estudio colombiano de arquitectura y construcción especializado en construcción sostenible con bambú, tierra y materiales naturales.

Es la versión web del portafolio 2026. La estructura y los textos salen del tablero de Miro del equipo (sección *Sitio web ideas*) y de la propuesta *Estructura estratégica del sitio web*.

![Portada con video de dron](docs/inicio.jpg)

## Secciones

| Sección | Contenido |
|---|---|
| **Inicio** | Video de dron en bucle, frase principal, presentación corta y fotos de obra |
| **Equipo** | Presentación, Santiago y Jose, botón “Conocer más del equipo” (Anaïs, Marie, Angie) y “Del boceto a la obra” |
| **Servicios** | Masterplanning & eco resorts, arquitectura residencial, diseño paramétrico y 3D, construcción especializada |
| **Proyectos** | Dos mapas (Colombia y Europa) con filtro Construcción / Taller / Diseño, lista y ficha de cada proyecto |
| **Cursos** | Talleres de bioconstrucción, enlace a la página de talleres y botón “Quiero organizar un taller” |
| **Instagram** | Últimas fotos de @teboo_arch |
| **Contacto** | Botón directo a WhatsApp y formulario que prepara el mensaje |

Página aparte **/talleres/** (también `en/talleres/` y `fr/talleres/`): próximos talleres, talleres realizados con galería (San José 2026, Villeréal 2025), qué se aprende y “Quiero organizar un taller”. Los talleres se editan en `ws_list` dentro de `build.py`.

![Introducción y fotos de obra](docs/intro.jpg)

![Quiénes somos](docs/quienes.jpg)

![Índice del portafolio](docs/portafolio.jpg)

![Ficha de proyecto](docs/ficha.jpg)

![Servicios](docs/servicios.jpg)

![Contacto](docs/contacto.jpg)

<img src="docs/movil.jpg" alt="Versión móvil" width="320">

## Cómo está hecho

Sitio estático, sin frameworks ni dependencias: se puede abrir directamente en el navegador.

```
index.html     página en español (generada)
en/index.html  página en inglés (generada)
fr/index.html  página en francés (generada)
data.py        proyectos (con coordenadas para el mapa) y galería, en ES/EN/FR  ← aquí se editan los textos de proyectos
build.py       textos de la página en ES/EN/FR y generación de los tres HTML
vendor/        Leaflet (mapa del portafolio)
style.css      estilos (paleta del logo, Bebas Neue y Abel, contrastes AA)
main.js        menú, video, filtros, fichas, galería arrastrable y formulario → WhatsApp
img/           fotos (img/p = proyectos), videos de portada (escritorio y móvil), logo, imagen para compartir
docs/          capturas de este README
```

Después de cambiar textos o fotos: `python3 build.py`.

Para verlo en local:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

## Publicación

El sitio se publica con **Vercel** conectado a este repositorio: cada cambio en la rama `main` se publica solo en un minuto. No hay comando de compilación (proyecto “Other”, directorio raíz).

## Pendiente

- **Instagram en vivo**: crear una cuenta gratuita en behold.so, conectar @teboo_arch y pegar el Feed ID en `BEHOLD_ID` (build.py). Mientras tanto se muestra una cuadrícula fija que lleva al perfil
- Fotos y texto del taller de Villeréal (2025): hoy aparece “Fotos y descripción próximamente”
- Apellidos y descripciones de Anaïs y Angie (`team3` en build.py)

- Fotos JPG de cada proyecto (las del Drive están en RAW .CR3)
- Más videos de dron cortos (menos de 10 MB) para montar los mejores momentos en la portada
- Textos de presentación de Santiago y José
- Revisar las traducciones al inglés y al francés
- Confirmar la ubicación de cada proyecto en el mapa (hoy: municipio aproximado, `lat`/`lng` en data.py)
- Texto definitivo de *Cabañas Lago Calima* y área de Baños Tierrita Linda
- Cifras reales (m² construidos, personas formadas) si el equipo quiere mostrarlas
- Tienda (libro, camisas) y enlaces a las demás redes sociales
- Poner el dominio definitivo en `SITE` (build.py) para que la vista previa al compartir funcione en todas las apps
- Dominio propio y hosting definitivo si se aprueba el sitio
