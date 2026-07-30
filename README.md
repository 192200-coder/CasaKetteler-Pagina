# Casa Ketteler — Página de descarga

Página estática que reparte la app Android de **Casa Ketteler** a los residentes.
Alojada en Netlify; el APK viaja en este mismo repositorio.

## Contenido

| Archivo | Para qué sirve |
|---------|----------------|
| `index.html` | La página (todo el estilo va dentro, no depende de nada externo) |
| `CasaKetteler.apk` | La app firmada que descargan los residentes |
| `netlify.toml` | Fuerza que el `.apk` se descargue en vez de abrirse |

## Publicar en Netlify

1. En Netlify: **Add new site → Import an existing project → GitHub**.
2. Elegir este repositorio.
3. Dejar la configuración tal cual (**no** hay comando de build; carpeta a publicar: `.`).
4. **Deploy.** Cada `git push` a `main` vuelve a publicar el sitio solo.

## Actualizar la app a una versión nueva

```bash
# 1) Generar el APK firmado en el proyecto del frontend
#    (front-ketteler)  ->  android/app/build/outputs/apk/release/app-release.apk

# 2) Reemplazarlo aquí con el nombre que espera la página
cp <ruta>/app-release.apk CasaKetteler.apk

# 3) Subirlo
git add CasaKetteler.apk
git commit -m "Actualiza el APK a la version X"
git push
```

> Si cambia la versión o el peso, actualizar también la línea
> `Android · versión 1.0 · 6.8 MB` en `index.html`.

## Notas

- El APK está **firmado** (esquema v2). Sin firma, Android no lo instala.
- Requiere **Android 10 (API 29)** o superior.
- El límite de GitHub es 100 MB por archivo; el APK pesa ~7 MB, así que va cómodo.
- La app solo registra asistencia dentro de la red Wi-Fi de la residencia.
