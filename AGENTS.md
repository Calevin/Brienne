<!-- BEGIN seb-harness:managed -->
<!-- BLOQUE GESTIONADO POR seb-harness. NO EDITAR: se actualiza en cada install.sh -->
# Gobernanza del Proyecto (`seb-harness`)

Este repositorio opera bajo **`seb-harness`** (SDD + Verificación Determinista).

## Fuentes de Verdad Base
1. **`docs/constitution.md`**: Ley suprema de arquitectura, stack, dominio y estilo (si no existe, ejecuta `seb-iniciador`).
2. **`MEMORY.md`**: Callejones sin salida, restricciones técnicas y decisiones históricas.

## Enrutamiento Operativo
- **Flujo SDD completo** (features, cambios de arquitectura, contratos públicos, nuevas dependencias o riesgo medio/alto): **lee `.agents/SEB-HARNESS.md` antes de actuar** y delega el control al binario `.seb/bin/seb` (`status`, `help`, `spec-next`, `plan-lock`, `verify`, `oneoff`).
- **Flujo Rápido (`FAST`)** (solo cambios menores de bajo riesgo, `<= 4` archivos y `<= 100` líneas por defecto, sin cambios de arquitectura/contratos/dependencias): **se inicia únicamente invocando el skill `seb-fast-task`** (`.agents/skills/seb-fast-task/SKILL.md`), que genera 2 artefactos acotados sellados y verificados con `.seb/bin/seb`.
<!-- END seb-harness:managed -->

## Instrucciones Propias del Proyecto

### Comandos Esenciales

Ejecutar siempre con `direnv exec .` para resolver el entorno NixOS (`flake.nix`):

```bash
direnv exec . pnpm -r build                         # Compilacion global del monorepo
direnv exec . pnpm --filter server test             # Tests unitarios backend (Vitest + cobertura)
direnv exec . pnpm --filter client lint             # Linter frontend (ESLint)
direnv exec . pnpm --filter client exec playwright test  # Tests E2E frontend (requiere dev server)
```

### Arquitectura (Vista Macro)

- **Stack:** TypeScript, Node.js 22 (NixOS `flake.nix`), `pnpm` workspaces, MongoDB 7 (`docker-compose.yml`).
- **Estructura raiz:** `shared/` (esquemas Zod y tipos), `server/` (API Express + Mongoose), `client/` (SPA React 19 + Vite + Tailwind v4).
- **Estilo arquitectonico:** Contratos unicos en `@brienne/shared`; backend en capas (`routes -> controllers -> services -> models`); frontend con separacion entre estado de servidor (TanStack Query) y estado de UI (Zustand).
- **Sistema visual:** Diseno neoplastico sin bordes redondeados ni sombras difusas (ver `DESIGN.md`).

### Documentacion (Progressive Disclosure)

- **No leas toda la documentacion por adelantado.**
- Consulta unicamente el archivo correspondiente a tu tarea actual segun este mapa:

| Cuándo leer | Ruta |
| :--- | :--- |
| Antes de disenar cambios, tocar arquitectura o agregar dependencias | `docs/constitution.md` |
| Ante errores de entorno o antes de proponer enfoques tecnicos | `MEMORY.md` |
| Al crear o modificar componentes visuales y estilos | `DESIGN.md` |
| Al implementar endpoints, servicios, validacion o errores en backend | `docs/backend/servicios-y-errores.md` |
| Al consumir APIs, gestionar estado o editar estilos en frontend | `docs/frontend/estado-y-api.md` |
| Al escribir o depurar tests unitarios (Vitest) o E2E (Playwright) | `docs/testing/estrategia-y-mocks.md` |
