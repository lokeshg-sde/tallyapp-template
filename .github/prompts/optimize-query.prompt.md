# optimize-query prompt

## Objective
Optimize slow backend queries used by StoreMate inventory, billing, and analytics workflows.

## Prompt Template
Optimize this query/path for StoreMate while preserving behavior.

Input:
- Query or endpoint: {{query_or_endpoint}}
- Current latency: {{latency_ms}}
- Data size estimate: {{dataset_size}}
- Relevant filters/sorts: {{filters}}

Requirements:
1. Identify why the current query is slow.
2. Suggest indexing, projection, pagination, or aggregation improvements.
3. Preserve response contract and business correctness.
4. Include before/after complexity and expected performance gains.
5. Provide fallback path if index rollout is delayed.

Output format:
1. Bottleneck diagnosis
2. Proposed optimization
3. Schema/index changes
4. Validation approach and risks
