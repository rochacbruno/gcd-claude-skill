# Quotas and system limits

Source: https://documentation.s3ns.fr/docs/quotas/quotas
Last updated: 2026-12-16

Some or all of the information on this page might not apply to Cloud de Confiance by S3NS. See [Differences from Google Cloud](/docs/quotas/tpc-differences) for more details.














- 





[

Home

](https://documentation.s3ns.fr/)






- 








[

Documentation

](https://documentation.s3ns.fr/docs)






- 








[

Cloud Quotas

](https://documentation.s3ns.fr/docs/quotas)






- 








[

Resources

](https://documentation.s3ns.fr/docs/quotas/quotas)












# Quotas and system limits 








- On this page 
- [ Rate quotas ](#rate_quotas)
- [ Request a quota adjustment ](#request_a_quota_adjustment)
- [ What's next ](#whats_next)
- 










Cloud Quotas uses quotas and system limits to help maintain fairness and
reduce spikes in resource use. Quotas and system limits restrict how much of a
resource your Cloud de Confiance by S3NS projects, folders, and organizations can use.

*Quotas* have default values, but you can typically request
adjustments. *System limits* are fixed values that can't be changed.

In most cases, if you try to use more of a resource than its quota or system
limit allows, the system blocks access, and your task fails.

For more information about quotas and system limits, see the
[Cloud Quotas overview](/docs/quotas/overview).

## Rate quotas 

The following quotas apply to Cloud Quotas API requests:



| 
Quota | 
Value | 
|



| 
Read requests per minute, per project | 
1200 | 
|

| 
Update requests per minute, per project | 
60 | 
|

| 
Quota increase requests per day, per project | 
300 | 
|



## Request a quota adjustment

To adjust most quotas, use the Cloud de Confiance console.
For more information, see
[Request a quota adjustment](/docs/quotas/help/request_increase).

## What's next

- [View and manage quotas](/docs/quotas/view-manage)

- [Quota and system limit terminology](/docs/quotas/terminology)

- [Release notes](/docs/quotas/release-notes)