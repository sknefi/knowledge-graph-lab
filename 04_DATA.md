# 4. Data and Knowledge Graph

## Source

[data.ttl](data.ttl) contains **407 RDF triples describing 58 objects**, generated with LLM assistance using [our ontology](ontology.ttl).

All people, organizations, postings, courses, prices, salaries, and web addresses are fictional. The links to ESCO skills point to real ESCO identifiers.

## Contents

| Type | Count |
| --- | --- |
| Candidates | 3 |
| Skills | 20, of which 9 are linked to ESCO skills |
| Job postings | 20 |
| Courses | 8 |
| Organizations | 7: 5 companies and 3 course providers, with one organization in both roles |

The postings cover development, testing, systems administration, cloud, security, and analytics. QualityBridge Labs is both an employer and a course provider.

## Data Rules

- Skill identifiers are shared across candidates, postings, and courses.
- Listed job skills are mandatory and have no proficiency levels.
- Course prices are in EUR; durations are in hours.
- Salaries are gross monthly amounts in EUR, between 1,600 and 3,600. Each posting has one salary.
- Each posting has one work mode: `remote`, `hybrid`, or `on-site`.
- Each posting has one employer, and each course has one provider.
- Skills with an ESCO counterpart link to it with `skos:exactMatch`, or with `skos:broadMatch` when ESCO only has a broader skill. The [vocabulary research](03_VOCABULARY_RESEARCH.md) explains the choice.
- The data includes a free course, courses with no benefit for some candidates, and postings that no single course can make accessible.

## Example

Alex Morgan has SQL, Git, HTML, and CSS. Alex already meets the skill requirements of `job-01` and `job-05`.

Python Backend Development teaches Python and REST APIs. It makes **three additional postings** accessible: `job-02`, `job-04`, and `job-20`. The two previously qualifying postings are not counted again.

Salaries can change the picture. Java Backend Development makes only one additional posting accessible to Alex, `job-03`, but it pays 3,300 EUR, more than the 2,867 EUR average of the three postings unlocked by Python Backend Development.

The data uses all **7 classes and 12 properties**. The HermiT reasoner found the ontology and data together logically consistent.
