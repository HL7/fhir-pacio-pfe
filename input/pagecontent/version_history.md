This page details changes made in newer versions of the PACIO Personal Functioning and Engagement (PFE) Implementation Guide.

### STU3 Publication (version 3.0.0)

#### What's new in Version 3.0.0

* Add [Personal Functioning and Engagement Nutrition Intake Profile](StructureDefinition-pfe-nutrition-intake.html) and [Personal Functioning and Engagement Nutrition Product Profile](StructureDefinition-pfe-nutrition-product.html).

The following changes were made as a result of comments received in the 3.0.0-ballot.

#### Non-Compatible Changes

* [FHIR-60055](https://jira.hl7.org/browse/FHIR-60055): Align the [PFE Device Request Profile](StructureDefinition-pfe-device-request.html) with the new US Core DeviceRequest Profile in US Core v10.0.0-ballot.

#### Compatible, Substantive Changes

* [FHIR-59667](https://jira.hl7.org/browse/FHIR-59667): Remove the PFE Device Type ValueSet, restore the base FHIR bindings for the DeviceRequest code and parameter code, and add device coding guidance. See the [Device Request Profile](StructureDefinition-pfe-device-request.html).
* [FHIR-59666](https://jira.hl7.org/browse/FHIR-59666): Fix the survey category to the `survey` code and remove the PFE Survey Category ValueSet. See the [Single Observation Profile](StructureDefinition-pfe-observation-single.html) and [Collection Profile](StructureDefinition-pfe-collection.html).
* [FHIR-59510](https://jira.hl7.org/browse/FHIR-59510): Clarify the Must Support and `hasMember` guidance and remove redundant guidance on `dataAbsentReason`. See the [Collection Profile](StructureDefinition-pfe-collection.html).
* [FHIR-59018](https://jira.hl7.org/browse/FHIR-59018): Add the PFE Diagnostic Report Note Exchange profile to the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-58812](https://jira.hl7.org/browse/FHIR-58812): List `Device.patient` under Must Support in the [Device Profile](StructureDefinition-pfe-device.html).
* [FHIR-58761](https://jira.hl7.org/browse/FHIR-58761): Tag narrative conformance statements and publish a [Conformance Statement Summary](formal_specification.html#conformance-statement-summary) and a [Requirements resource](Requirements-fromNarrative.html).
* [FHIR-58746](https://jira.hl7.org/browse/FHIR-58746): Add the [PFE Nutrition Intake Profile](StructureDefinition-pfe-nutrition-intake.html) and [PFE Nutrition Product Profile](StructureDefinition-pfe-nutrition-product.html) using the FHIR R5 cross-version extensions for R4.

#### Non-Substantive Changes

* [FHIR-59230](https://jira.hl7.org/browse/FHIR-59230): Bind the [AssistanceRequired extension](StructureDefinition-assistance-required.html) directly to the LOINC answer list LL4309-2 and remove the local PFE Assistance Required ValueSet.
* [FHIR-59020](https://jira.hl7.org/browse/FHIR-59020): Remove relationship wording and the Group reference target from the [Additional Requester extension](StructureDefinition-pfe-device-request-additional-requester.html), and add CareTeam requester examples.
* [FHIR-59017](https://jira.hl7.org/browse/FHIR-59017): Correct the supported profile versions in the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-58813](https://jira.hl7.org/browse/FHIR-58813): Identify the base FHIR DeviceRequest resource and correct the name in the mandatory data elements guidance for the [Device Request Profile](StructureDefinition-pfe-device-request.html).
* [FHIR-58764](https://jira.hl7.org/browse/FHIR-58764): Align the [STU3 ballot](#stu3-ballot-version-300-ballot) version-history format with the STU2 publication.
* [FHIR-58763](https://jira.hl7.org/browse/FHIR-58763): Capitalize conformance keywords in the [Formal Specification](formal_specification.html).
* [FHIR-58762](https://jira.hl7.org/browse/FHIR-58762): Remove the Table of Contents from the top-level menu.
* [FHIR-58760](https://jira.hl7.org/browse/FHIR-58760): Add a [Credits section](index.html#credits) to the home page.
* [FHIR-58759](https://jira.hl7.org/browse/FHIR-58759): Set the standards status of IG pages to Trial Use.
* [FHIR-48279](https://jira.hl7.org/browse/FHIR-48279): Revise the [Device Request Profile](StructureDefinition-pfe-device-request.html) examples to show how devices support functioning and participation.
* [FHIR-46759](https://jira.hl7.org/browse/FHIR-46759): Add previous, bottom, and next navigation controls to guide pages.

### STU3 Ballot (version 3.0.0-ballot)

#### What's new in Version 3.0.0-ballot

* Add [Personal Functioning and Engagement Device Profile](StructureDefinition-pfe-device.html)
* Add [Personal Functioning and Engagement Device Request Profile](StructureDefinition-pfe-device-request.html)

The following changes were made for the 3.0.0-ballot.

#### Non-Compatible Changes
* [FHIR-57636](https://jira.hl7.org/browse/FHIR-57636): Create a value set for LOINC LL4309-2. 
* [FHIR-57553](https://jira.hl7.org/browse/FHIR-57553): Align CapabilityStatement interactions with US Core. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-55942](https://jira.hl7.org/browse/FHIR-55942): Replace deprecated LOINC codes 89408-9 and 89411-3. See the [Products and Technology ValueSet](ValueSet-pfe-products-and-technology-vs.html).
* [FHIR-55941](https://jira.hl7.org/browse/FHIR-55941): Remove discouraged LOINC code 93417-4. See the [Panel ValueSet](ValueSet-pfe-panel-vs.html).
* [FHIR-55644](https://jira.hl7.org/browse/FHIR-55644): Add the LOINC-ICF ConceptMap. See [ICF domain categorization](formal_specification.html#use-of-conceptmap-for-icf-domain-categorization).
* [FHIR-53769](https://jira.hl7.org/browse/FHIR-53769): Add the Patient resource to the CapabilityStatement. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-53765](https://jira.hl7.org/browse/FHIR-53765): Remove blank spaces from search parameter names. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).

#### Compatible, Substantive Changes
* [FHIR-57523](https://jira.hl7.org/browse/FHIR-57523): Align CapabilityStatement search requirements with US Core. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-57457](https://jira.hl7.org/browse/FHIR-57457): Remove the subject search parameter. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-55924](https://jira.hl7.org/browse/FHIR-55924): Remove deprecated codes from the Mental Functions ValueSet. See the [Mental Functions ValueSet](ValueSet-pfe-mental-functions-vs.html).
* [FHIR-53762](https://jira.hl7.org/browse/FHIR-53762): Remove the Condition.status search parameter. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-51462](https://jira.hl7.org/browse/FHIR-51462): Support multiple US Core versions. See [Dependencies](formal_specification.html#dependencies).

#### Non-Substantive Changes
* [FHIR-57551](https://jira.hl7.org/browse/FHIR-57551): Remove optional expected searchInclude and searchRevInclude requirements. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-57550](https://jira.hl7.org/browse/FHIR-57550): Remove optional expected Conditional Create, Update, and Delete requirements. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-57519](https://jira.hl7.org/browse/FHIR-57519): Sort CapabilityStatement resources alphabetically. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).
* [FHIR-57462](https://jira.hl7.org/browse/FHIR-57462): Use US Core search parameters. See the [CapabilityStatement](CapabilityStatement-pacio-pfe-cap.html).

### STU2 Publication (version 2.0.0)
The following changes were made as a result of comments received in the 2.0.0-ballot

#### Non-Compatible Changes
* [FHIR-38267](https://jira.hl7.org/browse/FHIR-38267): Remove unnecessary PFE Functioning Label code system
* [FHIR-38307](https://jira.hl7.org/browse/FHIR-38307): Replace PFE Category code system with a link to the ICF code system in THO

#### Compatible, Substantive Changes
* [FHIR-38308](https://jira.hl7.org/browse/FHIR-38308): For Observation profiles, link method data element to SDOH Observation Method value set
* [FHIR-38309](https://jira.hl7.org/browse/FHIR-38309): Add Must support flag to Method data element in Observation profiles
* [FHIR-47497](https://jira.hl7.org/browse/FHIR-47497): Add Must support flag to Goal.expressedBy

#### Non-Substantive Changes
* [FHIR-38054](https://jira.hl7.org/browse/FHIR-38054): Explain the process for categorizing observation codes with ICF
* [FHIR-47495](https://jira.hl7.org/browse/FHIR-47495): Replace blurry image
* [FHIR-47552](https://jira.hl7.org/browse/FHIR-47552): Use correct link for US Core version 6.1.0
* [FHIR-47553](https://jira.hl7.org/browse/FHIR-47553): Fix casing for conformance language
* [FHIR-47573](https://jira.hl7.org/browse/FHIR-47573): Add plain language summary
* [FHIR-48906](https://jira.hl7.org/browse/FHIR-48906): Add supporting narrative content for PFE Nutrition Order Profile
* [FHIR-48907](https://jira.hl7.org/browse/FHIR-48907): Add supporting narrative content for PFE Goal Profile
* [FHIR-48908](https://jira.hl7.org/browse/FHIR-48908): Add supporting narrative content for PFE Encounter Diagnosis Profile Profile
* [FHIR-48909](https://jira.hl7.org/browse/FHIR-48909): Add supporting narrative content for PFE Condition Problems and Health Concerns Profile Profile
