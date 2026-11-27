# Patterns for S3 Vectors at Scale

For current limits: search AWS docs for `"S3 Vectors limitations and restrictions"`

## When to Use S3 Vectors

Use S3 Vectors for large, long-term vector data that doesn't require the
high-throughput performance of in-memory vector databases. S3 Vectors provides a
cost-optimized data foundation with query performance optimized for long-term
storage and infrequent access of data. You also benefit from a storage
architecture with strong consistency guarantees, ensuring subsequent queries
always include your most recently added data.

S3 Vectors delivers subsecond latency for infrequent queries and as low as 100ms
for more frequent queries.

## Multi-Tenant Patterns

**Per-tenant index** (recommended for isolation):

- Each tenant gets their own index within a shared vector bucket
- Queries naturally scoped to one tenant
- Easy to delete a tenant's data (delete the index)
- Use when: tenants need strict isolation, different schemas, or independent scaling

**Single index with metadata filtering** (simpler):

- All tenants share one index, filter by `tenant_id` metadata
- Simpler to manage, single query endpoint
- Use when: tenants have identical schemas and moderate scale
- Risk: noisy neighbor if one tenant dominates the index

## Batch Ingestion Pattern

For large-scale ingestion (millions of vectors):

1. Batch vectors into groups of up to 500 per PutVectors call
2. Use parallel workers with backoff on `ServiceUnavailableException`
3. For sustained throughput beyond per-index limits, shard across multiple indexes
4. Search AWS docs for `"S3 Vectors limitations and restrictions"` for current per-call and per-second limits

## SSE-KMS Encryption

To create a vector bucket with SSE-KMS:

```bash
aws s3vectors create-vector-bucket \
  --vector-bucket-name <BUCKET_NAME> \
  --encryption-configuration '{"sseType":"aws:kms","kmsKeyArn":"arn:aws:kms:<REGION>:<ACCOUNT>:key/<KEY_ID>"}'
```

You MUST use the full KMS key ARN (not alias or key ID). Encryption cannot be changed after bucket or index creation.

The KMS key policy MUST include two grants:

- **S3 Vectors service principal** `indexing.s3vectors.amazonaws.com`: `kms:Decrypt` only, so the
  service can maintain the index in the background. You MUST scope it with `aws:SourceArn` and
  `aws:SourceAccount` to prevent confused-deputy access. You MUST NOT grant it `kms:GenerateDataKey`.
- **Application IAM principals**: `kms:Decrypt` for PutVectors, GetVectors, QueryVectors,
  DeleteVectors and ListVectors, and `kms:GenerateDataKey` to create the vector bucket, restricted
  with `kms:ViaService`.

Key policy statements (from the AWS docs example; replace `<REGION>`, `<ACCOUNT>` and the principal ARNs):

```json
[
  {
    "Sid": "AllowS3VectorsServicePrincipal",
    "Effect": "Allow",
    "Principal": { "Service": "indexing.s3vectors.amazonaws.com" },
    "Action": "kms:Decrypt",
    "Resource": "*",
    "Condition": {
      "ArnLike": { "aws:SourceArn": "arn:aws:s3vectors:<REGION>:<ACCOUNT>:bucket/*" },
      "StringEquals": { "aws:SourceAccount": "<ACCOUNT>" },
      "ForAnyValue:StringEquals": { "kms:EncryptionContextKeys": ["aws:s3vectors:arn", "aws:s3vectors:resource-id"] }
    }
  },
  {
    "Sid": "AllowApplicationAccess",
    "Effect": "Allow",
    "Principal": { "AWS": ["arn:aws:iam::<ACCOUNT>:role/<APPLICATION_ROLE>"] },
    "Action": ["kms:Decrypt", "kms:GenerateDataKey"],
    "Resource": "*",
    "Condition": {
      "StringEquals": { "kms:ViaService": "s3vectors.<REGION>.amazonaws.com" },
      "ForAnyValue:StringEquals": { "kms:EncryptionContextKeys": ["aws:s3vectors:arn", "aws:s3vectors:resource-id"] }
    }
  }
]
```

Add these to the key's existing policy; do not replace the policy, or the key administrators lose access.
To scope the service principal to one bucket, use `bucket/<BUCKET_NAME>/*`. You MUST keep the
trailing `/*`: the service calls KMS with the index ARN as the source, so the bare bucket ARN
never matches and `CreateIndex` fails with "Insufficient access to perform asynchronous indexing". For the current policy
example, search AWS docs for `"S3 Vectors data encryption KMS"`.

## Migration Pattern

When migrating from another vector DB (pgVector, AOSS, etc.):

1. Create vector bucket and index matching source dimensions + distance metric
2. Export vectors from source (with metadata)
3. Batch PutVectors into S3 Vectors
4. Verify with QueryVectors using known test vectors
5. S3 Vectors only supports `cosine` and `euclidean` — if source used dotProduct,
   use `cosine` on normalized vectors as equivalent
