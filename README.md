# Music Explorer App

Aplicación móvil de música desarrollada con React Native, Expo Router y TypeScript. Consume una API de artistas y los muestra en una lista, con pantalla de detalle y registro de usuario.

## Funcionalidades
- Navegación entre pantallas (inicio, detalle y registro) con Expo Router
- Consumo de una API REST de artistas musicales
- Configuración mediante variables de entorno
- Pruebas automatizadas de componentes y del cliente de la API

## Tecnologías
React Native · Expo · Expo Router · TypeScript · Jest

## Capturas
<!-- Sube 2 o 3 capturas desde tu celular a una carpeta /screenshots y enlázalas aquí -->
<!-- Ejemplo: ![Inicio](screenshots/home.png) -->

## Cómo correrlo

1. Instala las dependencias
   ```bash
   npm install
   ```

2. Crea tu archivo de variables de entorno a partir del ejemplo
   ```bash
   cp .env.example .env
   ```
   Agrega ahí la URL de la API.

3. Inicia la app
   ```bash
   npx expo start
   ```
   Puedes abrirla en un emulador de Android (Android Studio), en un dispositivo físico con Expo Go, o en un simulador de iOS.

## Pruebas
```bash
npm test
```

## Estructura
- `app/`: pantallas y rutas (file-based routing)
- `components/`: componentes reutilizables, como `ArtistList`
- `types/`: tipos de TypeScript
- `api-client.ts`: cliente para consumir la API
-
