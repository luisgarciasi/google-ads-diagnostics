# GAQL — illustrative read-only queries / Consultas ilustrativas

These examples have not been executed against a live account. Verify field compatibility and API version in the official field reference. Search/SearchStream are read operations; authorization and account scope still matter.

Campaign performance (fixed synthetic date range):
```sql
SELECT campaign.id, campaign.name, campaign.status,
       metrics.impressions, metrics.clicks, metrics.cost_micros,
       metrics.conversions
FROM campaign
WHERE segments.date BETWEEN '2026-01-01' AND '2026-01-07'
```

Conversion action inventory:
```sql
SELECT conversion_action.id, conversion_action.name,
       conversion_action.status, conversion_action.type,
       conversion_action.primary_for_goal
FROM conversion_action
```

Budget and strategy:
```sql
SELECT campaign.id, campaign.name, campaign.bidding_strategy_type,
       campaign_budget.amount_micros
FROM campaign
```

Cost micros divided by 1,000,000 gives account currency units. Do not sum shared budget amounts across campaigns as independent budgets. Conversion action inventory is not proof of campaign goal assignment or credited conversions.

Español: validar campos, versión y permisos antes de ejecutar. No publicar resultados reales. Referencias: https://developers.google.com/google-ads/api/docs/query/overview y https://developers.google.com/google-ads/api/fields
