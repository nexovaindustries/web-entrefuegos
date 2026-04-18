# Entrefuegos — Landing Page

## Cómo abrirlo

### Opción 1 (más simple): doble click
Abre `index.html` directamente. La mayoría de navegadores modernos (Chrome, Edge, Firefox, Safari) muestran el PDF embebido sin problemas.

### Opción 2 (recomendado): servidor local
Si el PDF no carga al hacer doble click, corre un servidor local:

**Windows:** doble click en `servidor.bat`
**Mac/Linux:** abre terminal en esta carpeta y ejecuta `./servidor.sh`

Luego abre en el navegador: http://localhost:8080

## Estructura
```
index.html          ← archivo principal
img/                ← fotos del restaurante
carta/              ← carta PDF oficial
servidor.bat/.sh    ← servidor local opcional
```

## Antes de publicar
- Ajustar dirección exacta si no es Av. Víctor Andrés Belaúnde C6
- Confirmar precios reales de la carta (los actuales son aproximados)
- Verificar horarios reales
- Apuntar el dominio final al hosting
