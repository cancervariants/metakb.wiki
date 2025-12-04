## Home

https://github.com/GenomicMedLab/fda_pediatric_oncology_drug_approvals

## Process

Aspirational -- some of this is currently manual

<img width="1070" height="611" alt="Screenshot 2025-10-09 at 8 32 48 PM" src="https://github.com/user-attachments/assets/16f383f6-ed35-45a2-9240-91d78478896e" />

## Normalized CDM

```json
{
  "id": "fda_poda.statement:1",
  "type": "Statement",
  "description": "27,Trametinib [Mekinist],kinase inhibitor,\"MAP2K1 (MEK1), MAP2K2 (MEK2)\",\"In combination with dabrafenib, for the treatment of pediatric patients 1 year of age and older with low-grade glioma (LGG) with a BRAF V600E mutation who require systemic therapy\",1 year and older,2023-03-16,Supplemental / [Initial U.S. Approval:05-29-2013],NCT02684058,Trametinib (Mekinist) for oral solution also approved ",
  "specifiedBy": {
    "id": "TODO method?",
    "type": "Method",
    "name": "how fda does its job",
    "methodType": "idk",
    "reportedIn": {
      "type": "Document",
      "name": "da document",
      "title": "idk",
      "doi": "idk",
      "pmid": 12345
    }
  },
  "reportedIn": [
    {
      "id": "da source",
      "type": "Document",
      "name": "da name",
      "title": "da title",
      "pmid": 99999
    }
  ],
  "proposition": {
    "type": "VariantTherapeuticResponseProposition",
    "predicate": "sensitivity",
    "description": "In combination with dabrafenib, for the treatment of adult and pediatric patients 1 year of age and older with unresectable or metastatic solid tumors with BRAF V600E mutation who have progressed following prior treatment and have no satisfactory alternative treatment options",
    "geneContextQualifier": {
      "conceptType": "Gene",
      "name": "BRAF",
      "id": "fda_poda.gene:BRAF",
      "mappings": [
        {
          "extensions": [
            {
              "name": "vicc_normalizer_priority",
              "value": true
            }
          ],
          "coding": {
            "id": "hgnc:1097",
            "name": "BRAF",
            "system": "https://www.genenames.org/data/gene-symbol-report/#!/hgnc_id/",
            "code": "HGNC:1097"
          },
          "relation": "exactMatch"
        }
      ]
    },
    "objectTherapeutic": {
      "id": "fda_poda.combo_drug:dabrafenib+trametinib",
      "therapies": [
        {
          "id": "fda_poda.drug:trametinib",
          "conceptType": "Therapy",
          "name": "Trametinib",
          "extensions": [
            {
              "name": "trade_names",
              "value": ["Mekinist"]
            }
          ],
          "mappings": [
            {
              "extensions": [
                {
                  "name": "vicc_normalizer_priority",
                  "value": true
                }
              ],
              "coding": {
                "id": "rxcui:1425098",
                "name": "trametinib dimethyl sulfoxide",
                "system": "https://mor.nlm.nih.gov/RxNav/search?searchBy=RXCUI&searchTerm=",
                "code": "1425098"
              }
            }
          ]
        },
        {
          "id": "fda_poda.drug:dabrafenib",
          "conceptType": "Therapy",
          "name": "Dabrafenib",
          "mappings": [
            {
              "extensions": [
                {
                  "name": "vicc_normalizer_priority",
                  "value": true
                }
              ],
              "coding": {
                "id": "rxcui:1424911",
                "name": "dabrafenib",
                "system": "https://mor.nlm.nih.gov/RxNav/search?searchBy=RXCUI&searchTerm=",
                "code": "1424911"
              }
            }
          ]
        }
      ],
      "membershipOperator": "AND"
    },
    "conditionQualifier": {
      "id": "fda_poda.tumor:low-grade glioma",
      "conceptType": "Disease",
      "name": "low-grade glioma",
      "extensions": [
        {
          "name": "aliases",
          "value": ["LGG"]
        }
      ],
      "mappings": [
        {
          "extensions": [
            {
              "name": "vicc_normalizer_priority",
              "value": true
            }
          ],
          "coding": {
            "id": "ncit:C132067",
            "name": "Low Grade Glioma",
            "system": "https://ncit.nci.nih.gov/ncitbrowser/ConceptReport.jsp?dictionary=NCI_Thesaurus&code=",
            "code": "C132067"
          }
        }
      ]
    },
    "subjectVariant": {
      "id": "fda_poda.variant:braf v600e",
      "type": "CategoricalVariant",
      "name": "BRAF V600E",
      "constraints": [
        {
          "type": "DefiningAlleleConstraint",
          "allele": {
            "id": "ga4gh:VA.j4XnsLZcdzDIYa5pvvXM7t1wn9OITr0L",
            "type": "Allele",
            "name": "V600E",
            "digest": "j4XnsLZcdzDIYa5pvvXM7t1wn9OITr0L",
            "location": {
              "id": "ga4gh:SL.t-3DrWALhgLdXHsupI-e-M00aL3HgK3y",
              "type": "SequenceLocation",
              "digest": "t-3DrWALhgLdXHsupI-e-M00aL3HgK3y",
              "sequenceReference": {
                "type": "SequenceReference",
                "refgetAccession": "SQ.cQvw4UsHHRRlogxbWCB8W-mKD4AraM9y"
              },
              "start": 599,
              "end": 600,
              "sequence": "V"
            },
            "state": {
              "type": "LiteralSequenceExpression",
              "sequence": "E"
            }
          }
        }
      ]
    }
  },
  "direction": "supports",
  "strength": { "name": "I'm really out of my depth here" }
}
```