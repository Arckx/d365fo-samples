# Data entity with staging: checklist

A staging entity is a data entity that writes into a staging table first, then copies to the target.
Use it when you must validate, transform or audit the rows before they reach the real table.

## Build order

1. **Staging table** — a plain table with the same fields as the target, plus:
   - `DefinitionGroup` (String)
   - `ExecutionId` (String)
   - `TransferStatus` (Enum: Pending, Passed, Failed)
   - `ErrorText` (String 1000)
2. **Target table** — the real table, with the real business logic.
3. **Data entity** — `IsPublic = Yes`, `Staging table = <your staging table>`.
4. **Entity fields** — map every field. Enable `IsStagingTable` on the entity.
5. **Mapping** — test with a file of 3 rows: one good, one with a bad date, one with a missing key.

## Traps

- **Key fields.** A wrong natural key creates duplicate rows instead of updating. Test the update path, not only insert.
- **Enums.** DMF sends the enum name, not the label. Keep enum values stable.
- **Numbers.** `real` loses precision on import. Use the same extended data type as the target.
- **Security.** Test with a non-admin role. A public entity is visible to every role that has it in a duty.
- **Batch size.** Large files time out. Set the task size, and test with a file bigger than one task.
- **Status column.** Always write the status back. Without it, you cannot re-run only the failed rows.

## Test checklist

- [ ] Insert new rows
- [ ] Update existing rows by key
- [ ] Bad row fails alone, good rows still pass
- [ ] Re-run the failed rows only
- [ ] Import runs as a batch task, not only in the browser
- [ ] Non-admin user can run the entity
