There is an important distinction between subgraph _isomorphism_ and subgraph _monomorphism_. In this page we will discuss both, but you should not treat this as a formal mathematical guide/proof/definition. For that, I recommend the Wikipedia pages on [Monomorphism](https://en.wikipedia.org/wiki/Monomorphism) and [Isomorphism](https://en.wikipedia.org/wiki/Isomorphism).

If you've been using another search algorithm and you can't figure out why you're getting the wrong number of search results (or [maybe no query results at all](https://stackoverflow.com/questions/60820193/networkx-digraphmatcher-returns-no-results-on-directed-graphs/60822751#60822751)!), you may have found the culprit.

> **Interactive examples in Binder:**
>
> [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gist/j6k4m8/0c02425a2efebef9dfe27f28b23d1703/HEAD)

## High-Level Differences

Subgraph isomorphisms and subgraph monomorphisms are similar in that they are both mappings of a subgraph structure to subsets of vertices in a host graph. But whereas monomorphism mappings occur ANY time the subgraph appears, isomorphisms relate ONLY to when the induced subgraph of the match in the host is a perfect match to the motif.

Let's look at an example. Suppose we have the following host graph:

![image](https://user-images.githubusercontent.com/693511/154497170-31c9954d-498a-406a-b6d4-46997b89f541.png)

And the following motif:

![image](https://user-images.githubusercontent.com/693511/154497133-82d1a60b-79f7-4daf-8450-9525bb7317c8.png)

If we are searching for _monomorphisms_, then both of these mappings are valid (this is not an exhaustive list of matches!):

![image](https://user-images.githubusercontent.com/693511/154497076-de744e4d-34b5-46ac-a920-768bf915bde4.png)
![image](https://user-images.githubusercontent.com/693511/154497397-180912f1-52fb-442d-ac3d-e990d86275d1.png)

But if we are searching for _isomorphisms_, this is NOT a valid mapping, because there is an edge between motif nodes that we didn't ask for explicitly:

![image](https://user-images.githubusercontent.com/693511/154500149-14adccd3-3602-4ae5-b088-bf9604a416c3.png)


## Implementation Differences

Depending on the underlying implementation, it can be much faster to search for isomorphisms than monomorphisms because the type of edge illustrated above can help disqualify a potential match earlier in the process. But this is highly dependent upon the subgraph search implementation, and you may find very little practical difference in time-cost in most graphs. 

When performing searches using DotMotif, the default behavior is to search for monomorphisms. You can explicitly request isomorphism mappings from certain Executors: For more details, check [the documentation on the Executor](https://github.com/aplbrain/dotmotif/tree/master/docs/reference/executors).

## Considerations for Motif Search

When looking for motifs in certain application areas such as connectomics, the distinction between isomorphisms and monomorphisms can become very important. For example, there is a big difference between saying "these two neurons _may_ share a synapse" (monomorphism) and "I know for certain that these neurons do NOT share a synapse" (isomorphism). When the case is mixed, i.e., you might know about some edges but not others, DotMotif's syntax has a "no-edge" operator that lets you stay agnostic about most edges, but fix the behavior of others:

```yml
A -> B # There MUST BE an edge between A and B
B -> C # There MUST BE an edge between B and C
A !> C # There CANNOT be an edge from A to C
# There CAN be an edge from C to A
```

This is recommended in most cases, as it enables you to be as specific as you can be, but not more. In other words, DotMotif will optimize your motif query based upon all available information, and if you specify "no-edge" lines like this, you will get a more performant query, regardless of whether you've requested isomorphisms or monomorphisms.

## Further Reading

* Stack Overflow: [Subgraph monomorphism in NetworkX](https://stackoverflow.com/a/60822751/979255)
* Stack Overflow: [What's the Difference Between ...](https://stackoverflow.com/a/459879/979255)