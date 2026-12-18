# View and analyze log entries

Source: https://berlin.devsitetest.how/logging/docs/view/logs-viewer-interface
Last updated: 2026-12-16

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

Guides

](https://berlin.devsitetest.how/logging/docs/overview)












# View and analyze log entries 








- On this page ** 
- [ Before you begin ](#before-you-begin)
- [ Get started ](#getting_started)
- [ Logs Explorer interface ](#logs-viewer-interface)
- [ Primary toolbar in the Logs Explorer ](#action-bar)

- [ View recent, saved, and product-specific queries ](#view-save-queries)
- [ Set preferences for viewing log data ](#preferences)
- [ Filter log entries by time range ](#time-range)

- [ Query pane ](#query-builder)

- [ Select which resources are searched for log entries ](#refine_scope)

- [ Fields pane ](#logs-field-panel)

- [ Refine your query ](#refine_your_query)
- [ Add fields to the Fields pane ](#custom-fields)

- [ Timeline ](#histogram-panel)

- [ Timeline features ](#using_histogram_panel)
- [ Analyze log entries using time controls ](#analyzing_logs_histogram)

- [ View your query results ](#query-results)

- [ Toolbar actions ](#actions)
- [ View or hide log entries that match a field ](#log-entries-field-match)
- [ Pin log entries ](#pin-logs)
- [ Copy a link to a log entry ](#copy-link)

- [ Example Logs Explorer queries ](#example_queries)
- [ View Compute Engine log entries ](#compute-engine)
- [ Troubleshoot logging issues ](#troubleshooting)

- [ Some toolbar menus are disabled ](#resource-menu-disabled)
- [ Download of logs fails ](#download-fails)
- [ Can't find console logs for a VM instance ](#console-logs)
- [ Get Google Cloud Dedicated project or organization ID ](#getting-project_organization_id)
- [ Can't see log entries ](#no_log_entries)
- [ My query is correct, but I still don't see log entries ](#no_log_entries_with_query)
- [ Query returns an error ](#invalid-query)
- [ Query results time range doesn't match query ](#time-range-query)

- 









You can use the Logs Explorer in the Google Cloud Dedicated console to retrieve, view,
and analyze log entries to troubleshoot issues and improve system
observability. The Logs Explorer displays log entries stored in
[log buckets](/logging/docs/store-log-entries). You can also read log data using the
[Cloud Logging API](/logging/docs/reference/v2/rest/v2/entries/list) or the
[Google Cloud CLI](/logging/docs/api/gcloud-logging#reading_log_entries).

## Before you begin 

By default, the Logs Explorer queries the resources and log views in your
default [log scope](/logging/docs/log-scope/create-and-manage), if accessible. It displays only
the log entries you have permission to view. Because a log scope can
span multiple resources and log views, you might need roles across multiple
projects, folders, organizations, or log views.







































































































To get the permissions that
you need to use the Logs Explorer to view log entries,

ask your administrator to grant you the
following IAM roles:












- 
To view log entries in the `_Required` bucket and those in the `_Default` view on the `_Default` bucket, or to select a log scope:
[Logs Viewer ](/iam/docs/roles-permissions/logging#logging.viewer) (`roles/logging.viewer`)
on your project, folder, or organization.





- 
To view all log entries in the `_Required` and `_Default` buckets:
[Private Logs Viewer ](/iam/docs/roles-permissions/logging#logging.privateLogViewer) (`roles/logging.privateLogViewer`)
on your project, folder, or organization.





- 
To view log entries stored in a [log view](/logging/docs/logs-views) on a log bucket:
[Logs View Accessor ](/iam/docs/roles-permissions/logging#logging.viewAccessor) (`roles/logging.viewAccessor`)
on the project, folder, or organization that contains the log bucket. For information about granting access only to a specific log view, see [Control access to a log view](/logging/docs/logs-views#about-iam-policies).










For more information about granting roles, see [Manage access to projects, folders, and organizations](/iam/docs/granting-changing-revoking-access).









You might also be able to get
the required permissions through [custom
roles](/iam/docs/creating-custom-roles) or other [predefined
roles](/iam/docs/roles-overview#predefined).









## Get started

To begin using the Logs Explorer, do the following:

- 

In the Google Cloud Dedicated console, go to the
segment 
Logs Explorer** page:


[Go to **Logs Explorer**](https://console.cloud.berlin-build0.goog/logs/query)

If you use the search bar to find this page, then select the result whose subheading is
**Logging**.

- 

Select a Google Cloud Dedicated project, folder, or organization.
For [App Hub](/app-hub/docs/overview)
configurations, select the App Hub host project or management project.

The log entries displayed by the **Logs Explorer** page depend on the
following:

- The resources searched for log entries.

- The time-range setting.

- Your Identity and Access Management (IAM) roles on the searched resources.

- The query. For example, adding `severity>=ERROR` to the **Query** pane
shows only log entries with a severity of at least `ERROR`.

By default, the **Logs Explorer** page searches
the resources listed in the default [log scope](/logging/docs/log-scope/create-and-manage)
for log entries. When the default log scope isn't accessible,
the page searches for the log entries that originate in your selected
project, folder, or organization. For projects, the search results include
log entries routed to the project from a sink in another project and stored
in a log bucket.

After the **Logs Explorer** page opens, you can
[select which resources to search for log entries](#refine_scope).
However, your selection applies only to your current session.

## Logs Explorer interface

The Logs Explorer interface lets you display log entries, parse and analyze
them, and specify query parameters. The Logs Explorer contains the following
sections, which are detailed in this document:

- [**Primary toolbar**](#action-bar)

- [**Query** pane](#query-builder)

- [**Fields** pane](#logs-field-panel)

- [**Timeline**](#histogram-panel)

- [**Query results** pane](#query-results)

* 

## Primary toolbar in the Logs Explorer

Using the primary toolbar, you can do the following:

- menu_book* **Query library**: View recent, saved, and
Google Cloud Dedicated in Germany-provided queries. For more information, see
[Save and share queries](/logging/docs/view/building-queries#saved-queries).

- *link* **Share link**: Copy a URL of your valid query to the
clipboard. For relative or preset
time ranges, select **Copy with absolute time range** or **Copy with
relative time range**.

- *settings* **Preferences**: Adjust the view of the
**Logs Explorer** page and customize the format of your query results. For
more information, see
[Set preferences for viewing log data](#preferences).

- **Time-range selector**: Specify a time range for the log entries that you
want to view. For more information, see
[Use the time-range selector](/logging/docs/view/building-queries#time-range).

- *school* **Learn**: View links to relevant documentation.

### View recent, saved, and product-specific queries

To view queries that you've run or saved, or queries that you can reuse for
Google Cloud Dedicated services, click *menu_book* **Query library**. This
library is available at the project and folder levels.

In the **Query library** panel, the **Queries** menu displays these sections:

- 

**Recent.** View queries that you've recently run. For more information, see
[Use recent queries](/logging/docs/view/building-queries#recent-queries).

- 

**Saved.** View your saved queries and queries that colleagues in the
Google Cloud Dedicated project have shared with you. For more information, see
[Save and share queries](/logging/docs/view/building-queries#saved-queries).

- 

**Product categories.** View Google Cloud Dedicated in Germany-provided queries for common use
cases. For more information, see
[Select queries from the library](/logging/docs/view/building-queries#library-queries).

### Set preferences for viewing log data

To customize how log entries appear in the query results, click
*settings* **Preferences** and select **View**, **Format**, or
**Manage summary fields**:

- **View.** Use this menu to control sorting order and to hide or show the
timeline, fields, frequent fields, and summary chips.

- **Format.** Use this menu to configure the **Time** column and whether
lines are wrapped instead of truncated to fit on one line. If you enable
wrapping, then the Logs Explorer shows up to 10 lines for each log entry.

- 

**Manage summary fields.** Use this menu
to configure and manage summary fields.

Summary fields appear as chips at the beginning of each line of a log entry.
Default summary fields depend on your current query results, and custom
summary fields let you select any field in a [`LogEntry`](/logging/docs/reference/v2/rest/v2/LogEntry) object.

The **Manage summary fields** dialog supports the following options:

- Add any custom field names to **Custom summary fields**.

The summary field supports autocompletion and automatically quotes
special characters. For example, if you enter `jsonPayload.id-field`, then
the Logs Explorer formats it as `jsonPayload."id-field"`.

You can also select any [`LogEntry`](/logging/docs/reference/v2/rest/v2/LogEntry) field, even if autocomplete
doesn't suggest it.

To remove an existing custom summary field, click the `X` in its chip.

- Turn truncation on and off for your summary fields.

To shorten summary field chip values, turn on
*toggle_off* **Truncate summary fields**. You can set a limit from
`3` to `64` characters and choose **Beginning** or **End** truncation.
Truncation applies to both default and custom summary fields.

- Hide or show default summary fields in your query results by expanding
**Hide or show default summary fields (*X* of *Y* hidden)**.

### Filter log entries by time range

To specify a time range for the log entries that you want to view, use
the [time-range selector](/logging/docs/view/building-queries#time-range).

To force a refresh of your query results to include the current time, click
keyboard_tab **Jump to now**.

## Query pane

To build and refine queries in the Logs Explorer, use the **Query** pane:

- 

**Scope selector**: [Select which resources are searched for log
entries](#refine_scope). Queries that you write filter the log entries
returned by the search.

- 

**Search all fields**: Find log entries that match your search terms or
phrases. Any search terms entered in **Search all fields** appear in the
**Query** editor and are evaluated as part of your query expression. For more
information, see [Search for text across log fields](/logging/docs/view/building-queries#query-builder-menus).

- 

**Filter menus**: Use menus to select resources, log names, and severity
levels, and to configure log correlation. For more information, see
[Use filter menus](/logging/docs/view/building-queries#query-builder-menus).

- 

**Query editor**: Use the Logging query language to create queries.
If you don't see the **Query** editor, then enable **Show query**. For more
information, see
[Write advanced queries using the
Logging query language](/logging/docs/view/building-queries#queries-by-expression).

After you review your query, click **Run query**. While the query runs, the
button changes to **Stop query** so you can cancel the search. Log entries that
match your query appear in the [**Query results**](#query-results) pane. The
[**Timeline**](#histogram-panel) and [**Fields**](#logs-field-panel) panes
also adjust according to the query expression.

### Select which resources are searched for log entries

This section describes how to view or change which resources are searched for
log entries. If you enter a query, then the Logs Explorer displays only the
fetched log entries that also match the query.
For example, adding the query `severity>=ERROR` filters the display to show
only those log entries with a severity level of at least `ERROR`.

To determine which log entries to display, the **Logs Explorer** page
searches the resources listed in the
default [log scope](/logging/docs/log-scope/create-and-manage).
When the default log scope isn't accessible, the page searches for log
entries originating in your selected project, folder, or organization. When you
search a project, the results include log entries routed to it from a sink in
another project and stored in a log bucket.

For your current session, you can configure which resources the
Logs Explorer searches for log entries. For example, when troubleshooting,
you might want to examine only log entries in a [log view](/logging/docs/logs-views)
or a specific Google Cloud Dedicated project.

The toolbar in the **Query** pane displays the resources searched for
log entries:

- 

* **Project logs** (or **Folder logs** or **Organization
logs**): Returns log entries originating in the selected project, folder, or
organization. This label also applies when your default log scope is
`_Default`. For projects, results include entries routed from sinks in other
projects.

- 

***N* log views** (or **1 log view**, or **no log
views**): Returns log entries included in the selected log views. You can
expand the menu to list the log views.

- 

**my-custom-scope**, where `my-custom-scope` is the name
of a custom log scope: If a log scope lists log views, then
the Logs Explorer returns entries in those views. If it lists other
resources, such as projects, then the Logs Explorer returns entries from
those resources. For more information, see
[Create and manage log scopes](/logging/docs/log-scope/create-and-manage).

To change which resources are searched for log entries, do the following:

- 

In the **Query** pane toolbar, select the scope menu, which is labeled like
one of the following:

- **Project logs** (or **Folder logs** or **Organization
logs**)

- ***N* log views** (or **1 log view**, or **no
log views**)

- **my-custom-scope**

- 

In the **Refine scope** panel, select a tab, and then apply your selections.

The following information might help you make selections:

- 

To view log entries routed by an
[aggregated sink](/logging/docs/export/aggregated_sinks_overview), select **Log view**, and then
select up to 100 log views.

- 

For folders and organizations, the **Log view** tab lists log views
queried within a 30-day retention window.

- 

For projects, the **Log view** tab lists the log views on log buckets
stored by the selected project.

- 

To include log views on log buckets stored in another project, click
add_circle* **Import project**, and then select the project.

## Fields pane

The **Fields** pane offers a high-level summary of log entries and provides an
efficient way to refine a query.

The entries in this pane show exact counts of matching log entries unless the
query volume exceeds the latency target without sampling. When sampling is
required, the entries show estimated counts, and an **Estimated** chip appears
next to the **Fields** title.

After you run a query in the **Query** editor, the Logs Explorer
populates the **Fields** pane based on the results of the query. The pane is
divided into the following sections:

- 

**Pinned**: This section shows fields that you pinned. If this section isn't
shown, then you haven't pinned any fields.

- 

**System Metadata**: Shows log entries broken down by dimensions corresponding
to standardized log fields.

- 

**JSON payload (most frequent)**: Shows the most frequent `jsonPayload`
fields in the current query results.

For the **System Metadata** section, the following dimensions are always
available:

- 

**Resource type**

If you use Bindplane to write on-premises and hybrid cloud log data, then
select the resource type [**Generic Node**](/logging/docs/api/v2/resource-list#tag_generic_node).

- 

**Severity**

To filter your query by multiple severity levels, use the **Severity** menu.

Some dimensions are dynamically populated based on the labels in your
log entries. For example, you might see a **Workload / Service** or
**Application** dimension:

- 

The **Workload / Service** dimension is shown in the following scenarios:

- Your query returns [**Kubernetes Container**](/logging/docs/api/v2/resource-list#tag_k8s_container) log entries
containing the `labels."k8s-pod/app"` label.

For example, if your query returns a log entry similar to the following,
then the **Workload / Service** menu includes `myservice`:


```
{
"labels": {
"compute.googleapis.com/resource_name": "mycluster1",
"k8s-pod/app": "myservice",
"k8s-pod/pod-template-hash": "5ffcd94fdd"
},
"logName": "projects/my-project/logs/stdout",
"resource": {
"labels": {
"cluster_name": "mycluster1",
"container_name": "mycontainer",
"namespace_name": "default",
"project_id": "my-project"
},
"type": "k8s_container"
}
}
```


- 

You filter your log data by the
[**Audited Resource**](/logging/docs/api/v2/resource-list#tag_audited_resource) resource type. The values in the
`resource.labels.service` label contribute to the entries in the
**Workload / Service** dimension.

- 

Your log data contains `resource.labels.namespace_name`, `labels.service`,
or `labels."service.name"`.

Other dimensions, such as **Project ID**, appear based on your selections.
For example, **Project ID** appears when you search a log scope or
[log views](#refine_scope). It also appears when you filter to a single
resource type that defines a `project_id` label.

### Refine your query

To refine your query, select a value from the **Fields** pane. For example,
if you select **Error** under **Severity**, then the **Query** pane updates
to include `severity=ERROR`.

To remove a selection, click its **X** close button.

### Add fields to the Fields pane

You can add certain [`LogEntry`](/logging/docs/reference/v2/rest/v2/LogEntry) key-value pairs to the **Fields**
pane from the log entries populated in the **Query results** pane. For example,
if you frequently filter by the value of the `jsonPayload.message` field, then
add it to the **Fields** pane.

To add a field to the **Fields** pane, do the following:

- 

Select a log entry and
click *chevron_right* **Expand this log entry**.

- 

Find the field that you want to add to the pane, select its value, and then
select **Pin to Fields pane** from the menu.

The custom field appears in the **Fields** pane as a list of
key-value pairs.

If the **Pin to Fields pane** option isn't listed in the menu, then you
can't add the field to the **Fields** pane. For example, you can't add the
`insertId` field to the **Fields** pane.

To unpin a custom field from the **Fields** pane, hold the pointer over the
field in the **Pinned** section, and then click
*push_pin* **Unpin field**.

You can't pin the following fields to the **Fields** pane:

- Fields formatted as timestamps or durations.

- Fields with array indexes in their path; for example,
`protoPayload.authorizationInfo[0].resource`.

- Empty values, already-pinned fields, and system-reserved fields (`timestamp`,
`receiveTimestamp`, `insertId`, `trace`, `protoPayload.startTime`,
`protoPayload.endTime`, `protoPayload.cost`, and `protoPayload.latency`).

## Timeline

Use the **Timeline** pane to visualize the distribution of log entries over
time. The timeline regenerates when you run a query, making it easier to see
trends in your log entries and troubleshoot problems.

The **Timeline** pane shows exact counts of log entries per time interval
unless sampling is required to meet the latency target. When sampling is
required, Logging estimates the counts by taking samples of
your log data and displays an **Estimated** chip next to the **Timeline**
title. Click **Estimated** for details about sampled counts. Sampled estimates
are accurate for log data with consistent patterns; however, sampling can miss
rare events and overestimate bursty log data.

To hide the **Timeline** pane, click keyboard_capslock 
**Collapse timeline**. To show a collapsed **Timeline** pane, click the
**Timeline** keyboard_capslock button, or click
*settings* **Preferences**, select **View**, and then select
**Show timeline**.

### Timeline features

The **Timeline** pane includes the following features:

- 

**Timeline bars**: Each timeline bar represents a time range and displays a
three-color breakdown of the severity levels captured in that range:

- Blue: low severities, which are **Default**, **Debug**, **Info**, and
**Notice**.

- Yellow: medium severity, which is **Warning**.

- Red: high severities, which are **Error**, **Critical**, **Alert**, and
**Emergency**.

When you hold the pointer over a bar in the **Timeline** pane, a summary
pane appears with counts and options to analyze your log entries.

- 

**Time controls**: Use the time controls to adjust the time range of the log
entries displayed in the **Query results** pane. For details on these
options, see
[Analyze log entries using time controls](#analyzing_logs_histogram).

- 

**Time range**: The time axis shows the time range of the timeline bars. It
orients you to the entries you're viewing within the larger time range of
your query.

### Analyze log entries using time controls

You can use time controls in the **Timeline** pane to help you investigate and
analyze your log entries.

#### Adjust time controls

The **Timeline** pane provides time controls to adjust the data that you see in
the Logs Explorer:

- 

**Adjust time handles**: Drag the timeline handles to adjust the selected time
range, and then click **Run query**.

- 

**Slide the timeline forward and backward**: Click
*chevron_right* **Forward** to shift the timeline later, or click
*chevron_left* **Backward** to shift it earlier. Clicking **Forward**
or **Backward** reruns the query after a 2-second countdown.

- 

**Zoom in and out**: Click *zoom_out* **Zoom out** to broaden the
time range, or click *zoom_in* **Zoom in** to narrow it. Clicking
**Zoom out** or **Zoom in** reruns the query after a 2-second countdown.

- 

**Hide timeline**: To hide the timeline, click keyboard_capslock 
**Collapse timeline**.

You can't pan **Backward** earlier than 30 days ago, though **Zoom out** and
**Forward** remain enabled. Time controls are disabled if your query expression
already contains `timestamp` filters.

#### Scroll or zoom to time

In addition to [Adjust time controls](#quick-time-controls), the **Timeline**
pane includes **Scroll to time** and **Zoom to time**. If a timeline bar's size
or severity levels interest you, use these features to adjust the displayed log
entries.

You can use **Scroll to time** to browse your log entries without changing the
values in the **Timeline** and **Fields** panes. **Scroll to time** remains
enabled even if your query expression contains `timestamp` filters. When you
click **Scroll to time**, the following happens:

- 

The log entries displayed in the **Query results** pane adjust
according to the time range captured by the selected timeline bar.

The Logs Explorer doesn't rerun the query. However, a partial reload might
update the **Query results** pane to match that time range.

- 

The console URL updates the `cursorTimestamp` parameter to the end timestamp
of the selected timeline bar.

To use the **Scroll to time** feature, do the following:

- 

Hold the pointer over a bar in the timeline.
A summary pane appears with information about the log entries for that time
range.

Optional: To lock the summary pane in place, click the bar.

- 

In the summary pane, click **Scroll to time**.

**Zoom to time** works like **Scroll to time**, except it reruns your query for
the time range captured by the selected timeline bar. **Zoom to time** is
disabled if your query expression already contains `timestamp` filters. When
you click **Zoom to time**, the following happens:

- The log entries displayed in the **Query results** pane reload and
narrow according to the time-range restriction of the selected timeline
bar.

- The console URL updates the `startTime` and `endTime` parameters to match the
time range of the selected timeline bar.

- The timeline updates to show only log entries whose `timestamp` value is in
the time range of the selected timeline bar.

- The data in the **Fields** pane adjusts according to the time range
captured by the selected timeline bar.

To use the **Zoom to time** feature, do the following:

- 

Hold the pointer over a bar in the timeline.
A summary pane appears with information about the log entries for that time
range.

Optional: To lock the summary pane in place, click the bar.

- 

In the summary pane, click **Zoom to time**.

## View your query results

The **Query results** pane displays the results of your query. This pane also
includes features that help you troubleshoot your applications. For example,
you can view more details for each log entry and search for patterns and
strings in your log entries.

### Toolbar actions

On the **Query results** toolbar, you can perform additional actions using
these controls:

- 

**Actions** menu:

- ink_highlighter **Highlight in results**: Enter text to highlight
in your query results.

- *call_merge* **Create sink**: Create a log sink whose inclusion
filter automatically populates with the current query expression.

- *download* **Download**: Download your log entries in JSON or CSV
format. For more information, see [Download log entries](#download_logs).

#### Download log entries


































To get the permissions that
you need to download log entries,

ask your administrator to grant you the
[Logs View Accessor ](/iam/docs/roles-permissions/logging#logging.viewAccessor) (`roles/logging.viewAccessor`) IAM role on your project.






For more information about granting roles, see [Manage access to projects, folders, and organizations](/iam/docs/granting-changing-revoking-access).





This role contains the `logging.logEntries.download` permission. If
you have an IAM role that includes the
`logging.logEntries.list` permission, then you can download
log entries.






You might also be able to get
these permissions
with [custom roles](/iam/docs/creating-custom-roles) or
other [predefined roles](/iam/docs/roles-overview#predefined).









To download your log entries, do the following:

- 

On the **Query results** toolbar, click **Actions**, and then select
*download* **Download**.

- 

In the **Download logs** dialog, configure **Maximum log entries** (defaults
to `500`, up to 10,000) and select **JSON** (default)
or **CSV**.

- 

Click one of the following options:

- **Download**: Downloads the log entries to your computer.

- **View in New Tab**: Opens the formatted log entries in a new browser tab.

For troubleshooting information, see
[Download of log entries fails](#download-fails).

### View or hide log entries that match a field

You can view or hide log entries that match a specific field so you can focus
on entries with the same content.

To view or hide log entries that match a specific field in a log entry, do the
following:

- 

Select a log entry and
click *chevron_right* **Expand this log entry**.

- 

Click a field's value within the log entry, such as `compute.googleapis.com`,
which is a `serviceName`.

- 

From the menu, select **Show matching entries** or **Hide matching entries**.

The query updates to show or hide similar entries, and the
**Query results** pane reloads.

### Pin log entries

After you run a query, you can highlight a log entry by pinning it. The pinned
log entry stays centered in the **Query results** pane. If you run a new query
and the pinned log entry isn't included, then you're prompted to unpin the log
entry.

To pin a log entry, do the following:

- Hold the pointer over the log entry that you want to pin.

- Click *push_pin* **Pin this log entry**.

After you pin a log entry, its background darkens, and
*push_pin* **Unpin or scroll to pinned log entry** stays visible on
the entry. A pin icon also appears on the **Timeline** pane at the pinned log
entry's `timestamp`.

To unpin a log entry, click *push_pin* **Unpin or scroll to pinned
log entry** on the pinned log entry, and then select **Unpin**.

#### Show log entries that match the resource of a pinned log entry

From any pinnable log entry, you can pin the entry and rerun your query to view
entries matching its resource, trace, or all entries.

To pin a log entry and filter by its context, do the following:

- 

Hold the pointer over the log entry, and click
*arrow_drop_down* **Pin and show in context**.

- 

Select an option from the **Pin and show in context** menu:

- 

**Show entries from this *RESOURCE_TYPE***: Pins the log entry
and reruns the query with the entry's [`resource.type`](/logging/docs/reference/v2/rest/v2/LogEntry) and
[`resource.labels`](/logging/docs/reference/v2/rest/v2/LogEntry).

For example, suppose you select a `k8s_container` log entry. If you choose
**Show entries from this Kubernetes Container**, then the query reruns with
that container's `resource.type` and `resource.labels`.

- 

**Show entries from all *RESOURCE_TYPES***: Pins the log entry
and reruns the query with the entry's [`resource.type`](/logging/docs/reference/v2/rest/v2/LogEntry).

For example, suppose you select a `k8s_container` log entry. If you choose
**Show entries from all Kubernetes Containers**, then the query reruns for
`resource.type="k8s_container"`.

For log entries with a `global` resource type, a single
**Show all global entries** option replaces the resource type and label
options.

- **Show all entries**: Pins the log entry, clears the query filter, and
displays all log entries.

#### View a pinned log entry in the Timeline

You can use the **Timeline** pane to highlight, scroll to, and further examine
a pinned log entry.

In the **Timeline** pane, click *push_pin* **Pinned log options**,
and then choose from the following menu options:

- **Scroll to log entry**: Scrolls the **Query results** pane to the pinned log
entry to view it in the context of nearby entries.

- **Zoom to log entry**: Narrows the **Timeline** time range and refines your
query to isolate log entries near the pinned entry.

- **Unpin**: Unpins the log entry.

### Copy a link to a log entry

To share a link to a log entry, expand the entry, click
*content_copy* **Copy**, and then select **Copy link**. You can also
select **Copy as JSON** to copy the log entry in JSON format.

The link is copied to your clipboard, and you can send it to colleagues who
have access to the Google Cloud Dedicated project. When you open the link, the
Logs Explorer automatically queries log data by the values of the
entry's `timestamp` and `insertId` fields, and then displays the entry in
the **Query results** pane.

## Example Logs Explorer queries

For suggested queries organized by Google Cloud Dedicated product and use case, see
[Sample queries using the Logs Explorer](/logging/docs/view/query-library).
For example, you can run
[Kubernetes-related queries](/logging/docs/view/query-library#kubernetes-filters) to find
Google Kubernetes Engine log entries.

## View Compute Engine log entries

For certain Compute Engine resource types, such as `gce_instance` and
`gce_network`, the Logs Explorer displays resource names alongside or in
place of resource IDs. For example, for a `gce_instance` resource, you might
see the VM name with or instead of the VM ID. These resource names help you
identify resources when building queries and reviewing results.

Where Compute Engine resource names appear depends on the resource type
and query:

- [**Query** pane resource filter menu](#query-builder): In the **All
resources** filter menu, supported Compute Engine resource types show
resource names with their corresponding resource IDs as subtext.

- [**Fields** pane](#logs-field-panel): Field dimensions show resource names
instead of resource IDs only when your query filters to a single supported
Compute Engine resource type. This mapping excludes
`gce_instance_group`, `gce_subnetwork`, `gce_ssl_certificate`,
`gce_instance_group_manager`, and `gce_instance_template`.

- [**Query results** pane](#query-results): Available only for `gce_instance`
VM instance log entries. The `resource.labels` field shows metadata with the
corresponding VM name.

- [Summary fields](#add_summary_fields): Available only for `gce_instance` VM
instance log entries. The summary chip shows the VM name instead of the VM
ID.

## Troubleshoot logging issues

This section provides instructions for troubleshooting common issues when
using the Logs Explorer.

For information about troubleshooting log entries in sink destinations, see
[Troubleshoot routing and sinks](/logging/docs/export/troubleshoot).

### Some toolbar menus are disabled

You open the **Logs Explorer** page, and the **All resources** and
**All log names** menus are disabled.

This is expected behavior when the **Logs Explorer** page is searching
a log view that contains a [flexible filter](/logging/docs/logs-views#view-filter).
These filters use an extended set of
[Logging query language](/logging/docs/view/logging-query-language), such as disjunctive clauses.

### Download of logs fails

You're using the Logs Explorer and click
*download* **Download**.
The command starts, but then it fails to complete or reports an error.

To resolve this issue, reduce the time it takes for the command to run
by trying the following:

- In the **Download logs** dialog, reduce the value of **Maximum log entries**.

- Reduce the time period over which logs are queried.

- If an inline pattern banner appears above your log entries in the
**Query results** pane, click **Hide similar entries** before you begin the
download.

### Can't find console logs for a VM instance

Logs written to the console of a Compute Engine instance might not be
available in the Logs Explorer. To view these logs, do the following:

- 

In the Google Cloud Dedicated console, go to the **VM instances** page:


[Go to **VM instances**](https://console.cloud.berlin-build0.goog/compute/instances)

If you use the search bar to find this page, then select the result whose subheading is
**Compute Engine**.

- 

Select the instance, and then select **Serial port 1 (console)** in the
**Logs** section of the page.

### Get Google Cloud Dedicated project or organization ID

To get a Google Cloud Dedicated project or organization ID from anywhere in the
Google Cloud Dedicated console, expand the list of Google Cloud Dedicated projects from the resource
selector and find the Google Cloud Dedicated project ID in the **ID** column.

### Can't see log entries

If you don't see any log entries, check the following:

- 

Verify that you selected the correct Google Cloud Dedicated project.

- 

Verify that your Google Cloud Dedicated project uses resources that generate
logs and has activity on those resources. Even a newly created
Google Cloud Dedicated project has audit logs recording its creation. For
information about verifying that you're using a resource that generates
logs, see
[Mapping services to resource types](/logging/docs/api/v2/resource-list#resource-mappings).

- 

Ensure that the time range isn't too narrow.

- 

View your
[current exclusion queries](/logging/docs/exclusions#viewing-exclusion-filters)
to ensure that the logs you're looking for aren't accidentally excluded.

- 

Ensure that you have permission to view the log entries in the projects and
log views referenced by the **Refine scope** menu. For information about
adjusting the scope of your search, see
[Refine scope](/logging/docs/view/logs-explorer-interface#refine_scope).

### My query is correct, but I still don't see log entries

If your query is correct but returns no entries, consider the following causes:

- 

You can't see log entries that are older than the Logging
retention period. See
[Log retention periods](/logging/quotas#logs_retention_periods) for the
retention period in effect.

- 

During periods of heavy load, delays might occur in sending logs to
Logging or in receiving and displaying the logs.

- 

The Logs Explorer doesn't show log entries that have timestamps in the
future until the current time catches up with them. This is an unusual
situation, probably caused by a time skew in the application sending the
logs.

- 

The query scope was set too large and couldn't complete within a reasonable
amount of time. You might see the error message
`deadline expired before operation could complete`. Try making your query
more specific or reducing the time range.

### Query returns an error

If you query a project, folder, or organization—or a log scope
containing them—without specifying log views, then Logging
checks the sink-routing history. If Logging
identifies more than 200 log views where log entries might
have been written, then the query fails with the following message:

`Request included NUM_VIEWS log views, which exceeds
the maximum of 200. Please change the scope to reduce the
number of log views requested.`

In this message, ` NUM_VIEWS ` is the number of log views
included in your query.

To resolve this issue, refine the scope of your query to specific log views. For
more information, see
[Refine scope](/logging/docs/view/logs-explorer-interface#refine_scope).

### Query results time range doesn't match query

The log data in the **Query results** and **Fields** panes adjusts to match
the time range captured by the **Timeline** pane. You adjust the **Timeline**
pane using the timeline controls or the
[time-range selector](/logging/docs/view/building-queries#time-range).
Adjusting these time controls doesn't alter the query expression in the
**Query** pane.

When your query contains a `timestamp` expression, the time-range selector is
disabled. The query uses the `timestamp` expression as its time-range
restriction. If a query doesn't use a `timestamp` expression, then the query
uses the time-range selector as its time-range restriction.