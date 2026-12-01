# Guia Tecnica: Servicios, Validacion y Errores en Backend

> **Alcance:** Convenciones de implementacion en `server/src/` que no valida ningun linter automatico.

## 1. Cuando Aplica

- Al crear o modificar rutas, controladores, servicios o modelos Mongoose en `server/src/`.

## 2. Reglas y Convenciones

- **Aislamiento de HTTP en servicios:** La capa `server/src/services/` no importa tipos de Express ni conoce codigos HTTP. Toda falla de negocio o validacion lanza `DomainError(message, code)` desde `server/src/services/errors.ts` (`VALIDATION`, `DUPLICATE_NAME`, `NOT_FOUND`).
- **Traduccion unica en controladores:** Solo los controladores en `server/src/controllers/` traducen `DomainError` a codigos HTTP (`400`, `404`, `409`, `500`) devolviendo siempre `{ error: string }`.
- **Validacion sin dependencia directa de Zod en `server`:** `server/package.json` no declara `zod`. Los servicios validan contra esquemas exportados por `@brienne/shared` mediante un contrato estructural minimo `safeParse` (`parseOrThrow`).
- **Mapeo canonico de salida:** Nunca devolver documentos crudos de Mongoose. Usar `.lean()` o `.toObject()` y transformar la respuesta con un mapper explicito que exponga `id: string` y excluya `_id`, `__v` y campos sombra internos (como `nameKey`).
- **Actualizaciones parciales e IDs:** Antes de consultar por ID en `update` o `remove`, verificar `mongoose.Types.ObjectId.isValid(id)`. En `PATCH`, normalizar unicamente las propiedades presentes (`'campo' in data`) y persistir con `{ $set: update }` y `{ new: true }`.
- **Colisiones de unicidad concurrentes:** Capturar errores `E11000` / `11000` de MongoDB usando `isDuplicateKeyError(error)` y mapearlos a `DomainError(..., 'DUPLICATE_NAME')`.
- **Autenticacion en rutas:** Registrar `router.use(requireAuth)` desde `server/src/middlewares/auth.ts` en cada modulo de `server/src/routes/`.

## 3. Patron de Referencia (Ejemplo Real)

Extracto de `server/src/controllers/category.controller.ts`:

```ts
const DOMAIN_HTTP_STATUS: Record<DomainErrorCode, number> = {
  VALIDATION: 400,
  DUPLICATE_NAME: 409,
  NOT_FOUND: 404,
};

function respondError(res: Response, error: unknown, fallbackMessage: string): void {
  if (error instanceof DomainError) {
    res.status(DOMAIN_HTTP_STATUS[error.code]).json({ error: error.message });
    return;
  }
  console.error(fallbackMessage, error);
  res.status(500).json({ error: fallbackMessage });
}
```

## 4. Errores Frecuentes a Evitar

- Evitar consultar Mongoose directamente desde `server/src/controllers/` -> delegar siempre en `server/src/services/`.
- Evitar devolver `doc` directamente en `res.json(doc)` -> pasar siempre por un mapper que convierta `_id` a `id` y oculte campos internos.
- Evitar agregar `zod` a `server/package.json` -> reutilizar los esquemas compilados desde `@brienne/shared`.
