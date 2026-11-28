# 6. SHACL Validation

## Files

- [shapes.ttl](shapes.ttl): four node shapes and two shared property shapes.
- [data-invalid.ttl](data-invalid.ttl): six deliberately invalid records that reference objects in [data.ttl](data.ttl).
- [results/shacl-report-data.ttl](results/shacl-report-data.ttl) and [results/shacl-report-invalid.ttl](results/shacl-report-invalid.ttl): the validation reports.

The validation was run with the Apache Jena command-line tool:

```bash
shacl validate --shapes shapes.ttl --data data.ttl
shacl validate --shapes shapes.ttl --data data.ttl --data data-invalid.ttl
```

The second command loads both data files into one graph, so the invalid records can refer to skills and organizations from the real data.

## Why SHACL in Addition to OWL

The ontology describes what the data means; the shapes describe what complete, well-formed data looks like. OWL cannot enforce the second. Under the open-world assumption, a posting without a salary is not an error, only a posting whose salary is unknown. Without the unique name assumption, a posting with two employers is not an error either; a reasoner concludes that the two companies are the same. SHACL checks the data as it is: required values, numbers of values, value ranges, and allowed values.

SHACL does not reason. `sh:class onto:Company` accepts only objects typed as `onto:Company` in the data graph, directly or through `rdfs:subClassOf` triples in that graph. Our data states all types explicitly, including both types of an organization that is a company and a course provider.

## Shapes

### Shared Property Shapes

`NameProperty` and `WebsiteProperty` are defined once and reused by several node shapes.

```turtle
:NameProperty a sh:PropertyShape ;
    sh:path onto:name ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:datatype xsd:string ;
    sh:message "Exactly one name, as a string, is required." .

:WebsiteProperty a sh:PropertyShape ;
    sh:path onto:website ;
    sh:maxCount 1 ;
    sh:datatype xsd:anyURI ;
    sh:pattern "^https?://" ;
    sh:message "A website must be a single xsd:anyURI starting with http:// or https://." .
```

- **Name:** every validated object has exactly one name, as a string.
- **Website:** a website is optional, but at most one is allowed; it must be an `xsd:anyURI` literal starting with `http://` or `https://`.

### Shape 1: Job Posting

```turtle
:JobPostingShape a sh:NodeShape ;
    sh:targetClass onto:JobPosting ;
    sh:property :NameProperty, :WebsiteProperty ;
    sh:property [
        sh:path onto:offeredBy ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:class onto:Company ;
        sh:message "A posting needs exactly one employer, and it must be a Company." ;
    ] , [
        sh:path onto:requiresSkill ;
        sh:minCount 1 ;
        sh:class onto:Skill ;
        sh:message "A posting needs at least one required skill, and each must be a Skill." ;
    ] , [
        sh:path onto:salaryEUR ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:decimal ;
        sh:minExclusive 0 ;
        sh:message "A posting needs exactly one positive decimal salary in EUR." ;
    ] , [
        sh:path onto:workMode ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:in ( "remote" "hybrid" "on-site" ) ;
        sh:message "A posting needs exactly one work mode: remote, hybrid, or on-site." ;
    ] .
```

| Property | Rule | Why |
| --- | --- | --- |
| `name`, `website` | Shared property shapes | Readable results and a valid address. |
| `offeredBy` | Exactly one value, a `Company` | Each posting has one employer, as agreed in the data rules. |
| `requiresSkill` | At least one value, each a `Skill` | A posting without requirements would match every candidate in CQ1. |
| `salaryEUR` | Exactly one positive `xsd:decimal` | Needed for CQ9; a string or a missing value would break the average. |
| `workMode` | Exactly one of `remote`, `hybrid`, `on-site` | `sh:in` lists the allowed values. |

### Shape 2: Course

```turtle
:CourseShape a sh:NodeShape ;
    sh:targetClass onto:Course ;
    sh:property :NameProperty, :WebsiteProperty ;
    sh:property [
        sh:path onto:priceEUR ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:decimal ;
        sh:minInclusive 0 ;
        sh:message "A course needs exactly one non-negative decimal price in EUR; 0 means free." ;
    ] , [
        sh:path onto:durationHours ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:datatype xsd:decimal ;
        sh:minExclusive 0 ;
        sh:message "A course needs exactly one positive decimal duration in hours." ;
    ] , [
        sh:path onto:providedBy ;
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:class onto:CourseProvider ;
        sh:message "A course needs exactly one provider, and it must be a CourseProvider." ;
    ] , [
        sh:path onto:teachesSkill ;
        sh:minCount 1 ;
        sh:class onto:Skill ;
        sh:message "A course must teach at least one skill, and each must be a Skill." ;
    ] .
```

| Property | Rule | Why |
| --- | --- | --- |
| `name`, `website` | Shared property shapes | Readable results and a valid address. |
| `priceEUR` | Exactly one `xsd:decimal`, at least 0 | `sh:minInclusive 0` allows free courses; a missing price is an error, not a free course. |
| `durationHours` | Exactly one `xsd:decimal`, greater than 0 | `sh:minExclusive 0` rules out zero-length courses. |
| `providedBy` | Exactly one value, a `CourseProvider` | Each course has one provider. |
| `teachesSkill` | At least one value, each a `Skill` | A course must contribute skills to the CQ4 calculation. |

### Shape 3: Candidate

```turtle
:CandidateShape a sh:NodeShape ;
    sh:targetClass onto:Candidate ;
    sh:property :NameProperty ;
    sh:property [
        sh:path onto:hasSkill ;
        sh:class onto:Skill ;
        sh:message "Each recorded skill must be a Skill." ;
    ] , [
        # a separate property shape, so that only this check is a warning
        sh:path onto:hasSkill ;
        sh:minCount 1 ;
        sh:severity sh:Warning ;
        sh:message "The candidate has no recorded skills, so no posting can match." ;
    ] .
```

