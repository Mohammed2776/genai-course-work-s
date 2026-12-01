# Session 26 - my migration results

Target: Docker Qdrant (http://localhost:6333)

## Same results? (YOUR overlap_at_k, top 3)

| question | overlap |
|---|---|
| how long do refunds take | 1.00 |
| my parcel arrived broken | 1.00 |
| can I pay cash on delivery | 1.00 |
| change my delivery address | 1.00 |
| is there a warranty on headphones | 1.00 |

## Multi-tenancy (YOUR tenant_filter)

Asha's search returned: ['CUST-1001', 'CUST-1001', 'CUST-1001'] -> SAFE

## My store choices

- **hospital_onprem**: pgvector - Self-hosted PostgreSQL keeps sensitive patient notes inside the hospital data centre.
- **startup_no_ops**: pinecone - Managed infrastructure avoids operational overhead and scales with growing customer demand.
- **ecommerce_scale**: qdrant - Self-hosted Qdrant supports large-scale vector search and efficient metadata filtering.
