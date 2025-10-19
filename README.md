# Vision3D (ligero, sin modelos)

Este paquete incluye el proyecto React/Vite sin archivos .glb para que sea liviano.
Los **manifiestos ya están listos** con 3 modelos predefinidos:

- `/src/assets/models/cocacola.glb`  → "Coca-Cola Bottle"
- `/src/assets/models/soccerball.glb` → "Soccer Ball"
- `/src/assets/models/perfume-botlle.glb` → "Perfume Bottle"

Para completar:
1. Copia tus `.glb` en **ambas** carpetas:
   - `src/assets/models/`  (para el *feed* compilado)
   - `public/user-models/` (para exposición directa desde el servidor)
2. Deja los nombres exactamente como arriba.
3. Instala y ejecuta:
   ```bash
   npm i
   npm run dev
   ```
