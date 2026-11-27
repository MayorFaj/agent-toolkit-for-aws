# Metadata Filtering

For full docs: search AWS docs for `"S3 Vectors metadata filtering"`

## Index Modes

Every index has an index mode:

- **`ENHANCED`**: applies metadata filters before the vector search.
- **`CLASSIC`**: applies metadata filters during the vector search.

Read the mode before applying any limit below: `indexMode` in `aws s3vectors get-index`,
or `defaultIndexMode` in `aws s3vectors get-vector-bucket` for indexes not yet created.

- New indexes get the bucket's `defaultIndexMode`. Buckets created on or after
  September 30, 2026 default to `ENHANCED`; older buckets default to `CLASSIC`.
- `aws s3vectors put-vector-bucket-default-index-mode` changes the default for
  indexes created afterwards. It doesn't change existing indexes.
- `aws s3vectors update-index-mode` switches an existing index. Any index can be set
  to `ENHANCED`; only indexes in buckets created before September 30, 2026 can be set
  to `CLASSIC`.
- A single query can use `--query-mode ENHANCED` on a `CLASSIC` index. `--query-mode CLASSIC`
  isn't allowed on an `ENHANCED` index.

| Limit | `ENHANCED` | `CLASSIC` |
|-------|------------|-----------|
| Filterable metadata per vector | 40 KB | 2 KB |
| Total metadata per vector (filterable + non-filterable) | 100 KB | 40 KB |
| Single non-filterable metadata field | 100 KB | 40 KB |
| Filter constraints per query | 100 | Not documented |

Limits that apply to both modes:

- Filterable string value: 2 KB per value, including each element of a string list
- Metadata keys per vector: 50
- Non-filterable metadata keys per index: 10
- Metadata key name: 63 characters

Limits change; search AWS docs for `"S3 Vectors limitations and restrictions"` for current values.

## Filterable vs Non-filterable

- **Filterable** (default): All metadata is filterable unless explicitly declared otherwise.
  Can be used in query `--filter` expressions. Size limit depends on the index mode (see above).
- **Non-filterable**: Declared at index creation via `--metadata-configuration`. Search AWS docs for `"S3 Vectors non-filterable metadata"` for JSON syntax.
  Cannot be used in filters but can store larger data. Ideal for text
  chunks, descriptions, raw content. Immutable — cannot change after index
  creation, and cannot later be made filterable.

## Filter Operators

| Operator | Input types | Description |
|----------|------------|-------------|
| `$eq` | string, number, boolean | Exact match (default when no operator specified) |
| `$ne` | string, number, boolean | Not equal |
| `$gt` | number | Greater than |
| `$gte` | number | Greater than or equal |
| `$lt` | number | Less than |
| `$lte` | number | Less than or equal |
| `$in` | array of primitives | Match any value in array |
| `$nin` | array of primitives | Match none of the values |
| `$exists` | boolean | Check if field exists |
| `$startsWith` | string | Prefix match. `ENHANCED` only; on a `CLASSIC` index, query with `--query-mode ENHANCED` |
| `$and` | array of filters | Logical AND |
| `$or` | array of filters | Logical OR |

## Filter Examples

Simple equality (implicit `$eq`):

```json
{"genre": "documentary"}
```

Numeric range:

```json
{"year": {"$gte": 2020, "$lte": 2024}}
```

Array match:

```json
{"category": {"$in": ["science", "technology"]}}
```

Compound filter:

```json
{"$and": [{"genre": {"$eq": "drama"}}, {"year": {"$gte": 2020}}]}
```

Existence check:

```json
{"genre": {"$exists": true}}
```

## Key Rules

- `$eq` is implicit — `{"genre": "drama"}` equals `{"genre": {"$eq": "drama"}}`
- `$eq` on array metadata matches if input matches ANY element in the array
- All returned results satisfy the filter. On a `CLASSIC` index, filters are applied during the search, so fewer than top-K may be returned when few vectors match. On an `ENHANCED` index, filters are applied before the search.
- Query with filter requires both `s3vectors:QueryVectors` AND `s3vectors:GetVectors`
