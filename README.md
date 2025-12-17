# Proyecto Quiz - Next.js

Aplicación de ejemplo para un quiz interactivo con Next.js (App Router) y Tailwind CSS.

Instrucciones rápidas (Windows PowerShell):

1. Instalar dependencias:

```powershell
cd "c:\Users\Thiago\Desktop\final de diseño web"
npm install
```

2. Ejecutar en modo desarrollo:

```powershell
npm run dev
```

3. Abrir en el navegador: `http://localhost:3000`

Notas:
- El quiz usa `localStorage` para pasar resultados entre páginas.
- El temporizador está activado por defecto en `app/quiz/page.tsx`. Cambia `useTimer` a `false` si no quieres usarlo.
- Asegúrate de ejecutar `npx tailwindcss init -p` si quieres regenerar configs, aunque ya incluí `tailwind.config.js` y `postcss.config.js`.
