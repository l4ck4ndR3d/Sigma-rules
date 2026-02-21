	
- OpenSearch DSL (Domain Specific Language) is used for querying, filtering, and analyzing data stored in OpenSearch.
- It uses a JSON-based structure to define search logic.
- It allows structured, flexible, and advanced querying of indexed data.
---
## Reasons for its Usage

1. **Structured Queries**

	- Enables precise filtering using JSON-based syntax.
	- Supports boolean logic (AND, OR, NOT).	
	- Allows time-based and field-based filtering.

2. **Flexibility**
	- Supports full-text and term-level queries.
	- Allows aggregations for analytics.
	- Can combine multiple query types inside a single request.

3. **Rich Features**
	- Boolean logic handling (`bool` query).
	- Range filtering (time-based investigations).
	- Aggregations for dashboards.
	- Wildcard, fuzzy, and phrase search.

---

## Applications

  1. **SIEM (Security Information and Event Management)**
	- Threat hunting
	- Alert filtering
	- Incident investigation
	- IOC searching

2. **Security Analytics**
	- Top attacker identification
	- Severity distribution
	- Event spike detection
	- Behavioral analysis
  
3. **Log Analysis**
	- Searching logs by keywords
	- Filtering logs by host/user/IP
	- Time-based log retrieval
	- Statistical summaries

---
## For Implementing the DSL in OpenSearch / Wazuh / ELK :
### Access Dev Tools

- Open OpenSearch Dashboard
- Click the three-line menu (Top-Left)
- Navigate to:  Management -> Dev Tools

---
#### Basic API's -  Result of available indices
```
GET /_cat/indices?v
GET /_cat/indices?h=index
GET /_aliases?pretty  -  json format result of available indices
GET /_cat/indices?v
```

 ![[Pasted image 20260221190656.png]]

## 📌 Query Context vs Filter Context

Queries consist of:
- **Filter Context** — evaluates whether documents match criteria.
- **Query Context** — evaluates and assigns relevance scores (`_score`).
---

## 🔹 Term-Level vs Full-Text Queries

### Term-Level Queries

Used for exact matching:

1. **term** — exact field value

```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "term": { "Dest": "Sydney Kingsford Smith International Airport" }
  }
}
```

2. **terms** — array of values

```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "terms": { "DestCountry": ["AU", "IT"] }
  }
}
```

3. **terms_set** — matches minimum exact values provided

```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "terms_set": {
      "OriginWeather": {
        "terms": [
          "Sunny",
          "Rain"
        ],
        "minimum_should_match_script": {
          "source": "1"
        }
      }
    }
  }
}
```

3. **ids** — filter by document IDs
```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "ids": {
      "values": [
        "pkQie5wBOLBFJypcgL_R",
        "qEQie5wBOLBFJypcgL_R"
      ]
    }
  }
}
```

4. **range** — numeric/date range filter
```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "range": {
      "timestamp": {
        "gte": "2026-02-09T00:00:00",
        "lte": "2026-02-10T00:00:00"
      }
    }
  }
}
```

5. **exists** — check if field exists
```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "exists": {
      "field": "OriginCity*"
    }
  }
}
```

6. **wildcard** — pattern matches (`*`, `?`)
```
GET /opensearch_dashboards_sample_data_flights/_search
{
  "query": {
    "wildcard": {
      "OriginCountry": {
        "value": "D?",
        "case_insensitive": true
      }
    }
  }
}
```

---
### Full-Text Queries

Used for unstructured text search:

1. **match** — analyzes terms & searches accordingly

Supports:   
- `operator`
- `minimum_should_match`
- `fuzziness`

```
GET /_search
{
  "query": {
    "match": { "OriginWeather": "Sunny" }
  }
}
```

2.  **query_string** -  Advanced search using Lucene syntax:

-  Provides field selection, wildcards, logical operators, and more.

```
GET /_search
{
  "query": {
    "query_string": {
      "query": "OriginCityName:Abu* AND FlightDelay:false"
    }
  }
}
```

---
### Compound Queries

#### 🔹 Boolean (bool) Query - Combine multiple clauses 

Used to:
- **must** → include
- **should** → optional preference
- **must_not** → exclude
- **filter** → non-scoring filter

