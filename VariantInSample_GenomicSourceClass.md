# VariantInSample_GenomicSourceClass

## Concept

| Attribute               | Value                                                                            |
|:------------------------|:---------------------------------------------------------------------------------|
| ObjectClass             | VariantInSample                                                                  |
| ObjectProperty          | GenomicSourceClass                                                               |
| DataElementConcept      | VariantInSample_GenomicSourceClass                                               |
| ObjectPropertyLabelEN   | Genomic Source Class                                                             |
| ObjectPropertyLabelFR   | Genomic Source Class                                                             |
| DataElementConceptDefEN | Classe génomique du variant (par exemple: constitutionel, somatique et prénatal) |
| DataElementConceptDefFR | Genomic class of the variant (eg: germline, somatic, and prenatal)               |

## Specifications

| Attribute              | Value     |
|:-----------------------|:----------|
| FormatConceptualDomain | String    |
| Required               | mandatory |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    | Somatic |

## ConceptualDomain

| ValueMeaning    | LabelValueMeaning      |
|:----------------|:-----------------------|
| LOINC:LA6683-2  | Germline               |
| LOINC:LA6684-0  | Somatic                |
| LOINC:LA10429-1 | Prenatal               |
| LOINC:LA18197-6 | Unknown genomic origin |
