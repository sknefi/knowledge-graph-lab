# 3. Existing Vocabularies

We searched for existing vocabularies covering our domain, decided what to reuse, and recorded how our own terms relate to the reused ones.

## How We Searched

We searched [Linked Open Vocabularies (LOV)](https://lov.linkeddata.es/), a catalogue of published RDF vocabularies, for the main concepts of our model. We then checked the most relevant results in their sources: the Schema.org term pages, the ESCO ontology as stored in LOV, and the [ESCO skill search](https://esco.ec.europa.eu/en/use-esco).

| LOV search | Relevant results |
| --- | --- |
| skill | `esco:Skill`, `schema:skills`, `coreo:Skill`, `cco:skill`, `dbpedia-owl:skills` |
| JobPosting, job offer | `schema:JobPosting`, `schema:hiringOrganization` |
| course | `schema:Course`, `teach:Course`, `aiiso:Course`, `vivo:Course` |
| essential skill | `esco:relatedEssentialSkill`, `esco:isEssentialSkillFor` |
| teaches | `aiiso:teaches`, `ov:teaches` |
| vacancy, competency | no relevant terms |

Schema.org and ESCO cover our domain best. The other results are specialised: for example, TEACH describes teaching materials for seminars and courses, and Core-o is a foundational competence ontology. They offer nothing our competency questions need.

## What We Found

| Source | Useful parts | Our decision |
| --- | --- | --- |
| **Schema.org** | [Person](https://schema.org/Person), [JobPosting](https://schema.org/JobPosting), [Course](https://schema.org/Course), and [Organization](https://schema.org/Organization) describe our objects. [skills](https://schema.org/skills), [teaches](https://schema.org/teaches), [hiringOrganization](https://schema.org/hiringOrganization), and [provider](https://schema.org/provider) describe our links. | Align our terms with Schema.org through subclass and subproperty links. |
| **[ESCO](https://esco.ec.europa.eu/en/use-esco)** | Standard identifiers for skills and occupations. | Link our skills to ESCO skills where a matching skill exists. Do not align our properties with ESCO properties. |
| **[SKOS](https://www.w3.org/TR/skos-primer/)** | Mapping properties such as `skos:exactMatch` and `skos:broadMatch`. | Use the mapping properties for the ESCO links. Skill hierarchies are not needed for our questions. |

## Decision: Keep Our Terms, Align Them, and Link Skills

Reuse can happen on three levels:

1. **Direct reuse:** use an external term, such as `schema:name`, instead of our own.
2. **Alignment:** keep our term and state its relation to an external term with `rdfs:subClassOf` or `rdfs:subPropertyOf` in [ontology.ttl](ontology.ttl).
3. **Instance linking:** link our data objects to objects in an external dataset in [data.ttl](data.ttl).

We use alignment with Schema.org and instance links to ESCO. We do not use direct reuse, for the reasons below.

### Alignment with Schema.org

| Our term | Alignment |
| --- | --- |
| `Candidate` | `rdfs:subClassOf schema:Person` |
| `Skill` | `rdfs:subClassOf schema:DefinedTerm`, the type Schema.org expects as a value of `schema:skills` |
| `JobPosting` | `rdfs:subClassOf schema:JobPosting` |
| `Course` | `rdfs:subClassOf schema:Course` |
| `Organization` | `rdfs:subClassOf schema:Organization`; `Company` and `CourseProvider` inherit it |
| `hasSkill` | `rdfs:subPropertyOf schema:skills` |
| `requiresSkill` | `rdfs:subPropertyOf schema:skills` |
| `teachesSkill` | `rdfs:subPropertyOf schema:teaches` |
| `offeredBy` | `rdfs:subPropertyOf schema:hiringOrganization` |
| `providedBy` | `rdfs:subPropertyOf schema:provider` |
| `name`, `description`, `website` | `rdfs:subPropertyOf` `schema:name`, `schema:description`, `schema:url` |
| `salaryEUR` | `rdfs:subPropertyOf schema:baseSalary`, which accepts a plain number |
| `workMode` | `rdfs:subPropertyOf schema:jobLocationType`, a free-text description of the job location |

With these links, an RDFS reasoner infers the Schema.org view of our data. For example, `data:job-02 onto:requiresSkill data:python` yields `data:job-02 schema:skills data:python`, and `data:job-02 a onto:JobPosting` yields `data:job-02 a schema:JobPosting`. Over the whole dataset, RDFS inference produces 20 `schema:JobPosting`, 8 `schema:Course`, 7 `schema:Organization`, 3 `schema:Person`, and 20 `schema:DefinedTerm` objects, plus 76 `schema:skills` statements. Our own queries do not change.

The alignment introduces no unintended inferences. Schema.org states where its properties are used with `schema:domainIncludes` and `schema:rangeIncludes`, not with `rdfs:domain` and `rdfs:range`, so a reasoner derives no extra types from them.

### Why We Keep Our Own Terms

- **`hasSkill` and `requiresSkill` both map to `schema:skills`.** Schema.org uses one property for a skill that a person claims and for a skill that a job requires. Using `schema:skills` directly would lose the distinction that every competency question depends on.
- **`priceEUR`:** Schema.org places a price on a separate `schema:Offer` with `schema:price` and `schema:priceCurrency`. That adds a node for every course, although all our prices are in EUR.
- **`durationHours`:** `schema:timeRequired` expects an ISO 8601 duration such as `"PT24H"`. SPARQL cannot average or divide such a value without parsing it first.
- **`salaryEUR`:** a plain `schema:baseSalary` number states neither the currency nor the period. Our property fixes both: EUR per month.
- **Property count:** replacing `name`, `description`, and `website` with Schema.org terms would leave only nine properties of our own, below the required range of 10-30.

### Links to ESCO

We searched the ESCO skill API for all 20 skills and linked those with a counterpart:

| Link | Our skills | ESCO skill |
| --- | --- | --- |
| `skos:exactMatch` | Python, SQL, JavaScript, CSS, Java | ESCO skills of the same name |
| `skos:broadMatch` | Git | tools for software configuration management |
| `skos:broadMatch` | Selenium | tools for ICT test automation |
| `skos:broadMatch` | HTML | use markup languages |
| `skos:broadMatch` | Excel | use spreadsheets software |

Docker, Terraform, AWS, React, and Power BI have no ESCO counterpart. For Linux, Networking, REST APIs, Manual testing, CI/CD, and Security fundamentals, the search returned only loosely related skills, so we added no link rather than a wrong one. ESCO therefore cannot replace our skill list: only five of our 20 skills have an exact ESCO counterpart.

We use `skos:exactMatch` rather than `owl:sameAs`. `owl:sameAs` would merge the two identities, so every ESCO statement about its skill would also apply to ours. `skos:exactMatch` only states that the two concepts can be used interchangeably. SKOS mapping properties have the domain and range `skos:Concept`, so a reasoner infers that our linked skills are SKOS concepts. This is consistent with ESCO, which also models skills as SKOS concepts.

### Why We Do Not Align with ESCO Properties

ESCO declares `esco:relatedEssentialSkill` ("has essential skill") with the domain `esco:Occupation` or `esco:Skill`. If `requiresSkill` were a subproperty of it, a reasoner would infer the following for `data:job-02 onto:requiresSkill data:python`:

1. `data:job-02 esco:relatedEssentialSkill data:python`, from the subproperty link.
2. `data:job-02` is an `esco:Occupation` or an `esco:Skill`, from the domain.
3. `data:job-02` is an `esco:Occupation`, because our ontology makes `JobPosting` and `Skill` disjoint.

A job posting is not an occupation, so this alignment would be wrong. ESCO's occupation profiles describe general roles, while our requirements belong to individual postings.

## Trade-offs

- Consumers see the Schema.org view only if they apply RDFS reasoning or read our ontology. A SPARQL query for `schema:JobPosting` over the raw data returns nothing, because SPARQL does not reason.
- The ESCO links were created manually and cover only nine skills. A larger dataset would need a systematic mapping process.