```
GET /_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "DestAirportID": "VE05" } }
      ],
      "should": [
        { "match": { "Carrier": "Logstash Airways" } }
      ],
      "must_not": [
        { "match": { "Carrier": "OpenSearch Dashboards Airlines" } }
      ],
      "filter": {
        "range": {
          "timestamp": {
            "gte": "2026-02-09T00:00:00",
            "lte": "2026-02-10T00:00:00"
          }
        }
      },
      "minimum_should_match": 1
    }
  }
}
```

---
##  Aggregations  in OpenSearch DSL:

*  Used to summarize , group, and analyze indexed data. Unlike normal queries that return documents, aggregations return statistical results.

Usage : 
- SIEM dashboards  
- Threat analytics  
- Incident reporting  
- Behavioral analysis

### Basic Syntax :
```
GET wazuh-alerts/_search
{
  "size": 0,     - setting 0 return only agg results, not search hits
  "aggs": {      - Start of Aggregation block
    "top_source_ips": {   - Custom name choose for result
      "terms": {          - Type of Aggreagation (Ex : terms, sum, avg, ...)
        "field": "data.srcip",  - fields and other common terms
        "size": 10
      }
    }
  }
}
```

### Metric Aggs:
##### Common Types:

- **Single-Value:** Returns one number (e.g., `avg`, `sum`, `min`, `max`, `cardinality`).    
- **Multi-Value:** Returns multiple statistics at once (e.g., `stats`, `extended_stats`).

The `stats` aggregation is highly efficient as it returns `min`, `max`, `sum`, `avg`, and `count` in a single pass.
```
{
 "aggs": {
  "price_stats": {
    "stats": {
      "field": "price"
    }
  }
 }
}
```

#### EX : Average(avg) - Average responsesize , Login attempts

```
{
  "aggs": {
    "avg_bytes": {  --- Name of the agg
      "avg": {      --- Gives the avg functionality
        "field": "data.bytes"  --- fields define
      }
    }
  }
}
```

### Query + Aggregation Combined

######  * Top Attackers in Last 1 Hour

```
GET wazuh-alerts/_search
{
  "size": 0,
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-1h"
      }
    }
  },
  "aggs": {
    "top_ips": {
      "terms": {
        "field": "data.srcip",
        "size": 5
      }
    }
  }
}
```

### Nested Aggregations
Used for multi-level grouping.

###### * Top IPs Per 10-Minute Bucket
```
GET wazuh-alerts/_search
{
  "size": 0,
  "aggs": {
    "timeline": {
      "date_histogram": {
        "field": "@timestamp",
        "fixed_interval": "10m"
      },
      "aggs": {
        "top_ips": {
          "terms": {
            "field": "data.srcip",
            "size": 3
          }
        }
      }
    }
  }
}
```

|**Aggregation Type**|**Input**|**Common Examples**|**SQL Equivalent**|
|---|---|---|---|
|**Metric**|Field values|`sum`, `avg`, `min`|`SELECT AVG(price)`|
|**Bucket**|Document sets|`terms`, `date_histogram`|`GROUP BY category`|
|**Pipeline**|Other Agg results|`moving_avg`, `derivative`|Window Functions|

---
##  Real-Time Threat Detection DSL Examples

#### 1. Threat Hunting

```
GET wazuh-alerts/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "rule.description": "Failed password" }},
        { "range": { "@timestamp": { "gte": "now-1h" }}}
      ]
    }
  }
}
```

Use cases:
- Brute force detection
- Suspicious login attempts
- Lateral movement detection
---
#### 2.  IOC Searching

```
GET logs/_search
{
  "query": {
    "bool": {
      "should": [
        { "term": { "source.ip": "xxx.xxx.xxx.xxx" }},
        { "term": { "destination.ip": "xxx.xxx.xxx.xxx" }}
      ]
    }
  }
}
```

Used for:
- IP investigation
- Domain hunting
- Hash lookup

---
#### 3. Time-Based Incident Investigation

```
GET wazuh-alerts/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2026-02-19T00:00:00",
        "lte": "2026-02-19T23:59:59"
      }
    }
  }
}
```

Used for:
- Incident timeline analysis
- Forensics reconstruction
---
#### 4. Anomaly Pre-Filtering

```
GET _search
{
  "query": {
    "bool": {
      "must_not": [
        { "term": { "rule.level": 3 }}
      ]
    }
  }
}
```

