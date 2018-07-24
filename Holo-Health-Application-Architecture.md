# Overview

This document presents a high-level view of an _Application Architecture_ that supports the emergence of _**person-centric healthcare ecosystems**_ on top of a _holochain_ based infrastructure.

## Goals
   1. Create _**empowered health marketplaces**_ that enable _HealthCare Providers_ to offer health services (both online and in-person) that can be easily discovered and privately subscribed to by individuals.
   1. Put _**individuals in charge**_ of their own **_healthcare data_** and their _**healthcare decisions**_.
   1. Enable _**better health outcomes**_ by unifying all of an individual's health observations into a single _**Personal Health Record**_ (PHR). Observations added by _**any healthcare provider**_ in my ecosystem are added to my _PHR_.
   1. _Design in_ direct support for compliance with relevant healthcare (e.g., HIPAA/HITECH) and personal information regulations (e.g., GDPR). 
   1. Support traditional _**currency-for-service**_ flows while also allowing an open-ended set of _agreement types_ to be used to support _**alternative reciprocal value flows**_ (e.g., _alternative currencies_, _barter_, or _gift economy_). 


## Guiding Principles
<TODO>

# High-Level Application Architecture
 The following figure depicts a high-level view of the _Empowered Health Market Application Architecture_. 
![Empowered Health Application Architecture](https://github.com/evomimic/holo-health/blob/master/images/holo-health%20app%20architecture.jpg) 
**_Figure 1. Empowered Health Ecosystem Application Architecture_**

Figure 1 shows four types of _holochain applications_:
* **_Personal Health Vault App (phv)_** -- This app is used to store and provide access to my own personal health information. Each person has their own instance of this app (and therefore, in holochain terms, their own DHT). The _phv_ consists of _HealthCards_ that record _health observations_, _care plans_, _medication records_, _diagnostic reports_, etc. _HealthCards_ will leverage industry standards for terminology (e.g., [LOINC](https://loinc.org) and [SNOMED CT](https://www.snomed.org)) and interoperability (e.g., [FHIR](https://www.hl7.org/fhir/resourcelist.html)). A HealthCard can be _self-reported_, captured from a _personal health device_ (e.g., a health bracelet), or the result of a service provided by a _Healthcare Provider_ (e.g., an examination, lab-test, prescription order, surgery result, etc.). Over time, the collection of _HealthCards_ provide a comprehensive _Personal Health Record_ that is completely under my control. _(NOTE: The initial prototype will only support a very simplistic implementation of HealthCards.)_
* _**Market App**_ -- This app provides a _public marketplace_ where _Health Care Providers_ can _**offer**_ healthcare services. Each _offer_ specifies the _terms_ under which people can avail themselves of that service. These _terms_ can include a list of the exact types of _personal health observations_ the _Healthcare Provider_ may need in order to deliver the service.  As an overly simplistic example, an _Activity Recommendations Service Offer_ could specify that it will recommend the number of _daily steps_ a person should take, provided they are willing to share their _age_, _weight_, and _gender_. Each Marketplace instance (DHT) can specify a set of principles that all providers in that marketplace are committed to following (enforced by the _membrane function_ that allows agents to join the marketplace). Potential healthcare consumers can search for marketplaces whose principles align with their personal values and then search within that marketplace for services they feel may benefit them. If they find an _offer_ for a _service_ they want under _acceptable terms_, they can choose to _accept_ the _offer_.  
* _**Health Service Delivery App (hsd)**_ -- _Accepting_ an offer results in a new instance of the _Health Service Delivery App_ being created for which only the person who accepted the offer and the Healthcare Provider that posted the offer are added as members. The _hsd_ serves as a private channel between the two parties. Both the _agreement_ (which includes a reference to the _offer_ on which the _agreement_ was based) and the _requests_ and _responses_ made by either party, are recorded in the DHT for this app instance. The app will automatically check all _requests_ by a _Healthcare Provider_  for _Personal Health Information_. If any type of information is requested that does not conform to the types of information listed in the _offer_ bound to the _agreement_ for this _hsd_ app instance, the request is  automatically rejected (and both the _response_ and the _rejection_ recorded in the _hsd's_ DHT). Otherwise, the requested information is retrieved from the _Personal Health Record_ and returned to the provider. The provider can then analyze the retrieved information and make a _recommendation_ back to the person. This _recommendation_ is itself an _observation_ that may be recorded in the person's _Personal Health Record_. Recording all _requests_ and _responses_ in the DHT provides a non-forgeable, immutable, non-repudiable audit trail.  
* _**Provider App (hpa)**_ -- This type of app is intended to provide a _holochain-native application_ for use by _Healthcare Providers_. It is included for completeness and to indicate a potential future direction. However, use of such an app is NOT a pre-requisite for a _Healthcare Provider_ to participate in the _Empowered Health Ecosystem_. It is expected that most _providers_ already have their own _Electronic Medical Record_ (EMR) or _Electronic Health Record_ (EHR) systems. To require them to adopt a pure _holochain-native_ application architecture for their internal systems would pose a significant barrier to entry. Instead, an API-based approach will be followed initially. To participate in the _Empowered Health Ecosystem_, _Healthcare Providers_ will need to provision some _nodes_ that are configured to _join_ _Market App_ and/or _Health Service Delivery_ app instances. Mapping to/from the _Healthcare Providers_ internal systems and the _holo-health_ applications will be the _Healthcare Providers_ responsibility.  

It is worth noting that this _application architecture_ creates possibilities for profoundly different information sharing ecosystems. Consider, for example, that **under the right _agreements_ _healthcare providers_ need never persistently store _Electronic Medical Records_ about individuals in their own internal systems**. Instead they can retrieve information about a patient from the patient's own _PHR_ whenever needed to, say, make a diagnosis, issue a medication order, etc. Not storing such information (which is considered _Protected Health Information_ -- _PHI_ -- in HIPAA/HITECH regulations) in their own systems represents a huge reduction in the risk of data exposure which can translate to significant cost-savings. Furthermore, this architecture enables better health outcomes, because the PHR provides a much more holistic and complete view of the patient's medical history, (because it includes information from multiple providers). 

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