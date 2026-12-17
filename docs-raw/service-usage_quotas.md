# Quotas and system limits

Source: https://berlin.devsitetest.how/service-usage/docs/quotas
Last updated: 2026-12-16

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/service-usage/docs/tpc-differences) for more details.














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

Resources

](https://berlin.devsitetest.how/service-usage/docs/resources)

















- On this page 
- [ Rate quotas ](#rate_quotas)
- [ Get quota and system limit metric names ](#get-metric-names)
- [ Request a quota adjustment ](#request_a_quota_adjustment)
- 









# Quotas and system limits 





Service Usage uses quotas and system limits to help maintain fairness and
reduce spikes in resource use. Quotas and system limits restrict how much of a
resource your Google Cloud Dedicated in Germany projects, folders, and organizations can use.

*Quotas* have default values, but you can typically request
adjustments. *System limits* are fixed values that can't be changed.

In most cases, if you try to use more of a resource than its quota or system
limit allows, the system blocks access, and your task fails.

For more information about quotas and system limits, see the
[Cloud Quotas overview](/docs/quotas/overview).

## Rate quotas 

Rate quotas restrict the rate at which you can consume a resource. Per-minute
rate quotas reset every minute. The following table lists the rate quotas that
apply to Service Usage and the default value for each quota.



| 
Quota | 
Value | 
|



| 
List available/disabled services requests per minute | 
60 | 
|

| 
List enabled services requests per minute | 
600 | 
|

| 
List public services requests per minute | 
60 | 
|

| 
Default requests per minute

(all other read-only operations that don't modify the state of your
project)
| 
600 | 
|

| 
Mutate requests per minute

(state-changing operations that actively change your project's
configuration)
| 
120 | 
|



## Get quota and system limit metric names

Quotas and system limits have two types of names: display names and metric
names. Display names have spaces and capitalization that make them easier for
humans to read. Metric names are more likely to be lowercase and delimited by
underscores instead of spaces; the exact format depends on the service.

The following instructions show how to get metric names for quotas and system
limits by using either the Google Cloud Dedicated console or the
gcloud CLI.


[ Console ](#console) [ gcloud ](#gcloud) 
More 




- 

In the Google Cloud Dedicated console, go to the
**IAM & Admin  > 
Quotas & System Limits** page:

[Go to Quotas & System Limits](https://console.cloud.berlin-build0.goog/iam-admin/quotas)

The table on this page displays quotas and system limits that have usage or
have adjusted values, and a reference entry for other quotas. The reference
entry has the word "default" in parentheses at the end of the listing in
the **Name** column.

- 

If you don't see the **Metric** column, take the following steps.

- Click view_column 
**Column display options**.

- Select **Metric**.

- Click **OK**. The **Metric** column appears in the table.

The **Metric** column shows the metric names. To filter the results, enter a
property name or value in the field next to
filter_list **Filter**—for example, **Service Usage API**.



To get the metric names for a Google Cloud Dedicated in Germany service by
using the gcloud CLI, run the
[`quotas info list`](/sdk/gcloud/reference/beta/quotas/info/list)
command. To skip lines that don't list metric names, pass the output to a
command such as `grep` with `metric:` as the search term, or use the
gcloud CLI [`--format`](/sdk/gcloud/reference#--format) flag:


```
gcloud beta quotas info list --project= PROJECT_ID_OR_NUMBER \
--service=serviceusage.googleapis.com --format="value(metric)"
```


Replace the ` PROJECT_ID_OR_NUMBER ` with your project ID
or project number.

If you receive an an error message about no quota project being set, see
[User credentials not working](/docs/authentication/troubleshoot-adc#user-creds-client-based).



## Request a quota adjustment

To adjust most quotas, use the Google Cloud Dedicated console.
For more information, see
[Request a quota adjustment](/docs/quotas/help/request_increase).