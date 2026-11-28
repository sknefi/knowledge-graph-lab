# 5. SPARQL Queries and Results

## Overview

Each [competency question](01_DOMAIN_AND_PURPOSE.md) has one query per candidate in [queries/](queries/), named after the question and the candidate, for example `cq1-alex-morgan.rq`. The versions differ only in the `VALUES` line at the start of the query. CQ6 does not depend on a candidate, so it has a single query, `cq6.rq`.

The queries were run with Apache Jena over [data.ttl](data.ttl) and [ontology.ttl](ontology.ttl), both in Fuseki (`fuseki-server --file=data.ttl --rdfs=ontology.ttl /kg`) and with the `sparql` command-line tool; both give identical results. The queries do not rely on inference. The results are stored in [results/](results/) in the SPARQL JSON format, with the same names as the queries.

The data contains three candidates. CQ2 and CQ3 use a posting that fits each candidate's profile and lacks exactly two of their skills; CQ5 uses the course that answers CQ4 for that candidate, so that it explains the recommendation.

| Candidate | Recorded skills | Posting for CQ2-CQ3 | Course for CQ5 |
| --- | --- | --- | --- |
| Alex Morgan | SQL, Git, HTML, CSS | Python Backend Developer (`job-02`) | Python Backend Development |
| Jordan Lee | Manual testing, SQL, Git | Test Automation Engineer (`job-14`) | Python Backend Development |
| Sam Taylor | Python, Git, Linux | DevOps Assistant (`job-11`) | Business Intelligence Essentials |

## Rules Used in the Queries

- **Missing skill:** a required skill that is not recorded in the candidate's profile. `FILTER NOT EXISTS` implements this closed-world reading of the data, as agreed in the [ontology design](02_ONTOLOGY_DESIGN.md).
- **Meeting a posting's requirements:** the posting has no missing skill. The queries express this as a double negation: there is no required skill that the candidate does not have.
- **After a course:** a required skill is covered if the candidate has it or the course teaches it. The stored profile is not changed.
- **Additional posting:** its requirements are not met before the course and are met after it.
- **Rankings:** the queries return the full ranking instead of using `LIMIT 1`, so ties remain visible. Results show names rather than IRIs.

The queries cover the analytical operations the instructions ask for: CQ4 and CQ6 group and count, CQ7 divides, CQ8 and CQ9 calculate averages (CQ8 over a subquery), and CQ3 and CQ5 concatenate strings with `GROUP_CONCAT`. Separate analytical queries are therefore not needed.

## CQ1: For which job postings does the candidate already meet all required skills?

