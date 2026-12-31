# Quotas and limits

Source: https://berlin.devsitetest.how/api-keys/docs/quotas
Last updated: 2026-12-30

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/api-keys/docs/tpc-differences) for more details.














- 





[

Home

](https://berlin.devsitetest.how/)






- 








[

Documentation

](https://berlin.devsitetest.how/docs)






- 








[

Access and resource management

](https://berlin.devsitetest.how/docs/access-resources)






- 








[

Service Usage

](https://berlin.devsitetest.how/service-usage/docs)






- 








[

API Keys API Documentation

](https://berlin.devsitetest.how/api-keys/docs)






- 








[

Resources

](https://berlin.devsitetest.how/api-keys/docs/resources)












# Quotas and limits 








- On this page 
- [ Rate quotas ](#rate-quotas)
- 










The API Keys API uses quotas and system limits to help maintain fairness and
reduce spikes in resource use. Quotas and system limits restrict how much of a
resource your Google Cloud Dedicated in Germany projects, folders, and organizations can use.

*Quotas* have default values, but you can typically request
adjustments. *System limits* are fixed values that can't be changed.

In most cases, if you try to use more of a resource than its quota or system
limit allows, the system blocks access, and your task fails.

For more information about quotas and system limits, see the
[Cloud Quotas overview](/docs/quotas/overview).

## Rate quotas 

Calls to API Keys are subject to the following quotas:



| 
API call type | 
Limit | 
|



| 
Read-only calls | 
240 API calls per minute. | 
|

| 
Write calls | 
120 API calls per minute. | 
|



To request an increase to these quotas:

- In the Google Cloud Dedicated console, go to the **IAM & admin** > **Quotas** page.

[Go to Quotas](https://console.cloud.berlin-build0.goog/iam-admin/quotas)

- Select the **API Keys API** quota that you want to increase: **Read requests
per minute** and/or **Write requests per minute**.

- Click add **Edit Quotas**.

- Fill out the form on the right side.

- Click **Submit request**.