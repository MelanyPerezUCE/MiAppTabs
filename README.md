# MiAppTabs

Aplicación Expo + React Native con navegación por pestañas (tabs). Usa Expo Router y un layout con pestañas definido en [app/(tabs)/_layout.tsx](app/(tabs)/_layout.tsx).


## Requisitos previos
- Node.js (versión compatible con Expo)
- npm 
- Expo CLI (opcional): `npm install -g expo-cli` o usar `npx expo`



## Comandos útiles
```bash
# Iniciar el servidor de desarrollo (Metro / Expo)
npx expo start

# Abrir en Android
npm run android

# Abrir en iOS
npm run ios

# Iniciar web
npm run web
```

## Notas específicas del proyecto
- La navegación por pestañas se configura en [app/(tabs)/_layout.tsx](app/(tabs)/_layout.tsx). Las pantallas se registran como rutas dentro de la carpeta `(tabs)`.  
- El tema y colores usan [`useColorScheme`](components/useColorScheme.ts) y los valores de colores desde [constants/Colors.ts](constants/Colors.ts).  
- Para evitar errores de hidratación en web se usa [`useClientOnlyValue`](components/useClientOnlyValue.ts / .web.ts) en las opciones de navegación.  
- El archivo [app/+html.tsx](app/+html.tsx) contiene ajustes para la salida web (background responsivo y reset de ScrollView para la web).  
- Fuentes: la fuente SpaceMono se carga en [app/_layout.tsx](app/_layout.tsx) antes de ocultar el splash screen.


## Depuración
- Verifica rutas y layouts en [app/](app/) si hay problemas de navegación.  
- Revisa la carga de fuentes y el splash en [app/_layout.tsx](app/_layout.tsx) si la pantalla se queda en blanco.
