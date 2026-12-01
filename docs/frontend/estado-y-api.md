# Guia Tecnica: Estado, Consumo de API y Estilos en Frontend

> **Alcance:** Convenciones de arquitectura y estilos en `client/src/` que no cubre ESLint.

## 1. Cuando Aplica

- Al crear o modificar clientes HTTP en `client/src/api/`, hooks en `client/src/hooks/`, estado en `client/src/store/`, componentes en `client/src/components/` o estilos en `client/src/index.css`.

## 2. Reglas y Convenciones

- **Clientes HTTP con `fetch` nativo y proxy de Vite:** Usar rutas relativas (`/api/...`) en `client/src/api/`. `client/vite.config.ts` redirige `/api` hacia `http://localhost:3000`; nunca hardcodear host ni puerto.
- **Propagacion de errores canonicos:** En respuestas `!response.ok`, parsear `{ error }` del JSON con un helper (`readError`) y lanzar `new Error(message)` para mostrar en la UI el mensaje exacto del backend.
- **Estado de servidor en TanStack Query:** Cada recurso define un objeto de claves (`*_KEYS`) en `client/src/hooks/use*.ts`. Las mutaciones invalidan sus claves en `onSuccess` via `queryClient.invalidateQueries`.
- **Estado de UI en Zustand:** `client/src/store/uiStore.ts` almacena solo estado efimero de interfaz (apertura de modales, IDs seleccionados, fecha activa del calendario). Los borradores de formularios viven en estado local del componente modal para descartarse al cerrar.
- **Importaciones compartidas:** Importar tipos y esquemas desde `@brienne/shared` (resuelto a `../shared/src` por alias en `client/vite.config.ts`).
- **Tailwind CSS v4 por `@theme`:** Los tokens de color, tipografia, radios en `0px` y utilidades (`.border-neo`, `.border-neo-thick`, `.shadow-neo`) se declaran en `client/src/index.css`. No introducir configuraciones legacy de Tailwind v3.

## 3. Patron de Referencia (Ejemplo Real)

Extracto de `client/src/hooks/useTasks.ts`:

```ts
export const TASK_KEYS = {
  all: ['tasks'] as const,
};

export const useCreateTaskMutation = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (newTask: CreateTaskDTO) => createTask(newTask),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: TASK_KEYS.all });
    },
  });
};
```

## 4. Errores Frecuentes a Evitar

- Evitar copiar listas del backend dentro de `useUIStore` -> consumir siempre los hooks de TanStack Query.
- Evitar llamadas sincronas a `setState` dentro de `useEffect` -> viola `react-hooks/set-state-in-effect` en ESLint v9.
- Evitar clases `rounded-*` o bordes de `1px` -> usar las utilidades `.border-neo` / `.border-neo-thick` y las reglas de `DESIGN.md`.
