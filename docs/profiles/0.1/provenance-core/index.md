---
title: ARC Provenance Core
---


# ARC Provenance Core

* Version: 0.1
* Permalink: <https://w3id.org/arc/ro-crate/provenance-core/0.1>
* Authors: [ARC RO-Crate community](https://nfdi4plants.github.io/arc-ro-crate-profile/#authors)
* License: [MIT License](https://mit-license.org/)
* Example conforming crate: [ro-crate-metadata.json](https://nfdi4plants.github.io/arc-ro-crate-profile/examples/provenance-core/ro-crate-metadata.json)
* Profile Crate: [ro-crate-metadata.json](ro-crate-metadata.json)
* Extends:
  - [RO-Crate 1.2 specification](https://w3id.org/ro/crate/1.2)
* JSON-LD context: <https://www.researchobject.org/ro-terms/arc/context.jsonld>
* Vocabulary terms:  <https://w3id.org/ro/terms/arc#>

This profile uses terminology from the [RO-Crate 1.2 specification](https://w3id.org/ro/crate/1.2), and [extends it](https://www.researchobject.org/ro-crate/specification/1.2/appendix/jsonld.html#extending-ro-crate) with additional terms from the [ARC](https://github.com/ResearchObject/ro-terms/tree/master/arc) ro-terms and [Bioschemas](https://bioschemas.org/) namespace.

* **Table of contents**
  * [Overview](#overview)
  * [Example ro-crate-metadata.json](#example-metadata-file-ro-crate-metadatajson)
  * [Requirements](#requirements)
    * [Dataset](#dataset)
    * [LabProcess](#labprocess)
    * [LabProtocol](#labprotocol)
    * [Sample](#sample)
    * [Data](#data)
  * [Processes as graph edges](#processes-as-graph-edges)
  * [Data Fragment-level annotation](#data-fragment-level-annotation)


## Overview

The aim of the profile is to capture the provenance of experimental and computational processes in a structured way, focusing on the separation between the planned protocol and its execution, the process. With each process stating its input and output, the profile allows to build a process graph that can be used to trace back the origin of data files and samples.

The profile relies on types from [Bioschemas](https://bioschemas.org/) types:
  
**LabProtocol** - A child of [HowTo](https://schema.org/HowTo) to make it clearer that it is intended to specifically describe the planned instructions for upcoming lab processes.

**LabProcess** - A child of [Action](https://schema.org/Action), to specifically describe the details and outcomes of an executed LabProtocol.
Thereby separating the "what was planned" and "what happened" between LabProtocol and LabProcess respectively.
A working group is working on the new type and adaptations of existing types.

The following graph summarizes the Provenance Core model in terms of [Bioschemas](https://bioschemas.org/)/[Schema.org](https://schema.org/) vocabulary:

```mermaid
flowchart TD

dataset[Dataset]

Process[LabProcess]

Protocol[LabProtocol]

Sample[Sample]

DataFile[File]


prop[PropertyValue]

dataset --hasPart----> DataFile
dataset --mentions--> Process

Process --"result"---> DataFile
Process --"object"---> DataFile
Process --"result"--> Sample
Process --"object"--> Sample
Process --executesLabProtocol--> Protocol
Process --parameterValue---> prop

Sample --additionalProperty--> prop

Protocol --labEquipment---> prop
Protocol --reagent---> prop

```


## Example Metadata File (`ro-crate-metadata.json`)

* [ro-crate-metadata.json](https://nfdi4plants.github.io/arc-ro-crate-profile/examples/provenance-core/ro-crate-metadata.json)
<!-- * [ro-crate-preview.html](https://nfdi4plants.github.io/arc-ro-crate-profile/examples/provenance-core/ro-crate-preview.html) -->

<!-- Remember to update above as well as below! -->

```json
{
  "@context": [
    "https://w3id.org/ro/crate/1.2/context",
    {
      "Sample": "https://bioschemas.org/Sample",
      "LabProtocol": "https://bioschemas.org/LabProtocol",
      "LabProcess": "https://bioschemas.org/LabProcess",
      "computationalTool": "https://bioschemas.org/properties/computationalTool",
      "labEquipment": "https://bioschemas.org/properties/labEquipment",
      "reagent": "https://bioschemas.org/properties/reagent",
      "intendedUse": "https://bioschemas.org/properties/intendedUse",
      "executesLabProtocol": "https://bioschemas.org/properties/executesLabProtocol",
      "parameterValue": "https://bioschemas.org/properties/parameterValue",
      "columnIndex": "https://w3id.org/ro/terms/arc#columnIndex"
    }
  ],
  "@graph": [
    {
      "@id": "datafile.wiff",
      "@type": "File",
      "name": "datafile.wiff"
    },
    {
      "@id": "#CharacteristicValue_organism_Arabidopsis_thaliana",
      "@type": "PropertyValue",
      "additionalType": "CharacteristicValue",
      "name": "organism",
      "value": "Arabidopsis thaliana",
      "propertyID": "https://bioregistry.io/OBI:0100026",
      "valueReference": "http://purl.obolibrary.org/obo/NCBITAXON_3702"
    },
    {
      "@id": "#Material_MyObservable",
      "@type": "Sample",
      "additionalType": "Material",
      "name": "MyObservable",
      "additionalProperty": {
        "@id": "#CharacteristicValue_organism_Arabidopsis_thaliana"
      }
    },
    {
      "@id": "#Sample_MySample",
      "@type": "Sample",
      "additionalType": "Sample",
      "name": "MySample"
    },
    {
      "@id": "#CharacteristicValue_Temperature_25",
      "@type": "PropertyValue",
      "additionalType": "CharacteristicValue",
      "name": "Temperature",
      "value": "25",
      "propertyID": "https://bioregistry.io/NCIT:C25206",
      "unitCode": "http://purl.obolibrary.org/obo/UO_0000027",
      "unitText": "degree Celsius"
    },
    {
      "@id": "#Process_Preparation",
      "@type": "LabProcess",
      "name": "Preparation",
      "object": {
        "@id": "#Material_MyObservable"
      },
      "result": {
        "@id": "#Sample_MySample"
      },
      "parameterValue": {
        "@id": "#CharacteristicValue_Temperature_25"
      }
    },
    {
      "@id": "#Process_Measurement",
      "@type": "LabProcess",
      "name": "Measurement",
      "object": {
        "@id": "#Sample_MySample"
      },
      "result": {
        "@id": "datafile.wiff"
      }
    },
    {
      "@id": "LICENSE",
      "@type": "CreativeWork",
      "text": "ALL RIGHTS RESERVED BY THE AUTHORS"
    },
    {
      "@id": "./",
      "@type": "Dataset",
      "description": "An example of a ROCrate with a core process model, including preparation and measurement processes.",
      "name": "Experimental ARC Provenance Core Example",
      "hasPart": {
        "@id": "datafile.wiff"
      },
      "mentions": [
        {
          "@id": "#Process_Preparation"
        },
        {
          "@id": "#Process_Measurement"
        }
      ],
      "dateCreated": "2026-06-24T23:04:48.2431278",
      "license": {
        "@id": "LICENSE"
      },
      "conformsTo": {
        "@id": "https://w3id.org/arc/ro-crate/provenance-core/0.1"
      }
    },
    {
      "@id": "ro-crate-metadata.json",
      "@type": "CreativeWork",
      "conformsTo": {
        "@id": "https://w3id.org/ro/crate/1.2"
      },
      "about": {
        "@id": "./"
      }
    },
    {
      "@id": "https://w3id.org/arc/ro-crate/provenance-core/0.1",
      "@type": [
        "CreativeWork",
        "Profile"
      ],
      "name": "Provenance Core Profile",
      "version": "0.1"
    }
  ]
}
```


## Requirements

### Dataset

[schema.org/Dataset](https://schema.org/Dataset) containing and contexualizing the processes.

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|According to ROCrate specification.|
|@type|MUST|[Text](https://schema.org/Text)|MUST be '[schema.org/Dataset](https://schema.org/Dataset)'|
|mentions|SHOULD|[bioschemas.org/LabProcess](#labprocess)|The processes described here and possibly leading up to the files grouped in this dataset.|
|about|COULD|[bioschemas.org/LabProcess](#labprocess)|Processes can optionally be referenced here in addition to `mentions` for backwards compatibility.|
|hasPart|COULD|[File](https://schema.org/MediaObject)|Data files resulting from the process sequence.|

`mentions` may also reference contextual entities other than processes. Consumers MUST NOT assume that `mentions` and `about` are both present or contain the same entities.

### LabProcess

Has the new Bioschemas DRAFT [bioschemas.org/LabProcess](https://bioschemas.org/LabProcess) type and maps to the [ISA-JSON Process](https://isa-specs.readthedocs.io/en/latest/isajson.html#process-schema-json)

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Could identify the process using the isa metadata filename and the protocol reference or process name.|
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[bioschemas.org/LabProcess](https://bioschemas.org/LabProcess)'|
|name|MUST|[Text](https://schema.org/Text)| -|
|object|SHOULD|[bioschemas.org/Sample](#sample) or [File](https://schema.org/MediaObject)|The inputs of the process.|
|result|SHOULD|[bioschemas.org/Sample](#sample) or [File](https://schema.org/MediaObject)|The outputs of the process.|
|executesLabProtocol|SHOULD|[bioschemas.org/LabProtocol](https://bioschemas.org/LabProtocol)|The protocol executed|
|parameterValue|SHOULD|[schema.org/PropertyValue](https://schema.org/PropertyValue) ([Parameter](#propertyvalue))|A parameter value of the experimental process, usually a key-value pair using ontology terms|

### LabProtocol

Is based on the Bioschemas [bioschemas.org/LabProtocol](https://bioschemas.org/LabProtocol) type and maps to the [ISA-JSON Protocol](https://isa-specs.readthedocs.io/en/latest/isajson.html#protocol-schema-json)  

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Could be the url pointing to the protocol resource.|
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[bioschemas.org/LabProtocol](https://bioschemas.org/LabProtocol)'|
|description|SHOULD|[Text](https://schema.org/Text)|A short description of the protocol (e.g. an abstract)|
|intendedUse|SHOULD|[schema.org/DefinedTerm](#definedterm) or [Text](https://schema.org/Text) or [URL](https://schema.org/URL)|The protocol type as an ontology term|
|name|SHOULD|[Text](https://schema.org/Text)|Main title of the LabProtocol.|
|computationalTool|COULD|[schema.org/DefinedTerm](#definedterm) or [schema.org/PropertyValue](https://schema.org/PropertyValue) ([Component](#propertyvalue)) or [schema.org/SoftwareApplication](https://schema.org/SoftwareApplication)|Software or tool used as part of the lab protocol to complete a part of it.|
|labEquipment|COULD|[schema.org/DefinedTerm](#definedterm) or [schema.org/PropertyValue](https://schema.org/PropertyValue) ([Component](#propertyvalue)) or [Text](https://schema.org/Text) or [URL](https://schema.org/URL)|For LabProtocols it would be a laboratory equipment use by a person to follow one or more steps described in this LabProtocol.|
|reagent|COULD|[schema.org/BioChemEntity](https://schema.org/BioChemEntity) or [schema.org/DefinedTerm](#definedterm) or [schema.org/PropertyValue](https://schema.org/PropertyValue) ([Component](#propertyvalue)) or [Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Reagents used in the protocol.|
|url|COULD|[URL](https://schema.org/URL)|Pointer to protocol resources external to the ISA-Tab that can be accessed by their Uniform Resource Identifier (URI).|
|version|COULD|[Number](https://schema.org/Number) or [Text](https://schema.org/Text)|An identifier for the version to ensure protocol tracking.|

### Sample

Is based on the Bioschemas [bioschemas.org/Sample](https://bioschemas.org/Sample) type, and represents the ISA-JSON [Sample](https://isa-specs.readthedocs.io/en/latest/isajson.html#sample-schema-json),
[Source](https://isa-specs.readthedocs.io/en/latest/isajson.html#source-schema-json) and [Material](https://isa-specs.readthedocs.io/en/latest/isajson.html#material-schema-json)

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Could be the unique sample name.|
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[bioschemas.org/Sample](https://bioschemas.org/Sample)'|
|name|MUST|[Text](https://schema.org/Text)|A name identifying the sample.|
|additionalProperty|SHOULD|[schema.org/PropertyValue](https://schema.org/PropertyValue) ([Characteristic](#propertyvalue) or [Factor](#propertyvalue))|characteristics or factors|

### Data

Describes and points to a Data file or a segment of a Data file (via [data fragment selectors](https://www.w3.org/TR/annotation-model/#fragment-selector)), and maps to the [ISA-JSON Data](https://isa-specs.readthedocs.io/en/latest/isajson.html#data-schema-json)

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Should be the path pointing to the file|
|@type |MUST|[Text](https://schema.org/Text)|MUST be 'File' or 'MediaObject'|
|name|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|The name of the file.|
|encodingFormat|COULD|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Media format as a MIME type|
|hasPart|COULD|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Data fragments of this Data object, described by [data fragment selectors](https://www.w3.org/TR/annotation-model/#fragment-selector). SHOULD not be used on data fragments.|
|usageInfo|COULD|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Description/specification of the [data fragment selector](https://www.w3.org/TR/annotation-model/#fragment-selector), if the object describes a data fragment and a selector is present in the path/`@id`. SHOULD only be used on data fragments.|

Entities referenced by an processes's [object](http://schema.org/object) or [result](http://schema.org/result) SHOULD be of type `File` (an RO-Crate alias for [MediaObject](http://schema.org/MediaObject)) for files, [Dataset](http://schema.org/Dataset) for directories and [Collection](http://schema.org/Collection) for [multi-file datasets](https://w3id.org/ro/wfrun/process/0.5#representing-multi-file-objects), but MAY be a [CreativeWork](http://schema.org/CreativeWork) for other types of data (e.g. an online database); they MAY be of type [PropertyValue](http://schema.org/PropertyValue) to capture numbers/strings that are not stored as files.

Data entities involved in an application's input and output SHOULD have an `@id` that reflects the original file or directory name as processed by the application, but MAY be renamed to avoid clashes with other entities in the crate. In this case, they SHOULD refer to the original name via [alternateName](http://schema.org/alternateName). This is particularly important to support reproducibility in cases where an application expects to find input in specific locations and with specific names (see the MIRAX example in [Representing multi-file objects](https://w3id.org/ro/wfrun/process/0.5#representing-multi-file-objects)).

### DefinedTerm

Single ontology term.

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)||
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[schema.org/DefinedTerm](https://schema.org/DefinedTerm)'|
|name|MUST|[Text](https://schema.org/Text)|The term name.|
|termCode|SHOULD|[Text](https://schema.org/Text)|The identifier within the ontology.|
|inDefinedTermSet|COULD|[URL](https://schema.org/URL) or [schema.org/DefinedTermSet](https://schema.org/DefinedTermSet)|Link to the ontology or object describing the ontology. In the latter case, the object MUST follow the [DefinedTermSet](#definedtermset) profile.|

### DefinedTermSet

An ontology, set of defined terms, or controlled vocabulary.

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)||
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[schema.org/DefinedTermSet](https://schema.org/DefinedTermSet)'|
|name|MUST|[Text](https://schema.org/Text)|Human-readable name of the ontology, controlled vocabulary, or other term set.|
|identifier|COULD|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Identifier of the term set, expressed as text or a URL.|

### PropertyValue

General profile for key-value pairs. It is based on [schema.org/PropertyValue](https://schema.org/PropertyValue).

| Property | Required | Expected Type | Description |
|----------|----------|---------------|-------------|
|@id|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)||
|@type |MUST|[Text](https://schema.org/Text)|MUST be '[schema.org/PropertyValue](https://schema.org/PropertyValue)'|
|name|MUST|[Text](https://schema.org/Text) or [URL](https://schema.org/URL)|Key name|
|value|SHOULD|[Text](https://schema.org/Text)|Value text or number|
|propertyID|SHOULD|[URL](https://schema.org/URL)|Key ontology reference|
|additionalType|Could|[Text](https://schema.org/Text)|Can be used to further clarify the type of this property|
|unitCode|COULD|[URL](https://schema.org/URL)|Unit ontology reference|
|unitText|COULD|[Text](https://schema.org/Text)|Unit name|
|valueReference|COULD|[URL](https://schema.org/URL)|Value ontology reference|


## Processes as graph edges


## Data Fragment-level annotation

<img alt="Data Fragment-level annotation diagram" src="../img/DFS-ISA.svg" width="800" />

```json
[
  {
    "@id": "raw_data1.wiff",
    "@type": "File",
    "name": "raw_data1.wiff"
  },
  {
    "@id": "raw_data2.wiff",
    "@type": "File",
    "name": "raw_data2.wiff"
  },
  {
    "@id": "processed_data.csv#col=1",
    "@type": "File",
    "name": "processed_data.csv#col=1",
    "encodingFormat": "text/csv",
    "usageInfo": "https://datatracker.ietf.org/doc/html/rfc7111"
  },
  {
    "@id": "processed_data.csv#col=2",
    "@type": "File",
    "name": "processed_data.csv#col=2",
    "encodingFormat": "text/csv",
    "usageInfo": "https://datatracker.ietf.org/doc/html/rfc7111"
  },
  {
    "@id": "#Process_DataProcessing_1",
    "@type": "LabProcess",
    "name": "DataProcessing_1",
    "object": {
      "@id": "raw_data1.wiff"
    },
    "result": {
      "@id": "processed_data.csv#col=1"
    }
  },
  {
    "@id": "#Process_DataProcessing_2",
    "@type": "LabProcess",
    "name": "DataProcessing_2",
    "object": {
      "@id": "raw_data2.wiff"
    },
    "result": {
      "@id": "processed_data.csv#col=2"
    }
  }
]
```

## Experimental process

```json
```


## Computational process


```json

```

## PropertyValue Annotations

```json

```
