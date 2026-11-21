**English** · [Español](Busqueda-vectorial)

# Vector Search

Package: `Tekium.Embedded.Vectors`. A vector index stores vectors under a key and finds the closest ones to a query with an **HNSW** graph. The graph lives in the same file and changes in the same transaction as the rows.

```csharp
using Tekium.Embedded.Vectors;

var embeddings = db.VectorIndex<Guid>("doc_embeddings", new VectorIndexOptions { Dimensions = 384 });

await using (var tx = await db.BeginWriteAsync())
{
    await docs.InsertAsync(tx, doc);
    await embeddings.UpsertAsync(tx, doc.Id, vector);     // the row and its vector, or neither
    await tx.CommitAsync();
}

var hits = await embeddings.SearchAsync(queryVector, topK: 10, efSearch: 64);
foreach (var hit in hits)                                   // from closest to farthest
    Show(await docs.GetAsync(hit.Key), hit.Distance);
```

The index is not tied to a table: whoever writes the row also writes its vector, in the same transaction.

## Options

| What | How |
| --- | --- |
| Keys | `Guid`, `int`, `long` or `string`: usually the key of the row the vector belongs to |
| `Dimensions` | Required. The number of components of every vector |
| `Metric` | `VectorMetric.Cosine` (the default; normalizes on store), `Euclidean`, `InnerProduct` |
| `M` | Neighbours a vector keeps in the upper layers (16 by default); twice as many in the lowest |
| `EfConstruction` | Candidates weighed when a vector is linked into the graph (200 by default): higher gives a better graph, built more slowly. The only option that can change once the index holds vectors |
| `Quantize` | Stores each component of the graph in one byte instead of four; the original vectors are kept apart and the final candidates are re-ranked with them, so the distance returned is exact |
| `QuantizationMin`, `QuantizationMax` | The range a quantized graph tells apart (−1 to 1 by default); values outside count as the bound |
| `efSearch` (per query) | How many candidates each search considers: higher finds more of the true neighbours and takes longer |

Everything but `EfConstruction` is fixed once the index holds vectors. Other methods: `RemoveAsync`, `DropAsync`, `CountAsync`, and `SearchAsync` overloads that take a transaction (to search a snapshot, or a write transaction's own vectors).

## Behaviour

| | |
| --- | --- |
| Transactions | What a transaction writes it finds itself before committing, and nobody else until after. A reader keeps seeing the graph of its snapshot |
| Deleting | `RemoveAsync` stops returning the vector, but its node stays in the graph (marked, still traversed) until `DropAsync`, which removes the whole index and frees its pages |
| Encryption | The graph is pages like any others: encrypted if the database is |
| Crashes | The graph is four B+Trees of the same file, so it inherits the atomic commit: after a crash it is as the last commit left it |
| SQL | Not available from SQL |
| Repair | `tkdb repair` leaves out a vector index with any damage; rebuild it from your rows |

## Recall and latency

Over one million vectors of 128 dimensions clustered the way embeddings are, with the default parameters ([measurements](https://github.com/mchinchilla/TekiumDB/blob/main/docs/benchmarks/fase-9.md)):

| `efSearch` | Recall@10 against brute force | Mean latency |
| ---: | ---: | ---: |
| 16 | 0.79 | 0.39 ms |
| 64 (default) | 0.98 | 0.75 ms |
| 256 | 0.999 | 1.19 ms |

Recall depends on the data: with vectors that have no structure at all it is much lower, and `efSearch` and `M` have to be raised. Building the index runs at about a thousand vectors per second.

## Tuning

1. Start with the defaults and measure recall against brute force on a sample of your own data.
2. If recall is short, raise `efSearch` first — it costs nothing to change and applies per query.
3. If that is not enough, create the index again with a higher `M` (a larger, slower-to-build graph).
4. If memory is the limit, `Quantize = true`.

Distances use `System.Numerics.Tensors.TensorPrimitives` (SIMD), the one run-time dependency of this package.
