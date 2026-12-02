# Session 27 - my hybrid search results

25 questions (12 exact incl. my 3, 13 meaning), top 3

| method | hit@3 | MRR | exact | meaning |
|---|---|---|---|---|
| keyword | 23/25 | 0.83 | 12/12 | 11/13 |
| dense | 23/25 | 0.87 | 10/12 | 13/13 |
| hybrid | 24/25 | 0.89 | 11/12 | 13/13 |
| weighted | 24/25 | 0.91 | 12/12 | 12/13 |
| rerank | 25/25 | 0.96 | 12/12 | 13/13 |

## My relevance gate

Gate -7.0: kept 13/14 in-scope questions, said 'I don't know' to 3/3 out-of-scope ones. Why this number: This threshold separates the tested in-scope questions from out-of-scope questions while reducing false rejections.

## My exact-term questions

- `What is the price of Electric kettle 1.5L?` (products) -> SKU-HK-003
- `Show me the Urban laptop backpack.` (products) -> SKU-BG-002
- `Do you have the Brass table lamp?` (products) -> SKU-HD-001
