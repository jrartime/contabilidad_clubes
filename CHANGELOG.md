# Historial de cambios

## 2026-10-27

### Contabilidad — justificación de subvenciones (apartado 6)

- Añadido el informe del apartado 6 del modelo de justificación (Anexo III) desde un panel único en Contabilidad.
- Justificación A: 6.1 relación de justificantes y 6.2 relación de nóminas, con nóminas agrupadas por fecha.
- Justificación B: 6.3 declaración responsable de cofinanciación, clasificada por Categoría B y con entidad financiadora.
- Añadido el checklist de documentación a acompañar.
- Añadida exportación a CSV, PDF y copia como imagen.

## 2026-09-08

### Infraestructura

- Añadido el workflow `supabase-keep-alive` para evitar que Supabase pause el proyecto por inactividad.

## 2026-08-10

### Junta directiva y subvenciones

- Añadidos los datos legales del club (número de registro, fecha de constitución) y la gestión de junta directiva con periodos de mandato.
- Añadido el checklist de justificación de subvenciones con documentos adjuntos.
- Añadidos los periodos de justificación por programa dentro de una subvención.
- La ejecución de subvenciones en Banco y Nóminas ahora se puede filtrar por periodo.
- Añadido el presupuesto general anual consolidado.
- Permitida la reapertura de presupuestos cerrados (antes eran inmutables).

## 2026-08-08

### Presupuestos

- Cerrado el modulo de Presupuestos: partidas, ejecución y cierre.
- Al cerrar un presupuesto se actualiza la subvención del programa correspondiente.
- Eliminadas las pantallas antiguas de Personal y Programas, sustituidas por el flujo de Presupuestos/Configuración.
- Añadido el IBAN del presidente/representante en los datos de clubes.
- Eliminadas conciliaciones de pagos anómalas detectadas en datos existentes.

### Repositorio

- Excluidas del repositorio las bases de convocatorias de subvenciones (`docs/convocatorias/`): se guardan localmente como referencia, no como código versionado.

## 2026-08-07

### Conceptos y presupuestos

- Añadido el campo de subvencionabilidad a conceptos (subvencionable / no subvencionable / condicionada).
- Añadida validación en alta, edición y asignación masiva de Contabilidad para exigir importe imputado 0,00 € en gastos no subvencionables.
- Añadido el nuevo módulo Presupuestos (cabecera + programas con snapshot histórico).

## 2026-07-29

### Banco

- Añadido un buscador global sobre todos los campos mostrados.
- La búsqueda ignora mayúsculas y acentos y admite varios términos.
- Generalizada la asignación masiva mediante selección de campo y nuevo valor.
- Añadida selección individual y selección de todas las filas visibles desde la cabecera.
- Añadida duplicación desde el panel de edición.
- El original se guarda antes de crear la copia.
- Los movimientos duplicados quedan enlazados mediante referencias cruzadas en `referencia_1`.
- Añadida una etiqueta visual bajo la fecha con el identificador relacionado en su ayuda emergente.
- Añadido el resumen de ejecución cuando se filtra por un programa.

### Nóminas

- Añadidos totales al resumen mensual filtrado.
- Añadido orden independiente por todas las cabeceras del resumen mensual.
- Añadido el resumen de ejecución cuando se filtra por un programa.

### Contabilidad

- La vista predeterminada del listado pasa a ser de lectura.
- Añadido un botón para activar o desactivar la edición tipo Excel.
- Conservadas las acciones de edición desde el listado.
- Movida la duplicación al panel lateral, junto a Guardar y Salir.
- Sustituida la selección convencional de documentos por una zona de arrastrar y soltar.

### Componentes compartidos

- `SubsidyExecutionSummary`: presentación común del estado de una subvención.
- `FileDropUpload`: carga múltiple mediante arrastrar y soltar o selección por clic.
- `getSubsidyExecutionTotals`: cálculo común de ingresos y ejecución por programa.

### Verificación

- ESLint sin errores.
- Compilación de producción y comprobación TypeScript correctas.
