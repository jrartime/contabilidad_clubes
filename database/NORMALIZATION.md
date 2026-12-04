# Normalizacion de esquema Supabase

Objetivo: llevar el esquema a convenciones PostgreSQL/Supabase sin romper la app ni perder datos.

## Convencion objetivo

- Tablas y columnas en `lower_snake_case`.
- Cada tabla de negocio que pertenece a un club debe tener `club_id`.
- Las claves foraneas deben existir como constraints reales, no solo como columnas numericas.
- Indices en columnas usadas para filtros frecuentes: `club_id`, fechas, claves foraneas.
- RLS activado en tablas con datos de usuario/club.
- Migraciones pequenas, una por dominio funcional.

## Orden seguro

1. Inventariar el esquema con `2026-06-03_schema_inventory.sql`.
2. Corregir pertenencia por club en tablas de negocio.
3. Anadir claves foraneas e indices faltantes.
4. Crear vistas de compatibilidad si se decide renombrar columnas usadas por la app.
5. Cambiar el codigo por modulo.
6. Solo al final retirar columnas/vistas antiguas.

## Estado aplicado

- `personal.club_id` creado con `2026-06-03_normalize_personal_club_id.sql`.
- La app vuelve a filtrar `personal` por club activo.
- RLS de documentos, personal y tablas de negocio normalizado hacia `authenticated`.
- FKs de `documentos` hacia `clubes`, `contabilidad`, `personal` y `programas`.
- FK de `documentos.nomina_id` hacia `contabilidad(id_contabilidad)` aplicada.
- Inventario de columnas `_id` sin FK queda limpio para tablas base no staging.
- `programas`, `conceptos` y `entidades` tienen `club_id` y pertenencia/permisos unificados mediante `can_access_club` / `can_edit_club` (`20260807130000_unificar_pertenencia_y_permisos_rls.sql`). `categorias` se mantiene global a propósito (catálogo compartido entre clubes).
- Generación de tipos Supabase integrada en el flujo habitual: `database.types.ts` se regenera en casi cada feature (ver commits `f6c6f1c`, `2f16a92`, `4c429a8`).

## Pendientes probables

- `contabilidad_documentos` sigue existiendo en el esquema (con sus propias políticas RLS en `20260807130000_unificar_pertenencia_y_permisos_rls.sql`) pero el código de la app ya no la referencia: valorar si se puede retirar la tabla o si aún guarda datos históricos que haya que conservar/migrar.
- Revisar si quedan políticas redundantes tras `20260807130000_unificar_pertenencia_y_permisos_rls.sql`; esa migración ya consolidó la mayoría, pero no se ha hecho una auditoría posterior.
- Usar `2026-06-03_fk_candidates.sql` para preparar la siguiente migración de foreign keys: sigue sin aplicarse, no hay migraciones de FKs posteriores a 2026-06-03.
