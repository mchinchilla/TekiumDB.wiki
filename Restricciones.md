[English](Constraints) · **Español**

# Restricciones

TekiumDB no tiene triggers. Lo que se suele hacer con triggers lo cubren las restricciones declarativas, los [índices sobre expresiones](Indices-y-consultas#índices-secundarios) y el [change feed](Change-feed-y-viaje-en-el-tiempo).

Las restricciones se declaran con atributos y el motor las comprueba en cada escritura. Una violación lanza `TkConstraintException`, que nombra la restricción, la tabla y la fila, y **aborta la transacción**: ya sólo puede deshacerse.

```csharp
[TkTable("customers")]
public sealed partial class Customer
{
    [TkKey] public Guid Id { get; set; }

    [TkIndex(Unique = true)] public string Email { get; set; } = "";     // UNIQUE
}

[TkTable("invoices")]
public sealed partial class Invoice
{
    [TkKey] public long Id { get; set; }

    [TkForeignKey(typeof(Customer))] public Guid Customer { get; set; }  // FOREIGN KEY

    public decimal Total { get; set; }

    [TkCheck] public bool TotalIsNotNegative => Total >= 0;              // CHECK
}

try
{
    await invoices.InsertAsync(tx, new Invoice { Id = 1, Customer = unknown, Total = 10 });
}
catch (TkConstraintException violation)
{
    // violation.Constraint == "fk_Customer", violation.Table == "invoices", violation.Key == "1"
}
```

| Restricción | Cómo |
| --- | --- |
| `CHECK` | `[TkCheck]` sobre una propiedad `bool` calculada a partir de las columnas de la fila (si no, `TK0015`). Debe ser determinista. `Name` cambia el nombre por defecto |
| `UNIQUE` | `Unique = true` en un `[TkIndex]` (o un `[TkJsonIndex]`), de una o varias columnas, también parcial. Las filas sin valor en alguna de sus columnas quedan exentas. El planificador sabe que una búsqueda con todas sus columnas fijadas da a lo sumo una fila (`UniqueLookup`) |
| `FOREIGN KEY` | `[TkForeignKey(typeof(Otra))]` sobre una columna del tipo de la clave de la otra tabla (si no, `TK0016`). La fila referida debe existir (o la columna no tener valor), y no puede borrarse mientras algo se refiera a ella. Trae su propio índice |

## Cuándo se comprueban

- **Antes de tocar nada**, en cada operación: `CHECK`, después `FOREIGN KEY`, después `UNIQUE`, sobre la fila que se va a escribir; y, antes de borrar, que ninguna fila se refiera a ella.
- **No al confirmar.** Dos filas que se refieren una a otra se insertan con la referencia vacía y se completan después.
- **Añadir una restricción después** no es problema: la primera escritura con el tipo que la declara (o [`EnsureAsync`](Tablas-y-transacciones#preparar-una-tabla-ensureasync)) la comprueba contra las filas que ya hay, y si alguna no cumple, la rechaza nombrándola.

## Sin cascadas

No hay `ON DELETE CASCADE` ni `SET NULL`, ni en la API tipada, ni en SQL, ni en la base detrás de EF Core. Una clave foránea sólo impide. Los dependientes se borran primero, en la misma transacción.

## Restricciones desde SQL

`REFERENCES` y `FOREIGN KEY … REFERENCES` en SQL escriben exactamente la misma restricción, con los mismos bytes, que `[TkForeignKey]`; ver [SQL y ADO.NET](SQL-y-ADO.NET#claves-foráneas). Una tabla con restricciones `CHECK` es de sólo lectura para SQL, que no puede evaluar C#.
