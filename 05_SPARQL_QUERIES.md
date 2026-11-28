# 5. SPARQL Queries and Results

## Overview

Each [competency question](01_DOMAIN_AND_PURPOSE.md) has one query in [queries/](queries/). The queries were run in Apache Jena Fuseki over [data.ttl](data.ttl), with [ontology.ttl](ontology.ttl) loaded as the RDFS schema (`fuseki-server --file=data.ttl --rdfs=ontology.ttl /kg`). The results are stored in [results/](results/) as Fuseki's SPARQL JSON responses. The queries do not rely on inference, so running them over the two files without RDFS gives the same results.

The demonstration uses the candidate Alex Morgan (`data:alex-morgan`), the posting Python Backend Developer (`data:job-02`), and the course Python Backend Development (`data:python-backend`). These parameters are set in a `VALUES` clause at the start of each query. Replacing one IRI reruns the question for another candidate, posting, or course.

## Rules Used in the Queries

- **Missing skill:** a required skill that is not recorded in the candidate's profile. `FILTER NOT EXISTS` implements this closed-world reading of the data, as agreed in the [ontology design](02_ONTOLOGY_DESIGN.md).
- **Meeting a posting's requirements:** the posting has no missing skill. The queries express this as a double negation: there is no required skill that the candidate does not have.
- **After a course:** a required skill is covered if the candidate has it or the course teaches it. The stored profile is not changed.
- **Additional posting:** its requirements are not met before the course and are met after it.
- **Rankings:** the queries return the full ranking instead of using `LIMIT 1`, so ties remain visible. Results show names rather than IRIs.

The queries cover the analytical operations the instructions ask for: CQ4 and CQ6 group and count, CQ7 divides, CQ8 and CQ9 calculate averages (CQ8 over a subquery), and CQ3 and CQ5 concatenate strings with `GROUP_CONCAT`. Separate analytical queries are therefore not needed.

## CQ1: For which job postings does the candidate already meet all required skills?

