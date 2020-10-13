Features that will exist, someday.

| Status | Description |
|--------|-------------|
| 🤔     | Currently under development |
| ⏳     | No plans to implement yet |


## 🤔 Derived-attribute filters

### Summary

Attributes derived from the graph, not from the data (e.g. degree, betweenness centrality, etc)

### Proposed Notation

Prefix derived attributes with !:

```C
A.!degree > 5
```

Bracket notation: 

```C
A -> B 

degree{my_node} > 5
```

## 🤔 N-hop relations

### Summary

`A -> dont_care_B -> dont_care_C -> D` becomes `A -(2)-> D`