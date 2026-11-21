[English](Change-Feed-and-Time-Travel) · **Español**

# Change feed y viaje en el tiempo

Las dos funciones leen estados pasados de la base, y las dos dependen de una sola opción:

```csharp
await using var db = await TekiumDb.OpenAsync(new DbOptions
{
    Path = "app.tkdb",
    ChangeRetention = 1000,      // cuántos commits pasados siguen legibles; 0 (por defecto) apaga las dos
});
```

Como una página confirmada nunca se modifica, un estado pasado es sólo una raíz vieja cuyas páginas todavía no se reutilizaron. `ChangeRetention` le dice al motor cuántos commits pasados conservar así, también tras cerrar y reabrir. El costo es espacio: el archivo es más grande, en proporción al horizonte, y se queda de ese tamaño.

## Change feed

Lo que cada commit le hizo a las filas de una tabla, leído **después** del commit y fuera del escritor. Reemplaza a los triggers para auditoría, invalidar cachés o alimentar una replicación propia.

```csharp
await foreach (var change in db.WatchAsync<Order>(lastSeen, ct))
{
    // change.Kind: Insert | Update | Delete
    // change.Before, change.After, change.TransactionId
    await HandleAsync(change);
    lastSeen = change.TransactionId;           // guardar al terminar cada transacción para reanudar
}
```

| Qué | Cómo |
| --- | --- |
| Qué informa | Un cambio por fila y commit, con la fila antes y después: el efecto neto de la transacción, no cada paso. En orden de commit y, dentro de un commit, de clave |
| Desde dónde | Desde el id de la última transacción vista. `0` es la creación de la base; `db.LastTransactionId` es "desde ahora". Vale también tras cerrar y reabrir |
| Cuándo termina | Al cancelar. Cuando alcanza al escritor, espera el siguiente commit |
| Lo que cuesta | Los commits conservados no liberan sus páginas. El escritor nunca espera al consumidor |
| Si el consumidor se atrasa | Pasados `ChangeRetention` commits recibe `TkChangeFeedException` en vez de saltarse cambios: debe volver a leer la tabla y seguir desde ahí |

**Cómo funciona.** No hay un registro aparte. Cada commit anota en su catálogo dónde estaba el estado anterior, y el feed compara el árbol de la tabla antes y después de cada commit, saltándose cada página que los dos comparten (una página compartida dice lo mismo en los dos, porque nunca se reescribe). Así, leer un commit cuesta en proporción a lo que cambió, no al tamaño de la tabla.

[Mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-6.7.md).

### Patrones

- **Consumidor durable:** se guarda `lastSeen` (en la misma base, en su propia tabla, dentro de la transacción que aplica el efecto) para que un reinicio reanude exactamente donde se detuvo.
- **Invalidar cachés:** se parte de `db.LastTransactionId` al arrancar y se desaloja en cada cambio.
- **Registro de auditoría:** se escriben `Before`/`After` en otro almacén; el feed da efectos netos, así que una fila insertada y borrada en la misma transacción no produce nada.

## Viaje en el tiempo

Leer la base como estaba cuando confirmó una transacción pasada, hasta donde alcance `ChangeRetention`:

```csharp
await using var past = await db.AsOfAsync(transactionId);
var before = await orders.GetAsync(past, id);                // la fila como estaba entonces
await foreach (var order in orders.QueryAsync(past, filter)) // consultas e índices, también
    Compare(order);
```

- `past` es un `TkReadTransaction` común: todo lo que lee lo acepta, índices incluidos.
- Los números de transacción los dan `TkWriteTransaction.TransactionId`, `db.LastTransactionId` y los cambios del change feed. `AsOfAsync` busca el último commit en o antes del id pedido.
- Más atrás del horizonte, `TkStateUnavailableException`.
- Mientras `past` viva, su estado se retiene por separado: el escritor puede recortar el historial sin llevarse sus páginas. Al cerrarlo, su espacio vuelve a usarse.

[Mediciones](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-10.6.md).

> [!NOTE]
> `tkdb compact`, `tkdb repair` y sus APIs no copian el historial: un archivo compactado empieza sin pasado.
