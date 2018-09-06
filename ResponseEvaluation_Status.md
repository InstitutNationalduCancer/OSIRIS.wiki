# ResponseEvaluation_Status

## Concept

| Attribute               | Value                                  |
|:------------------------|:---------------------------------------|
| ObjectClass             | ResponseEvaluation                     |
| ObjectProperty          | Status                                 |
| DataElementConcept      | ResponseEvaluation_Status              |
| ObjectPropertyLabelEN   | Status                                 |
| ObjectPropertyLabelFR   | Statut de l'évaluation de la réponse   |
| DataElementConceptDefEN | Evaluation de la réponse au traitement |
| DataElementConceptDefFR | Assessment of treatment response       |

## Specifications

| Attribute              | Value                           |
|:-----------------------|:--------------------------------|
| FormatConceptualDomain | String                          |
| Required               | mandatory if ObjectClass is set |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    |         |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning   |
|:---------------|:--------------------|
| RECIST:CR      | Complete Response   |
| RECIST:PR      | Partial Response    |
| RECIST:SD      | Stable disease      |
| RECIST:PD      | Progressive Disease |
| UMLS:C0439673  | Unknown             |
