# General Information
The Resource Consumption Service (a.k.a. Metering service) provides usage metering and aggregation for Cloud Foundry (CF) services, that could be later on used for billing. It is implemented as a set of REST micro-services, which collect usage data, apply metering formulas, and aggregate usage at several levels within a Cloud Foundry organization.

Abacus is the name of the software used to provide the Resource Consumption Service. It provides a REST API allowing cloud service providers to submit usage data, and a REST API allowing usage dashboards and billing systems to retrieve usage reports.

It is important to mention that the installation of SAP Abacus does not fully match the public open-source. For example, the SAP Cloud Platform version does not handle Rating and Billing plans as the billing is done in a different manner. For more information about the whole picture you can check this wiki.

## Table of Contents
- [Availability](#availability)
- [Prerequisites](#prerequisites)
- [Local Development Scenario](#local-development-scenario)
- [Development Scenario on Canary/Staging](#development-scenario-on-canarystaging)
- [Useful Materials](#useful-materials)
- [Known Limitations](#known-limitations)
- [Recommendations](#recommendations)
- [Landscapes](#landscapes)
- [Contacts](#contacts)

# Availability
The Metering service is GA on the following landscapes:
* [cf-us10](https://github.infra.hana.ondemand.com/cloudfoundry/cf-docs/wiki/Operations#cf-us10)
* [cf-eu10](https://github.infra.hana.ondemand.com/cloudfoundry/cf-docs/wiki/Operations#cf-eu10)

# Prerequisites
You need to clarify an appropriate metric with your commercialization responsible, that will be used later to define the metering plan in the metering service dashboard.

# Local Development Scenario
If you want to experiment with the metering service locally and see what fits in your scenario best, you can do the following:

0. Check Abacus [wiki](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Creating-a-Resource-Provider)
0. Create your own [plan](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Plans)
0. Rebuild and restart Abacus on your [local machine](https://github.com/cloudfoundry-incubator/cf-abacus#building). You might find [this configuration document](https://github.com/cloudfoundry-incubator/cf-abacus/blob/master/doc/conf.md) useful.
0. Submit your own usage data (see example [script](https://github.infra.hana.ondemand.com/cloudfoundry/mac-scripts/blob/master/config/abacus/abacus-local-post.sh))
0. Get reports ([sample](https://github.infra.hana.ondemand.com/cloudfoundry/mac-scripts/blob/master/config/abacus/abacus-local-get.sh))

# Development Scenario on Canary/Staging
If your application/service is ready to send metering data or you want to work against _cf-eu10-canary_ or _staging_ landscape, you should do the following:

0. To get access to the Metering service, you need to have the required service quota available as entitlement in your Global Account:
  0. To request this, create a Jira ticket and request quota for service **metering**, plan: **standard**.
 See [Landscape Onboarding](https://jam4.sapjam.com/groups/ApFhQ0NCGAzAtXQWsdqB3B/overview_page/p8JIXj2pstIcY7TegLyOp8)
  0. Once you have access to the Metering service in your Global Account, assign the quota to the subaccount you would like to use it in the Cloud Cockpit. This enables the service in the CF org contained in your subaccount. You can now proceed to the next step.
0. [Here](https://github.com/cloudfoundry-incubator/cf-abacus-broker/wiki/Using-the-Project) you can find information about the service broker offering. In short you should:
  0. Create a service instance
  0. Bind it to your app
  0. [Edit](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Plans) your metering plans in the dashboard. Note that in SAP Cloud Platform we support only *metering* plans.
  0. [Submit Usage](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Submitting-Usage)
  0. Develop your [ResourceProvider](https://github.com/cloudfoundry-incubator/cf-abacus/wiki/Creating-a-Resource-Provider) to send usage data according to your metric
  0. (Coming soon) Get your report. As of now you need to create a [jira ticket](https://jtrack.wdf.sap.corp/secure/CreateIssueDetails%21init.jspa?pid=10099&issuetype=1&components=20613&priority=4&customfield_10042=10230) with the following information:
    * Organization
    * Client ID

## Useful Materials
0. [Video](https://www.youtube.com/watch?v=xrpxL0Z687o) of the metering service demo
0. Sample application: [Java](https://github.infra.hana.ondemand.com/i323438/metering-broker-usage-example)


## Known Limitations
0. Users cannot generate reports by themselves. This will be addressed in sprint 201708B
0. Plans are not used immediately after update due to caching in Abacus. This will be addressed in Q3 2017
0. If you do an update in the middle of the month, the usage before the update will be metered according to your old plan, and the usage after the update according to your new plan.

## Recommendations
0. Update plans as rarely as possible. In the best case - in the beginning of the month.


## Landscapes
Go to the [landscapes page](https://github.infra.hana.ondemand.com/cloudfoundry/cf-docs/wiki/Abacus-Landscapes) for:
* Abacus API URLs
* API version info

## Contacts
* PO: [Martina Galabova](mailto:martina.galabova@sap.com)
* Architect: [Hristo Iliev](mailto:hristo.iliev@sap.com)
* Team DL: [DL TIP Core JP Commercial Services FT](mailto:DL_519B675ADF15DB2C9C000853@exchange.sap.corp)
