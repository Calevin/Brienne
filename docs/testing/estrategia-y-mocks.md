# Guia Tecnica: Estrategia de Testing y Mocks (Vitest y Playwright)

> **Alcance:** Convenciones de pruebas unitarias en `server/` y pruebas E2E en `client/tests/`.

## 1. Cuando Aplica

- Al crear, modificar o depurar tests en `server/src/**/*.spec.ts`, `server/src/**/*.test.ts` o `client/tests/*.spec.ts`.

## 2. Reglas y Convenciones

- **Backend unitario con Vitest (`server/vitest.config.mts`):**
  - Los tests se ubican junto al servicio (`src/services/*.spec.ts`) y corren con `direnv exec . pnpm --filter server test`.
  - La cobertura exige minimo **75%** en `statements`, `branches`, `functions` y `lines` sobre `src/services/**`.
  - Aislar MongoDB mockeando modelos con `vi.mock('../models/<Model>', ...)` y limpiar mocks en `beforeEach(() => vi.clearAllMocks())`.
  - Los metodos encadenados con `.lean()` deben mockearse devolviendo `{ lean: vi.fn().mockResolvedValue(...) }`, y los documentos de `.create()` deben incluir `toObject()`.
- **Frontend E2E con Playwright (`client/playwright.config.ts`):**
  - El paquete `client` no tiene runner de tests unitarios; toda verificacion de UI es E2E en `client/tests/*.spec.ts` contra `http://localhost:5173`.
  - Interceptar todas las peticiones `*/**/api/*` con `page.route()` usando estado mutable en memoria dentro de cada test, sin depender del backend ni de MongoDB.
  - En cada handler de `page.route()`, invocar `await route.fallback()` para los metodos HTTP no manejados.
  - Mantener el reporter HTML con `{ open: 'never' }` para evitar bloqueos en ejecuciones automatizadas.

## 3. Patron de Referencia (Ejemplo Real)

Extracto de `server/src/services/category.service.spec.ts`:

```ts
vi.mock('../models/Category', () => ({
  CategoryModel: {
    find: vi.fn(),
    findOne: vi.fn(),
    create: vi.fn(),
    findByIdAndUpdate: vi.fn(),
  },
}));

// Ejemplo de mock para consulta encadenada con .lean()
(CategoryModel.find as ReturnType<typeof vi.fn>).mockReturnValue({
  lean: vi.fn().mockResolvedValue([]),
});
```

## 4. Errores Frecuentes a Evitar

- Evitar levantar MongoDB real en tests de `server/` -> mockear siempre los modelos Mongoose.
- Evitar registrar mocks de `page.route()` sin `route.fallback()` -> bloquea peticiones de otros metodos sobre la misma URL.
- Evitar ejecutar `pnpm` o `playwright` sin `direnv exec .` -> falla la resolucion de binarios y navegadores provistos por `flake.nix`.
