# Logging release notes

Source: https://berlin.devsitetest.how/logging/docs/release-notes
Last updated: 2026-12-04

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/logging/docs/tpc-differences) for more details.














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

Observability

](https://berlin.devsitetest.how/docs/observability)






- 








[

Cloud Logging

](https://berlin.devsitetest.how/logging/docs)






- 








[

Resources

](https://berlin.devsitetest.how/logging/quotas)












# Logging release notes 








- On this page 
- [ September 28, 2026 ](#September_28_2026)
- [ April 30, 2026 ](#April_30_2026)
- [ June 26, 2024 ](#June_26_2024)
- [ June 25, 2024 ](#June_25_2024)
- [ June 24, 2024 ](#June_24_2024)
- [ June 13, 2024 ](#June_13_2024)
- 













This page documents production updates to Logging. You can
periodically check this page for announcements about new or updated features,
bug fixes, known issues, and deprecated functionality.

For a combined list of all release notes for the products in Google Cloud Observability, see [Consolidated release notes](/stackdriver/docs/release-notes).







You can see the latest product updates for all of Google Cloud Dedicated in Germany on the
[
Google Cloud Dedicated](/release-notes) page, browse and filter all release notes in the
[Google Cloud Dedicated console](https://console.cloud.berlin-build0.goog/release-notes),
or programmatically access release notes in
[BigQuery](https://console.cloud.berlin-build0.goog/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table).













To get the latest product updates delivered to you, add the URL of this page to your
[feed
reader](https://wikipedia.org/wiki/Comparison_of_feed_aggregators), or add the
[feed URL](https://berlin.devsitetest.how/feeds/stackdriver-release-notes.xml) directly.









## September 28, 2026


Breaking 


Only platform services can write log entries to billing accounts.
These logs have names with the format
`billingAccounts/[BILLING_ACCOUNT_ID]/logs/[LOG_ID]`.
For more information, see
[`entries.write`](/logging/docs/reference/v2/rest/v2/entries/write).



## April 30, 2026


Feature 


Custom data retention periods are supported for the `_Default` log bucket and
for user-defined log buckets in Google Cloud Dedicated universes. For
more information, see
[Configure custom retention](/logging/docs/buckets#custom-retention).



## June 26, 2024


Feature 


You can now analyze your billable log volume when using Log Analytics. This feature is in Public Preview. For more information, see [Analyze log volume with Log Analytics](/logging/docs/analyze/log-volume).



## June 25, 2024


Feature 


Ops Agent version 2.48.0 introduces support for Compute Engine VMs that are running Deep Learning VM Images based on Debian 11 (Bullseye). For more information, see [Operating systems](/stackdriver/docs/solutions/agents/ops-agent#supported_operating_systems).



## June 24, 2024


Feature 


Gauges and scorecards are now available to visualize the results of your SQL queries. For more information, see [Chart query results with Log Analytics](/logging/docs/analyze/charts).



## June 13, 2024


Feature 


You can now use Terraform commands to attach an IAM role binding to a log view that grants a principal access to the log view. For more information about log views and about controlling access to log views, see
[Configure log views on a log bucket](/logging/docs/logs-views).