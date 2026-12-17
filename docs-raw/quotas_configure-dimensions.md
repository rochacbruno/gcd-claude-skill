# Quota dimensions

Source: https://berlin.devsitetest.how/docs/quotas/configure-dimensions
Last updated: 2026-12-16

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/docs/quotas/tpc-differences) for more details.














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

Cloud Quotas

](https://berlin.devsitetest.how/docs/quotas)






- 








[

Guides

](https://berlin.devsitetest.how/docs/quotas/overview)












# Quota dimensions 








- On this page 
- [ Dimension precedence ](#dimension_precedence)
- [ Combining dimensions ](#combining_dimensions)
- [ What's next ](#whats_next)
- 









Cloud Quotas dimensions represent different ways of measuring resource
usage in Google Cloud Dedicated in Germany. Dimensions are typically a region, zone, Google Cloud Dedicated in Germany
user, or product attribute.

The Cloud Quotas API represents dimensions as key-value pairs. The `key` is
the dimension name (for example, `region`). The `value` is the assigned value
for the dimension (for example, a region such as `us-central1`). Keys and values
are case sensitive.

For example, Compute Engine measures VM use by using different dimensions. The
`region` dimension measures the number of VMs you have in a given region.
Compute Engine also has a number of product attribute dimensions, including
`gpu_family`. The `gpu_family` dimension measures the number of GPUs of a
given family in your Google Cloud Dedicated in Germany project.

To view the dimensions for your quotas and system limits, see
[View dimensions](/docs/quotas/view-manage#view_dimensions).

## Dimension precedence

Some use cases for the Cloud Quotas API have complex dimension setups.
Quotas can be configured at a more granular level than just regions and zones.
You can accomplish this granularity when you use service-specific dimensions.
For example, the `gpu_family` and `network_id` are service-specific dimensions
in the Compute Engine service. Dimensions are defined by each individual
service and each service might have a different set of service-specific
dimensions.

When working with either location dimensions or service-specific dimensions,
the following precedence is applied:

- 

A quota preference configuration with all location and service-specific
dimensions specified takes precedence over any other configuration.

- 

Configurations that specify location dimensions only take precedence over
configurations containing only service-specific dimensions.

## Combining dimensions

Dimension precedence determines which quota preference configuration takes
priority when multiple configurations overlap. The following rules define which
dimension combinations are valid and how broadly each configuration applies:

- 

The configuration may contain *both* location dimensions and service-specific
dimensions. This is the highest order in precedence.

- 

The configuration may *only* contain location dimensions. This configuration
applies to all service-specific dimensions, except the ones explicitly
configured with method 1.

- 

The configuration may *only* contain service-specific dimensions. This configuration
applies to all locations except those explicitly configured with method 1 or 2.

- 

If the configuration contains *any* service-specific dimensions, it must contain
all service-specific dimensions.

- 

You can have configurations *without any* dimensions. Such configurations
apply to all locations and all service-specific dimensions, except the ones
explicitly configured.

You can omit location or service-specific dimensions only when decreasing a
quota. When you request a quota increase, you must specify values for all
dimensions defined for the quota, except `user` and `resource`. Quota
preferences apply across all `user` and `resource` values.

## What's next

- [View and manage quotas](/docs/quotas/view-manage)

- [Set up quota alerts and monitoring](/docs/quotas/set-up-quota-alerts)

- [Quota and system limit terminology](/docs/quotas/terminology)