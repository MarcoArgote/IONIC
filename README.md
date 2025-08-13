cd C:\diseñoweb\IONIC# Proyecto Ionic Tabs

Este repositorio contiene una aplicación básica creada con Ionic usando la plantilla Tabs.

## Requisitos previos
- Node.js (v18 o superior recomendado)
- npm (v9 o superior)
- Ionic CLI

## Instalación de dependencias

1. Instala Ionic CLI globalmente (si no lo tienes):
   ```
npm install -g @ionic/cli
   ```
2. Clona este repositorio:
   ```
git clone <URL-de-tu-repositorio>
cd miApp
   ```
3. Instala las dependencias del proyecto:
   ```
npm install
   ```

## Ejecución en navegador

```
ionic serve
```

## Ejecución en emulador/dispositivo Android

1. Instala las plataformas necesarias:
   ```
ionic capacitor add android
   ```
2. Abre el proyecto en Android Studio:
   ```
ionic capacitor open android
   ```
3. Ejecuta el proyecto en un emulador o dispositivo conectado.

## Ejecución en emulador/dispositivo iOS (macOS requerido)

1. Instala la plataforma iOS:
   ```
ionic capacitor add ios
   ```
2. Abre el proyecto en Xcode:
   ```
ionic capacitor open ios
   ```
3. Ejecuta el proyecto en un simulador o dispositivo conectado.

## Notas
- Asegúrate de tener configurado Android Studio o Xcode para ejecutar en dispositivos/emuladores.
- Si tienes dudas, consulta la [documentación oficial de Ionic](https://ionicframework.com/docs/intro/cli).

---

**Autor:** Marco Ariel Argote Gonzales
