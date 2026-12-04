# PRODE2026

Prode del Mundial 2026: cada participante carga sus pronósticos, la app los puntúa contra los resultados reales y arma la tabla de posiciones. Cubre la fase de grupos y las eliminatorias completas, incluido el partido por el tercer puesto.

**Demo:** [completar con la URL de Vercel]

![Captura de la tabla de posiciones](docs/captura-posiciones.png)
<!-- Sacá una captura de la app funcionando, guardala en docs/ y actualizá la ruta de arriba.
     Un README con imagen se lee muchísimo más que uno sin imagen. -->

## Qué hace

- **Pronósticos por partido** de la fase de grupos, con carga y edición por participante.
- **Tabla de posiciones** que se recalcula con cada resultado cargado.
- **Bracket de eliminatorias** desde octavos hasta la final, con el partido por el tercer puesto, y su propia tabla de puntos.
- **Sincronización automática de resultados**: un proceso trae los resultados reales y actualiza los puntajes, así no hay que cargarlos a mano.
- **Celebración del ganador** cuando se cierra el torneo.

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | React 18 + TypeScript + Vite |
| Estilos | Tailwind CSS + Radix UI + lucide-react |
| Base de datos y auth | Supabase (PostgreSQL) |
| Sincronización | Función serverless en `api/sync.js` + script `sync-results.mjs` |
| Deploy | Vercel |

## Estructura

| Carpeta | Qué contiene |
| --- | --- |
| `src/components/` | Las vistas: lista de partidos, tabla de posiciones, bracket de eliminatorias, tabla de eliminatorias y celebración del ganador |
| `src/hooks/` | `useProdeData`, que centraliza la lectura de datos desde Supabase |
| `src/lib/` | Cliente de Supabase y utilidades |
| `src/types/` | Tipos de TypeScript del dominio |
| `api/` | Endpoint serverless de sincronización de resultados |
| `sync-results.mjs` | El mismo proceso de sincronización, para correr a mano desde la consola |

## Cómo correrlo

Hace falta Node 18 o superior y un proyecto de Supabase.

```bash
git clone https://github.com/JuanReyna06/PRODE2026.git
cd PRODE2026
npm install
cp .env.example .env    # completar con los datos del proyecto de Supabase
npm run dev
```

La app queda en `http://localhost:5173`.

### Variables de entorno

| Variable | Para qué | Dónde se usa |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | URL del proyecto de Supabase | Frontend |
| `VITE_SUPABASE_ANON_KEY` | Clave pública (anon) de Supabase | Frontend |
| `SUPABASE_URL` | URL del proyecto de Supabase | Sincronización |
| `SUPABASE_SERVICE_KEY` | Clave de servicio de Supabase. **Nunca va en el frontend ni se commitea** | Sincronización |

### Sincronizar resultados a mano

```bash
node sync-results.mjs
```

## Scripts

```bash
npm run dev       # desarrollo
npm run build     # compila TypeScript y genera el build de producción
npm run preview   # sirve el build local
```

## Licencia

MIT. Ver [LICENSE](LICENSE).
