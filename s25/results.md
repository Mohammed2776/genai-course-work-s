# Session 25 - my vector database results

## Filtered search (YOUR build_where)

| question | filter | top results | all match the filter? |
|---|---|---|---|
| how long do refunds take | `{'category': 'payments'}` | refunds (20260618), refunds (20260618), payments (20260930) | yes |
| change my delivery address | `{'updated': {'$gte': 20260101}}` | account-and-addresses (20260215), account-and-addresses (20260215), account-and-addresses (20260215) | yes |
| my parcel arrived broken | `{'$and': [{'category': 'returns'}, {'updated': {'$gte': 20260601}}]}` | damaged-items (20260709), damaged-items (20260709), damaged-items (20260709) | yes |
| Can I change my delivery address? | `{'$and': [{'category': 'account'}, {'updated': {'$gte': 20260101}}]}` | account-and-addresses (20260215), account-and-addresses (20260215), account-and-addresses (20260215) | yes |
| What payment methods are accepted? | `{'category': 'payments'}` | payments (20260930), payments (20260930), payments (20260930) | yes |

## Speed vs accuracy (YOUR recall_at_k)

| setting | recall@10 | ms/query |
|---|---|---|
| fast | 0.80 | 0.25 |
| default | 1.00 | 0.53 |
| accurate | 1.00 | 3.03 |