Queries: [cq1-alex-morgan.rq](queries/cq1-alex-morgan.rq), [cq1-jordan-lee.rq](queries/cq1-jordan-lee.rq), [cq1-sam-taylor.rq](queries/cq1-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| postingName | companyName |
| --- | --- |
| SQL Support Assistant | Northstar Software |
| Web Content Developer | BrightWeb Studio |

**Jordan Lee**

| postingName | companyName |
| --- | --- |
| Manual Software Tester | QualityBridge Labs |
| SQL Support Assistant | Northstar Software |

**Sam Taylor**

| postingName | companyName |
| --- | --- |
| Linux Support Technician | CloudNest Systems |

A posting qualifies when none of its required skills is missing from the candidate's profile. Alex and Jordan each qualify for two postings, Sam for one. Every posting in the data requires at least one skill; a posting without requirements would qualify trivially, which the [SHACL shapes](06_SHACL_VALIDATION.md) rule out.

## CQ2: Which skills is the candidate missing for a particular posting?

Queries: [cq2-alex-morgan.rq](queries/cq2-alex-morgan.rq), [cq2-jordan-lee.rq](queries/cq2-jordan-lee.rq), [cq2-sam-taylor.rq](queries/cq2-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| skillName |
| --- |
| Python |
| REST APIs |

**Jordan Lee**

| skillName |
| --- |
| Python |
| Selenium |

**Sam Taylor**

| skillName |
| --- |
| CI/CD |
| Docker |

Each candidate lacks exactly two skills for the selected posting: Alex lacks Python and REST APIs for Python Backend Developer, Jordan lacks Python and Selenium for Test Automation Engineer, and Sam lacks CI/CD and Docker for DevOps Assistant.

## CQ3: Which courses teach skills the candidate is missing for a selected posting?

Queries: [cq3-alex-morgan.rq](queries/cq3-alex-morgan.rq), [cq3-jordan-lee.rq](queries/cq3-jordan-lee.rq), [cq3-sam-taylor.rq](queries/cq3-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| courseName | missingSkillsTaught | skills |
| --- | --- | --- |
| Python Backend Development | 2 | REST APIs, Python |
| Java Backend Development | 1 | REST APIs |
| Test Automation with Python | 1 | Python |

**Jordan Lee**

| courseName | missingSkillsTaught | skills |
| --- | --- | --- |
| Test Automation with Python | 2 | Python, Selenium |
| Python Backend Development | 1 | Python |

**Sam Taylor**

| courseName | missingSkillsTaught | skills |
| --- | --- | --- |
| Containers and Delivery Pipelines | 2 | Docker, CI/CD |
| Test Automation with Python | 1 | CI/CD |

For every candidate, one course teaches both missing skills and therefore makes the posting accessible on its own: Python Backend Development for Alex, Test Automation with Python for Jordan, and Containers and Delivery Pipelines for Sam. Each of the other courses would leave one skill missing. The order of names within `GROUP_CONCAT` is not defined.

## CQ4: Which course would allow the candidate to meet the requirements of the largest number of additional postings?

Queries: [cq4-alex-morgan.rq](queries/cq4-alex-morgan.rq), [cq4-jordan-lee.rq](queries/cq4-jordan-lee.rq), [cq4-sam-taylor.rq](queries/cq4-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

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

**Jordan Lee**

| courseName | additionalPostings |
| --- | --- |
| Python Backend Development | 4 |
| Frontend Development | 3 |
| Test Automation with Python | 3 |
| Business Intelligence Essentials | 2 |
| IT Support Essentials | 2 |
| Java Backend Development | 2 |
| Cloud Foundations | 0 |
| Containers and Delivery Pipelines | 0 |

**Sam Taylor**

| courseName | additionalPostings |
| --- | --- |
| Business Intelligence Essentials | 4 |
| Frontend Development | 2 |
| Cloud Foundations | 1 |
| Containers and Delivery Pipelines | 1 |
| IT Support Essentials | 1 |
| Java Backend Development | 1 |
| Python Backend Development | 1 |
| Test Automation with Python | 1 |

**This is the main project question.** Each course is evaluated separately against the candidate's original skills. `OPTIONAL` keeps courses without benefit, so they appear with 0 instead of disappearing. Python Backend Development is the answer for Alex, with three additional postings, and for Jordan, with four. Business Intelligence Essentials is the answer for Sam, with four. If several courses shared the highest count, all of them would answer the question. For Alex and Jordan, Cloud Foundations and Containers and Delivery Pipelines bring no benefit, because every posting that needs their skills also requires Linux. Sam knows Linux, so every course makes at least one posting accessible to Sam.

## CQ5: Which specific additional postings would become accessible to the candidate after taking a selected course?

Queries: [cq5-alex-morgan.rq](queries/cq5-alex-morgan.rq), [cq5-jordan-lee.rq](queries/cq5-jordan-lee.rq), [cq5-sam-taylor.rq](queries/cq5-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| postingName | companyName | salaryEUR | workMode | skillsGained |
| --- | --- | --- | --- | --- |
| API Integration Developer | Northstar Software | 2800.0 | remote | REST APIs, Python |
| Data Automation Developer | InsightWorks Tech | 2600.0 | remote | Python |
| Python Backend Developer | Northstar Software | 3200.0 | remote | REST APIs, Python |

**Jordan Lee**

| postingName | companyName | salaryEUR | workMode | skillsGained |
| --- | --- | --- | --- | --- |
| API Integration Developer | Northstar Software | 2800.0 | remote | REST APIs, Python |
| API QA Tester | QualityBridge Labs | 2200.0 | remote | REST APIs |
| Data Automation Developer | InsightWorks Tech | 2600.0 | remote | Python |
| Python Backend Developer | Northstar Software | 3200.0 | remote | REST APIs, Python |

**Sam Taylor**

| postingName | companyName | salaryEUR | workMode | skillsGained |
| --- | --- | --- | --- | --- |
| Business Intelligence Analyst | InsightWorks Tech | 2500.0 | hybrid | Power BI, SQL, Excel |
| Data Automation Developer | InsightWorks Tech | 2600.0 | remote | SQL |
| Reporting Assistant | InsightWorks Tech | 1700.0 | on-site | SQL, Excel |
| SQL Support Assistant | Northstar Software | 1600.0 | hybrid | SQL |

Each query uses the candidate's CQ4 answer and lists the newly accessible postings with the gained skills that close each gap. Requiring at least one gained skill also excludes the postings the candidate already qualified for. Salary and work mode add context: all new postings for Alex and Jordan are remote, while Sam's are remote, hybrid, and on-site. A condition such as `FILTER (?workMode = "remote")` would restrict the list to remote postings.

## CQ6: Which skills are required by the largest number of job postings?

Query: [cq6.rq](queries/cq6.rq).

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

This question does not depend on a candidate. Git is required by 15 of the 20 postings, far ahead of SQL with 8. Several skills share a count, for example Linux, Python, and REST APIs with 5 each, which is why the query returns the full ranking. Grouping by the skill IRI, not only by its name, keeps two different skills with the same name apart.

## CQ7: Which course has the lowest price per additional accessible posting?

Queries: [cq7-alex-morgan.rq](queries/cq7-alex-morgan.rq), [cq7-jordan-lee.rq](queries/cq7-jordan-lee.rq), [cq7-sam-taylor.rq](queries/cq7-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| courseName | priceEUR | additionalPostings | pricePerPostingEUR |
| --- | --- | --- | --- |
| IT Support Essentials | 90.0 | 2 | 45.0 |
| Python Backend Development | 180.0 | 3 | 60.0 |
| Test Automation with Python | 120.0 | 2 | 60.0 |
| Business Intelligence Essentials | 150.0 | 2 | 75.0 |
| Java Backend Development | 200.0 | 1 | 200.0 |
| Frontend Development | 240.0 | 1 | 240.0 |

**Jordan Lee**

| courseName | priceEUR | additionalPostings | pricePerPostingEUR |
| --- | --- | --- | --- |
| Test Automation with Python | 120.0 | 3 | 40.0 |
| IT Support Essentials | 90.0 | 2 | 45.0 |
| Python Backend Development | 180.0 | 4 | 45.0 |
| Business Intelligence Essentials | 150.0 | 2 | 75.0 |
| Frontend Development | 240.0 | 3 | 80.0 |
| Java Backend Development | 200.0 | 2 | 100.0 |

**Sam Taylor**

| courseName | priceEUR | additionalPostings | pricePerPostingEUR |
| --- | --- | --- | --- |
| Cloud Foundations | 0.0 | 1 | 0.0 |
| Business Intelligence Essentials | 150.0 | 4 | 37.5 |
| IT Support Essentials | 90.0 | 1 | 90.0 |
| Frontend Development | 240.0 | 2 | 120.0 |
| Test Automation with Python | 120.0 | 1 | 120.0 |
| Containers and Delivery Pipelines | 160.0 | 1 | 160.0 |
| Python Backend Development | 180.0 | 1 | 180.0 |
| Java Backend Development | 200.0 | 1 | 200.0 |

The subquery counts the additional postings per course. A course without benefit produces no row in the subquery, so it is excluded as CQ7 requires, and the division never divides by zero. The cheapest course per additional posting is IT Support Essentials for Alex (45 EUR) and Test Automation with Python for Jordan (40 EUR). For Sam, the free Cloud Foundations course costs 0 EUR per posting; the cheapest paid option is Business Intelligence Essentials at 37.50 EUR. The results also contain ties: 60 EUR for Alex and 45 EUR for Jordan.

## CQ8: On average, how many required skills is the candidate missing for postings from each company?

Queries: [cq8-alex-morgan.rq](queries/cq8-alex-morgan.rq), [cq8-jordan-lee.rq](queries/cq8-jordan-lee.rq), [cq8-sam-taylor.rq](queries/cq8-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| companyName | postings | avgMissingSkills |
| --- | --- | --- |
| BrightWeb Studio | 4 | 1.25 |
| Northstar Software | 4 | 1.5 |
| InsightWorks Tech | 4 | 1.75 |
| QualityBridge Labs | 4 | 2.0 |
| CloudNest Systems | 4 | 2.75 |

**Jordan Lee**

| companyName | postings | avgMissingSkills |
| --- | --- | --- |
| QualityBridge Labs | 4 | 1.25 |
| Northstar Software | 4 | 1.5 |
| InsightWorks Tech | 4 | 1.75 |
| BrightWeb Studio | 4 | 2.5 |
| CloudNest Systems | 4 | 2.75 |

**Sam Taylor**

| companyName | postings | avgMissingSkills |
| --- | --- | --- |
| CloudNest Systems | 4 | 1.75 |
| Northstar Software | 4 | 1.75 |
| InsightWorks Tech | 4 | 2.0 |
| QualityBridge Labs | 4 | 2.0 |
| BrightWeb Studio | 4 | 2.75 |

The subquery counts the missing skills of each posting. Thanks to `OPTIONAL`, a posting the candidate already qualifies for gets a count of 0 and lowers the average instead of disappearing. Averages are rounded to two decimal places. Each candidate is closest to the employer that matches their profile: Alex to BrightWeb Studio's web postings (1.25 missing skills on average), Jordan to QualityBridge Labs' testing postings (1.25), and Sam to CloudNest Systems and Northstar Software (1.75 each).

## CQ9: Which course makes accessible the additional postings with the highest average salary?

Queries: [cq9-alex-morgan.rq](queries/cq9-alex-morgan.rq), [cq9-jordan-lee.rq](queries/cq9-jordan-lee.rq), [cq9-sam-taylor.rq](queries/cq9-sam-taylor.rq). The query below is the version for Alex Morgan.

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

**Alex Morgan**

| courseName | additionalPostings | avgSalaryEUR |
| --- | --- | --- |
| Java Backend Development | 1 | 3300.0 |
| Frontend Development | 1 | 2900.0 |
| Python Backend Development | 3 | 2867.0 |
| Test Automation with Python | 2 | 2450.0 |
| Business Intelligence Essentials | 2 | 2100.0 |
| IT Support Essentials | 2 | 2050.0 |

**Jordan Lee**

| courseName | additionalPostings | avgSalaryEUR |
| --- | --- | --- |
| Java Backend Development | 2 | 2750.0 |
| Python Backend Development | 4 | 2700.0 |
| Test Automation with Python | 3 | 2533.0 |
| Frontend Development | 3 | 2167.0 |
| Business Intelligence Essentials | 2 | 2100.0 |
| IT Support Essentials | 2 | 2050.0 |

**Sam Taylor**

| courseName | additionalPostings | avgSalaryEUR |
| --- | --- | --- |
| Java Backend Development | 1 | 2800.0 |
| Python Backend Development | 1 | 2800.0 |
| Containers and Delivery Pipelines | 1 | 2700.0 |
| Cloud Foundations | 1 | 2400.0 |
| Frontend Development | 2 | 2300.0 |
| IT Support Essentials | 1 | 2300.0 |
| Test Automation with Python | 1 | 2300.0 |
| Business Intelligence Essentials | 4 | 2100.0 |

The query averages the salaries of each course's additional postings, rounded to whole euros. For every candidate the ranking differs from CQ4. Java Backend Development has the highest average for all three candidates (tied with Python Backend Development for Sam), but it makes only one or two postings accessible. Business Intelligence Essentials, Sam's answer to CQ4, comes last for Sam, because two of its four postings pay less than 1,800 EUR. `AVG` runs over one row per posting; `AVG(DISTINCT ...)` would be wrong, because two postings with the same salary would count only once.
