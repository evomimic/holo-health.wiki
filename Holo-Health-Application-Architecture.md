# Overview

This document presents a high-level view of an _Application Architecture_ that supports the emergence of _**person-centric healthcare ecosystems**_ on top of a _holochain_ based infrastructure.

## Goals
   1. Create an _**empowered health market**_ by enabling _HealthCare_ providers to offer health services (both online and in-person) that can be easily discovered and privately subscribed to by individuals.
   1. Put _**individuals in charge**_ of their own **_healthcare data_** and their _**healthcare decisions**_.
   1. Enable _**better health outcomes**_ by unifying all of an individual's health observations into a single _**Personal Health Record**_ (PHR). Observations added by _**any healthcare provider**_ in my ecosystem are added to my _PHR_.
   1. Support traditional _**currency-for-service**_ flows while also allowing an open-ended set of _agreement types_ to be used to support _**alternative reciprocal value flows**_ (e.g., _alternative currencies_, _barter_, or _gift economy_). 


## Guiding Principles


# High-Level Application Architecture
 The following figure depicts a high-level view of the Empowered Health Market Application Architecture. 
![Empowered Health Application Architecture](https://github.com/evomimic/holo-health/blob/master/images/holo-health%20app%20architecture.jpg) 
**_Figure 1. Empowered Health Ecosystem Application Architecture_**



# Applications

## Personal Health Vault App

A _**Personal Health Vault**_ is a private container for all of my health information. It is built around the concept of a _**HealthCard**_. Briefly, a _HealthCard_...
is a private (* but shareable) container of Health Information (any health request, event, condition).
* is owned by the subject of the card, but carries no Personally Identifying Information (PII). When shared it is only associated with a pseudonym.
* are stored in a Personal Health Journal that provides a complete, holistic view of my health events, conditions, and info.
* can be categorized into 1 or more categories
* is self-describing, i.e., is associated with a descriptor that specifies what types of data elements are stored in that card.
* is based on terminologies (code systems & value sets) and resources specified by the [FHIR standard](http://hl7.org/fhir/)
* constitutes a common form factor for requesting, sharing & presenting health information.
* may be shared under an Agreement that specifies the authorities and responsibilities of each Party to the agreement. The Agreement may also specify some reciprocal value flow (i.e., people may get paid for sharing HealthCards with others).
* Are protected such that only authorized users under a valid agreement have access to the HealthCard.
* Have an audit trail of all accesses to that health card.

The following figure shows an example deployment architecture for an instance of the _Personal Health Vault_ (phv) app.

## Health Services Market App

## Health Service Delivery App

## Healthcare Provider App