Query: [queries/cq1.rq](queries/cq1.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?postingName ?companyName
WHERE {
  VALUES ?cand { data:alex-morgan }
  ?posting a onto:JobPosting ;
           onto:name ?postingName ;
           onto:offeredBy/onto:name ?companyName .
  # no required skill that the candidate lacks
  FILTER NOT EXISTS {
    ?posting onto:requiresSkill ?skill .
    FILTER NOT EXISTS { ?cand onto:hasSkill ?skill }
  }
}
ORDER BY ?postingName
```

Result:

| postingName | companyName |
| --- | --- |
| SQL Support Assistant | Northstar Software |
| Web Content Developer | BrightWeb Studio |

A posting qualifies when none of its required skills is missing from the candidate's profile. Alex qualifies for two postings. Every posting in the data requires at least one skill; a posting without requirements would qualify trivially, which the SHACL shapes in step 6 rule out.

## CQ2: Which skills is the candidate missing for a particular posting?

Query: [queries/cq2.rq](queries/cq2.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?skillName
WHERE {
  VALUES (?cand ?posting) { (data:alex-morgan data:job-02) }
  ?posting onto:requiresSkill ?skill .
  ?skill onto:name ?skillName .
  FILTER NOT EXISTS { ?cand onto:hasSkill ?skill }
}
ORDER BY ?skillName
```

Result:

| skillName |
| --- |
| Python |
| REST APIs |

Alex has SQL and Git but lacks Python and REST APIs, the two remaining mandatory skills of Python Backend Developer.

## CQ3: Which courses teach skills the candidate is missing for a selected posting?

Query: [queries/cq3.rq](queries/cq3.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?courseName
       (COUNT(?skill) AS ?missingSkillsTaught)
       (GROUP_CONCAT(?skillName; separator=", ") AS ?skills)
WHERE {
  VALUES (?cand ?posting) { (data:alex-morgan data:job-02) }
  ?posting onto:requiresSkill ?skill .
  ?skill onto:name ?skillName .
  FILTER NOT EXISTS { ?cand onto:hasSkill ?skill }
  ?course onto:teachesSkill ?skill ;
          onto:name ?courseName .
}
GROUP BY ?course ?courseName
ORDER BY DESC(?missingSkillsTaught) ?courseName
```

Result:

| courseName | missingSkillsTaught | skills |
| --- | --- | --- |
| Python Backend Development | 2 | REST APIs, Python |
| Java Backend Development | 1 | REST APIs |
| Test Automation with Python | 1 | Python |

Three courses teach at least one missing skill. Only Python Backend Development teaches both, so it alone makes the posting accessible; each of the other courses would leave one skill missing. The order of names within `GROUP_CONCAT` is not defined.

## CQ4: Which course would allow the candidate to meet the requirements of the largest number of additional postings?

Query: [queries/cq4.rq](queries/cq4.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?courseName (COUNT(DISTINCT ?posting) AS ?additionalPostings)
WHERE {
  VALUES ?cand { data:alex-morgan }
  ?course a onto:Course ;
          onto:name ?courseName .
  OPTIONAL {
    ?posting a onto:JobPosting .
    # not qualified before the course
    FILTER EXISTS {
      ?posting onto:requiresSkill ?s1 .
      FILTER NOT EXISTS { ?cand onto:hasSkill ?s1 }
    }
    # qualified after the course
    FILTER NOT EXISTS {
      ?posting onto:requiresSkill ?s2 .
      FILTER NOT EXISTS { ?cand onto:hasSkill ?s2 }
      FILTER NOT EXISTS { ?course onto:teachesSkill ?s2 }
    }
  }
}
GROUP BY ?course ?courseName
ORDER BY DESC(?additionalPostings) ?courseName
```

Result:

| courseName | additionalPostings |
| --- | --- |
| Python Backend Development | 3 |
| Business Intelligence Essentials | 2 |
| IT Support Essentials | 2 |
| Test Automation with Python | 2 |
| Frontend Development | 1 |
| Java Backend Development | 1 |
| Cloud Foundations | 0 |
| Containers and Delivery Pipelines | 0 |

**This is the main project question.** Each course is evaluated separately against Alex's original skills. `OPTIONAL` keeps courses without benefit, so they appear with 0 instead of disappearing. Python Backend Development makes the most additional postings accessible: three. If several courses shared the highest count, all of them would answer the question. Cloud Foundations and Containers and Delivery Pipelines bring no benefit, because every posting that needs their skills also requires Linux, which Alex lacks.

## CQ5: Which specific additional postings would become accessible to the candidate after taking a selected course?

Query: [queries/cq5.rq](queries/cq5.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?postingName ?companyName ?salaryEUR ?workMode
       (GROUP_CONCAT(?gainedName; separator=", ") AS ?skillsGained)
WHERE {
  VALUES (?cand ?course) { (data:alex-morgan data:python-backend) }
  ?posting a onto:JobPosting ;
           onto:name ?postingName ;
           onto:offeredBy/onto:name ?companyName ;
           onto:salaryEUR ?salaryEUR ;
           onto:workMode ?workMode .
  FILTER NOT EXISTS {
    ?posting onto:requiresSkill ?s .
    FILTER NOT EXISTS { ?cand onto:hasSkill ?s }
    FILTER NOT EXISTS { ?course onto:teachesSkill ?s }
  }
  # the missing skills the course provides; also excludes postings already accessible
  ?posting onto:requiresSkill ?gained .
  FILTER NOT EXISTS { ?cand onto:hasSkill ?gained }
  ?course onto:teachesSkill ?gained .
  ?gained onto:name ?gainedName .
}
GROUP BY ?posting ?postingName ?companyName ?salaryEUR ?workMode
ORDER BY ?postingName
```

Result:

| postingName | companyName | salaryEUR | workMode | skillsGained |
| --- | --- | --- | --- | --- |
| API Integration Developer | Northstar Software | 2800.0 | remote | REST APIs, Python |
| Data Automation Developer | InsightWorks Tech | 2600.0 | remote | Python |
| Python Backend Developer | Northstar Software | 3200.0 | remote | REST APIs, Python |

The result explains the CQ4 recommendation: it lists the postings that Python Backend Development makes accessible and the gained skills that close each gap. Requiring at least one gained skill also excludes the postings Alex already qualified for, `job-01` and `job-05`. Salary and work mode add context; a condition such as `FILTER (?workMode = "remote")` would restrict the list to remote postings.

## CQ6: Which skills are required by the largest number of job postings?

Query: [queries/cq6.rq](queries/cq6.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?skillName (COUNT(DISTINCT ?posting) AS ?postings)
WHERE {
  ?posting onto:requiresSkill ?skill .
  ?skill onto:name ?skillName .
}
GROUP BY ?skill ?skillName
ORDER BY DESC(?postings) ?skillName
```

Result:

| skillName | postings |
| --- | --- |
| Git | 15 |
| SQL | 8 |
| Linux | 5 |
| Python | 5 |
| REST APIs | 5 |
| Manual testing | 4 |
| CSS | 3 |
| HTML | 3 |
| AWS | 2 |
| Docker | 2 |
| Excel | 2 |
| JavaScript | 2 |
| Networking | 2 |
| Selenium | 2 |
| CI/CD | 1 |
| Java | 1 |
| Power BI | 1 |
| React | 1 |
| Security fundamentals | 1 |
| Terraform | 1 |

Git is required by 15 of the 20 postings, far ahead of SQL with 8. Several skills share a count, for example Linux, Python, and REST APIs with 5 each, which is why the query returns the full ranking. Grouping by the skill IRI, not only by its name, keeps two different skills with the same name apart.

## CQ7: Which course has the lowest price per additional accessible posting?

Query: [queries/cq7.rq](queries/cq7.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?courseName ?priceEUR ?additionalPostings
       (?priceEUR / ?additionalPostings AS ?pricePerPostingEUR)
WHERE {
  {
    SELECT ?course (COUNT(DISTINCT ?posting) AS ?additionalPostings)
    WHERE {
      VALUES ?cand { data:alex-morgan }
      ?course a onto:Course .
      ?posting a onto:JobPosting .
      FILTER EXISTS {
        ?posting onto:requiresSkill ?s1 .
        FILTER NOT EXISTS { ?cand onto:hasSkill ?s1 }
      }
      FILTER NOT EXISTS {
        ?posting onto:requiresSkill ?s2 .
        FILTER NOT EXISTS { ?cand onto:hasSkill ?s2 }
        FILTER NOT EXISTS { ?course onto:teachesSkill ?s2 }
      }
    }
    GROUP BY ?course
  }
  ?course onto:name ?courseName ;
          onto:priceEUR ?priceEUR .
}
ORDER BY ?pricePerPostingEUR ?courseName
```

Result:

| courseName | priceEUR | additionalPostings | pricePerPostingEUR |
| --- | --- | --- | --- |
| IT Support Essentials | 90.0 | 2 | 45.0 |
| Python Backend Development | 180.0 | 3 | 60.0 |
| Test Automation with Python | 120.0 | 2 | 60.0 |
| Business Intelligence Essentials | 150.0 | 2 | 75.0 |
| Java Backend Development | 200.0 | 1 | 200.0 |
| Frontend Development | 240.0 | 1 | 240.0 |

The subquery counts the additional postings per course. A course without benefit produces no row in the subquery, so it is excluded as CQ7 requires, and the division never divides by zero. IT Support Essentials has the lowest price per additional posting, 45 EUR. Python Backend Development, the answer to CQ4, ties with Test Automation with Python at 60 EUR.

## CQ8: On average, how many required skills is the candidate missing for postings from each company?

Query: [queries/cq8.rq](queries/cq8.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?companyName (COUNT(?posting) AS ?postings)
       (ROUND(AVG(?missingSkills) * 100) / 100 AS ?avgMissingSkills)
WHERE {
  {
    SELECT ?posting (COUNT(?skill) AS ?missingSkills)
    WHERE {
      VALUES ?cand { data:alex-morgan }
      ?posting a onto:JobPosting .
      # OPTIONAL keeps postings with zero missing skills (count 0)
      OPTIONAL {
        ?posting onto:requiresSkill ?skill .
        FILTER NOT EXISTS { ?cand onto:hasSkill ?skill }
      }
    }
    GROUP BY ?posting
  }
  ?posting onto:offeredBy ?company .
  ?company onto:name ?companyName .
}
GROUP BY ?company ?companyName
ORDER BY ?avgMissingSkills ?companyName
```

Result:

| companyName | postings | avgMissingSkills |
| --- | --- | --- |
| BrightWeb Studio | 4 | 1.25 |
| Northstar Software | 4 | 1.5 |
| InsightWorks Tech | 4 | 1.75 |
| QualityBridge Labs | 4 | 2.0 |
| CloudNest Systems | 4 | 2.75 |

The subquery counts the missing skills of each posting. Thanks to `OPTIONAL`, a posting Alex already qualifies for gets a count of 0 and lowers the average instead of disappearing. Averages are rounded to two decimal places. Alex is closest to the postings of BrightWeb Studio, with 1.25 missing skills on average, and furthest from CloudNest Systems, with 2.75, whose infrastructure postings all require Linux.

## CQ9: Which course makes accessible the additional postings with the highest average salary?

Query: [queries/cq9.rq](queries/cq9.rq)

```sparql
PREFIX onto: <https://example.org/it-learning/ontology#>
PREFIX data: <https://example.org/it-learning/data/>

SELECT ?courseName (COUNT(?posting) AS ?additionalPostings)
       (ROUND(AVG(?salaryEUR)) AS ?avgSalaryEUR)
WHERE {
  VALUES ?cand { data:alex-morgan }
  ?course a onto:Course ;
          onto:name ?courseName .
  ?posting a onto:JobPosting ;
           onto:salaryEUR ?salaryEUR .
  FILTER EXISTS {
    ?posting onto:requiresSkill ?s1 .
    FILTER NOT EXISTS { ?cand onto:hasSkill ?s1 }
  }
  FILTER NOT EXISTS {
    ?posting onto:requiresSkill ?s2 .
    FILTER NOT EXISTS { ?cand onto:hasSkill ?s2 }
    FILTER NOT EXISTS { ?course onto:teachesSkill ?s2 }
  }
}
GROUP BY ?course ?courseName
ORDER BY DESC(?avgSalaryEUR) ?courseName
```

Result:

| courseName | additionalPostings | avgSalaryEUR |
| --- | --- | --- |
| Java Backend Development | 1 | 3300.0 |
| Frontend Development | 1 | 2900.0 |
| Python Backend Development | 3 | 2867.0 |
| Test Automation with Python | 2 | 2450.0 |
| Business Intelligence Essentials | 2 | 2100.0 |
| IT Support Essentials | 2 | 2050.0 |

The query averages the salaries of each course's additional postings, rounded to whole euros. The ranking differs from CQ4: Java Backend Development makes only one posting accessible, but it pays 3,300 EUR, while the three postings from Python Backend Development average 2,867 EUR. `AVG` runs over one row per posting; `AVG(DISTINCT ...)` would be wrong, because two postings with the same salary would count only once.
