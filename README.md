<p align="center"><img src="logo.png" width="140" alt="Logo de Shiori AI"></p>

# Shiori AI: IA local y gratis para laptops con 8 GB de RAM, en español

Shiori AI es un asistente de inteligencia artificial para PC modestas con Windows. Funciona con el procesador, sin tarjeta gráfica, sin instalación y sin suscripción.

### [⬇️ Descargar Shiori AI para Windows](https://github.com/proyecto-sukunai/shiori/releases/latest)

![Shiori AI escribiendo un correo](shiori_chat.jpg)

## Qué puede hacer

- **Chat con IA en tu laptop:** tus conversaciones se guardan en tu computadora.
- **Documentos:** ayuda con tareas básicas de análisis.
- **Internet, cuando se lo pides:** investiga temas y busca imágenes, noticias y el clima.
- **Modelos para tu equipo:** te muestra primero los que caben en tu memoria RAM.

## Requisitos

- Windows 10 u 11 de 64 bits.
- 8 GB de RAM o más.
- Unos 3 GB libres para el modelo.
- La tarjeta gráfica es opcional (Vulkan).

## Cómo empezar

1. Descarga el archivo ZIP y descomprímelo donde quieras.
2. Abre `Shiori_AI.exe`. Windows puede avisar de que el programa no está firmado: «Más información → Ejecutar de todas formas».
3. Ve a **Ajustes y modelos → Descargar más modelos**. Para 8 GB de RAM recomendamos:
   - **NVIDIA Nemotron 3 Nano 4B** (Q4_K_M, 2.6 GB): el mejor equilibrio.
   - **Gemma 3 1B** (0.7 GB): más rápido, con respuestas sencillas.
4. Escribe tu primer mensaje.

## Dónde se desarrolló

Shiori se desarrolla y se prueba en esta PC. Es solo un dato informativo: **no son las especificaciones recomendadas ni las mínimas**. Lo que necesitas está en «Requisitos».

| Componente | Modelo |
|---|---|
| Procesador | Intel Xeon W-2155 (10 núcleos) |
| Memoria | 16 GB de RAM DDR4 |
| Tarjetas gráficas | NVIDIA Quadro P2000 (5 GB) y Quadro P1000 (4 GB); la captura se hizo solo con el procesador |
| Sistema | Windows 10 Pro for Workstations |

## Preguntas frecuentes

**¿Funciona sin internet?** Sí, una vez descargado el modelo. Necesitan internet las búsquedas, las noticias, el clima y las descargas.

**¿Es gratis?** Sí. Es gratuita, pero no es de código abierto. Consulta la [licencia](LICENCIA.txt), la [privacidad](PRIVACIDAD.txt) y los [componentes de terceros](TERCEROS.txt).

**¿Tienes una PC más potente?** Prueba [Yori AI](https://github.com/proyecto-sukunai/yori), con creación de imágenes y aplicación para Android.

---

**In English:** Shiori AI is a free, portable, local AI assistant for Windows laptops with 8 GB of RAM. It runs small GGUF models on the CPU, no GPU required. The interface is in Spanish.

Shiori AI es parte de **Proyecto Sukunai**.
