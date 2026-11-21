[English](Home) · **Español**

# TekiumDB

**Base de datos embebida para .NET: un solo archivo, cifrada, asíncrona de punta a punta y sin binarios nativos.**

TekiumDB guarda todo en un único archivo `.tkdb` y es código 100 % administrado. Su motor es un B+Tree copy-on-write con MVCC: los lectores nunca bloquean ni esperan, y el commit es atómico sin WAL ni journal. Encima hay tablas tipadas sin reflexión, índices secundarios, restricciones, SQL con proveedor ADO.NET, LINQ, un proveedor de Entity Framework Core, búsqueda vectorial, documentos JSON, change feed, viaje en el tiempo, backup en caliente y herramientas para inspeccionar y reparar archivos.

> [!NOTE]
> **Pre-alpha.** Los paquetes están en [nuget.org](https://www.nuget.org/packages/TekiumDB) como `0.1.x`, y el formato de archivo todavía puede cambiar entre versiones. Verificado en macOS y Linux (arm64); Windows no se ha verificado.

## Por dónde empezar

| Para… | Leer |
| --- | --- |
| Probarla en cinco minutos | [Primeros pasos](Primeros-pasos) |
| Modelar los datos con clases de C# | [Tablas y transacciones](Tablas-y-transacciones) |
| Hacer rápidas las consultas | [Índices y consultas](Indices-y-consultas) |
| Usar SQL, Dapper o EF Core | [SQL y ADO.NET](SQL-y-ADO.NET) · [Entity Framework Core](Entity-Framework-Core-es) |
| Conocer cada opción y cada error | [Referencia](Referencia) |
| Decidir si sirve para un proyecto | [Límites y preguntas frecuentes](Limites-y-preguntas-frecuentes) · [Rendimiento](Rendimiento) |
| Entender cómo funciona por dentro | [Arquitectura](Arquitectura) · [Formato de archivo](Formato-de-archivo) |
| Contribuir | [Contribuir](Contribuir) |

## Guía de uso

- [Primeros pasos](Primeros-pasos) — paquetes, la primera base, las reglas de la API
- [Tablas y transacciones](Tablas-y-transacciones) — tablas tipadas, tipos de columna, evolución del esquema, lectores y el escritor
- [Índices y consultas](Indices-y-consultas) — índices secundarios, parciales, únicos y sobre expresiones, zone maps, claves UUID v7, `EXPLAIN`
- [LINQ](LINQ-es) — predicados de C# traducidos a los filtros del motor
- [SQL y ADO.NET](SQL-y-ADO.NET) — el subconjunto de SQL, Dapper, cambios de esquema, vistas, `EXPLAIN`
- [Entity Framework Core](Entity-Framework-Core-es) — el proveedor de EF Core, sólo asíncrono, y sus migraciones
- [Rutinas y procedimientos almacenados](Rutinas-y-procedimientos-almacenados) — funciones de C# llamadas desde SQL, y PL/Tk
- [Documentos JSON](Documentos-JSON) — columnas `json` y `jsonb`, rutas, índices sobre una ruta
- [Restricciones](Restricciones) — `CHECK`, `UNIQUE`, `FOREIGN KEY`
- [Change feed y viaje en el tiempo](Change-feed-y-viaje-en-el-tiempo) — lo que cambió cada commit, y leer el pasado
- [Carga masiva](Carga-masiva) — importar millones de filas con memoria acotada
- [Búsqueda vectorial](Busqueda-vectorial) — HNSW en el mismo archivo y en la misma transacción
- [Cifrado y seguridad](Cifrado-y-seguridad) — AES-256-GCM por página, Argon2id, lo que queda sin cifrar
- [Operación](Operacion) — backup, verificación, métricas, caché, compresión, crecimiento del archivo
- [Adaptadores para ASP.NET Core](Adaptadores-ASP.NET-Core) — caché distribuida, claves de Data Protection, health checks
- [CLI tkdb](CLI-tkdb) — inspeccionar, comprobar, compactar, reparar, cambiar la contraseña

## Referencia

- [Referencia](Referencia) — `DbOptions`, cadena de conexión, excepciones, diagnósticos del compilador, tipos de columna
- [Rendimiento](Rendimiento) — mediciones contra SQLite
- [Límites y preguntas frecuentes](Limites-y-preguntas-frecuentes)

## Por dentro y cómo contribuir

- [Arquitectura](Arquitectura) — las capas, copy-on-write, MVCC y el commit
- [Formato de archivo](Formato-de-archivo) — cabecera, páginas, catálogo, filas y claves
- [Contribuir](Contribuir) — cómo se construye el proyecto, las reglas de las pruebas, las fases

## Licencia

[MIT](https://github.com/mchinchilla/TekiumDB/blob/main/LICENSE). Copyright (c) 2026 Tekium.
