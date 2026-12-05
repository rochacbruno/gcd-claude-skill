# Set up ADC for a cloud-based development environment

Source: https://berlin.devsitetest.how/docs/authentication/set-up-adc-cloud-dev-environment
Last updated: 2026-12-03

Some or all of the information on this page might not apply to Google Cloud Dedicated. See [Differences from Google Cloud](/docs/authentication/tpc-differences) for more details.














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

Developer tools

](https://berlin.devsitetest.how/docs/costs-usage)






- 








[

Google Cloud SDK

](https://berlin.devsitetest.how/sdk/docs)






- 








[

Authentication

](https://berlin.devsitetest.how/docs/authentication)






- 








[

Guides

](https://berlin.devsitetest.how/sdk/docs/overview)












# Set up ADC for a cloud-based development environment 








- On this page 
- [ What's next ](#whats_next)
- 










When you use a Google Cloud Dedicated cloud-based development environment such as
Cloud Code, the tool uses the credentials you provided when
you signed in, and manages any authorizations required. You cannot use the
gcloud CLI to configure ADC in these environments. If
you need to use a different user account to configure ADC, or configure ADC
using a service account, use a local development environment or a
Google Cloud Dedicated compute resource as your development environment.

In Cloud Workstations, run `gcloud auth application-default login` in your
workstation terminal to generate a
[local ADC credential file](/docs/authentication/application-default-credentials#personal) for ADC.

## What's next

- Get more information about [Cloud Workstations authentication](/workstations/docs/authentication).

- Get more information about [Cloud Code](/code/docs).

- Learn more about [how ADC finds credentials](/docs/authentication/application-default-credentials).

- [Authenticate for using Cloud Client Libraries](/docs/authentication/client-libraries).

- [Authenticate for using REST](/docs/authentication/rest).

- Explore [authentication methods](/docs/authentication).