| Property | Rule | Why |
| --- | --- | --- |
| `name` | Shared property shape | Readable results. |
| `hasSkill` | Each value a `Skill` | A link to any other object, such as a posting, is an error. |
| `hasSkill` | At least one value, **warning only** | A new candidate without recorded skills is valid, but no posting can match, so the data deserves attention. |

The two checks on `hasSkill` are separate property shapes because `sh:severity` applies to a whole property shape. Putting `sh:minCount` into the first one would turn it into a violation as well.

### Shape 4: Skill

```turtle
:SkillShape a sh:NodeShape ;
    sh:targetClass onto:Skill ;
    sh:closed true ;
    sh:ignoredProperties ( rdf:type ) ;
    sh:message "A skill may only have a type, a name, a description, and ESCO links." ;
    sh:property :NameProperty ;
    sh:property [
        sh:path onto:description ;
        sh:maxCount 1 ;
        sh:datatype xsd:string ;
        sh:message "A skill can have at most one description, as a string." ;
    ] , [
        sh:path skos:exactMatch ;
        sh:maxCount 1 ;
        sh:nodeKind sh:IRI ;
        sh:pattern "^http://data\\.europa\\.eu/esco/skill/" ;
        sh:message "An exact match must be a single ESCO skill IRI." ;
    ] , [
        sh:path skos:broadMatch ;
        sh:nodeKind sh:IRI ;
        sh:pattern "^http://data\\.europa\\.eu/esco/skill/" ;
        sh:message "A broad match must be an ESCO skill IRI." ;
    ] .
```

| Property | Rule | Why |
| --- | --- | --- |
| Any other property | Not allowed (`sh:closed`) | Skills have a fixed structure; `rdf:type` is excluded from the check with `sh:ignoredProperties`. |
| `name` | Shared property shape | Readable results. |
| `description` | At most one string | Descriptions are optional. |
| `skos:exactMatch` | At most one IRI in the ESCO skill namespace | `sh:nodeKind sh:IRI` rejects text; `sh:pattern` rejects links to other datasets. |
| `skos:broadMatch` | IRIs in the ESCO skill namespace | Same as above; several broader skills are allowed. |

## Validation Results

### Real Data

Validating [data.ttl](data.ttl) gives `sh:conforms true` with no results.

### Real Data with the Invalid Records

Validating [data.ttl](data.ttl) together with [data-invalid.ttl](data-invalid.ttl) gives `sh:conforms false` with 18 results: 17 violations and 1 warning.

| Focus node | Path | Value | Severity | Constraint |
| --- | --- | --- | --- | --- |
| `data:casey-novak` | `onto:hasSkill` |  | Warning | `sh:minCount` |
| `data:casey-novak` | `onto:name` |  | Violation | `sh:maxCount` |
| `data:data-engineering-basics` | `onto:durationHours` |  | Violation | `sh:minCount` |
| `data:data-engineering-basics` | `onto:priceEUR` | `-50.0` | Violation | `sh:minInclusive` |
| `data:data-engineering-basics` | `onto:providedBy` | `data:brightweb-studio` | Violation | `sh:class` |
| `data:data-engineering-basics` | `onto:teachesSkill` | `data:job-20` | Violation | `sh:class` |
| `data:job-21` | `onto:requiresSkill` |  | Violation | `sh:minCount` |
| `data:job-21` | `onto:workMode` | `remote-first` | Violation | `sh:in` |
| `data:job-22` | `onto:offeredBy` | `data:opencloud-learning` | Violation | `sh:class` |
| `data:job-22` | `onto:offeredBy` |  | Violation | `sh:maxCount` |
| `data:job-22` | `onto:salaryEUR` | `2600` | Violation | `sh:datatype` |
| `data:job-22` | `onto:salaryEUR` | `2600` | Violation | `sh:minExclusive` |
| `data:job-22` | `onto:website` | `www.example.org/jobs/job-22` | Violation | `sh:pattern` |
| `data:kotlin` | `onto:name` |  | Violation | `sh:minCount` |
| `data:kotlin` | `onto:priceEUR` | `10.0` | Violation | `sh:closed` |
| `data:kotlin` | `skos:exactMatch` | `Kotlin` | Violation | `sh:nodeKind` |
| `data:kotlin` | `skos:exactMatch` | `Kotlin` | Violation | `sh:pattern` |
| `data:rust` | `skos:exactMatch` | `http://www.wikidata.org/entity/Q575650` | Violation | `sh:pattern` |

Notes on the results:

- **Every planted error is detected, and nothing else is reported.** No result concerns an object from `data.ttl`.
- **One error can produce two results.** The salary `"2600"` is a string, so it fails `sh:datatype`, and because a string cannot be compared with 0, it also fails `sh:minExclusive`. The exact match `"Kotlin"` fails both `sh:nodeKind` and `sh:pattern`.
- **`job-22` has two employers.** `sh:maxCount` reports the pair, and `sh:class` reports only OpenCloud Learning, because CloudNest Systems is a `Company`. OWL would not detect the first problem, as explained above.
- **`data-engineering-basics` teaches `job-20`, a job posting.** The HermiT reasoner reports the same mistake as an inconsistency through the range of `teachesSkill` and the disjointness of `Skill` and `JobPosting`. SHACL detects it directly from the explicit type, without reasoning.
- **References into the real data are checked correctly.** `job-21` is offered by InsightWorks Tech, which `data.ttl` types as a `Company`, so no `sh:class` result appears for it.
- **The warning alone would also make the report non-conforming.** A report conforms only when it has no results of any severity. The severity tells the reader how serious each result is.
