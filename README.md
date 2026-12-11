# Project 17 — Family Tree (Genealogy) Ontology

An OWL ontology for a four-generation family tree. It models parentage, ancestry, marriage, siblings, birthplaces, and biographical details. HermiT derives relationships and class memberships from the recorded facts.

## Deliverables

- [FamilyTreeupdated.owl](FamilyTreeupdated.owl) — final ontology in RDF/XML
- [DOC.pdf](DOC.pdf) — four-page project report covering the model, reasoning, queries, and OntoGraf
- [Requirements - Submitted](Requirements%20-%20Submitted/) — assessment evidence organized by rubric item
- [outputs](outputs/) — supporting files and screenshots from the team

**Ontology IRI** `http://www.semanticweb.org/team/ontologies/2026/family-tree`

## Assessment evidence

| Requirement | Evidence |
| --- | --- |
| 1. Classes | [Class hierarchy and disjointness](Requirements%20-%20Submitted/1/) |
| 2. Object properties | [Property tree, domains, ranges, and the `hasParent` / `hasChild` inverse pair](Requirements%20-%20Submitted/2/) |
| 3. Data properties | [Data property list and datatype ranges](Requirements%20-%20Submitted/3/) |
| 4. Individuals | [Named individuals and property assertions](Requirements%20-%20Submitted/4/) |
| 5. Restrictions | [Class descriptions and restrictions](Requirements%20-%20Submitted/5/) |
| 6. Reasoner and DL Query | [HermiT consistency check and two DL queries](Requirements%20-%20Submitted/6/), including [Zain’s inferred relationships highlighted in yellow](Requirements%20-%20Submitted/6/06-03-Zain-inferred-ancestors-highlighted.jpg) |
| 7. SPARQL | [Query files, result tables, and screenshots](Requirements%20-%20Submitted/7/) |
| 8. Property characteristics | [Functional, transitive, and symmetric properties](Requirements%20-%20Submitted/8/) |
| 9. Ontology visualization | [OntoGraf views of classes, relationships, and individuals](Requirements%20-%20Submitted/9/) |

## Reproduce the queries

Open [FamilyTreeupdated.owl](FamilyTreeupdated.owl) in **Protégé Desktop 5.6.9**. Select **HermiT 1.4.3.456** under **Reasoner**, then choose **Start reasoner**. In **DL Query**, select **Instances**, enter each expression, and click **Execute**.

| DL expression | Result |
| --- | --- |
| `:ParentWithTwoChildren` | Six people inferred to have at least two distinct children |
| `inverse :hasAncestor value :Zain` | Six ancestors of Zain, including Hassan through transitive ancestry |

In the **SPARQL Query** tab (SPARQL Query Plugin 3.0.0), run each query against the same ontology.

| SPARQL query | Result |
| --- | --- |
| [Family members born before 1980](Requirements%20-%20Submitted/7/07-01-born-before-1980.rq) | [Five people with birth years and cities](Requirements%20-%20Submitted/7/07-01-born-before-1980-results.txt). Uses `FILTER`. |
| [Omar’s grandchildren](Requirements%20-%20Submitted/7/07-02-grandchildren-of-Omar.rq) | [Nour and Zain](Requirements%20-%20Submitted/7/07-02-grandchildren-of-Omar-results.txt) |
