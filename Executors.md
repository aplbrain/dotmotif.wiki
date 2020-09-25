## Currently-supported graph management tools

| GDB                                                                            | QL      | Comments                 |
| ------------------------------------------------------------------------------ | ------- | ------------------------ |
| [GrandIso](https://github.com/aplbrain/grandiso-networkx) (`GrandIsoExecutor`) | (No QL) | Supported                |
| [neuPrint](neuprint.janelia.org/) (`NeuPrintExecutor`)                         | Cypher  | Supported July 2020, #76 |
| [Neo4j](https://neo4j.com/) (`Neo4jExecutor`)                                  | Cypher  | Supported                |
| [networkx](networkx.github.io/) (`NetworkXExecutor`)                           | (No QL) | Supported. Tentative `Grand.nx` support. |


## New graph management systems under consideration

| GDB                                        | QL                                                                                    | Comments                                                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cayley                                     |                                                                                       |                                                                                                                                                                |
| [Nebula](https://nebula-graph.io/en/)      | [nGQL](https://docs.nebula-graph.io/manual-EN/1.overview/1.concepts/2.nGQL-overview/) | Written in C++, custom query language.                                                                                                                         |
| [Neptune](https://aws.amazon.com/neptune/) |   Gremlin                                                                                    | As of the time of writing, there is no way to run this cost-effectively without provisioning and managing VM-equivalents, which is out-of-scope for this work. |
| python-igraph                              |  (No QL)                                                                                     | Does it make sense to have _two_ Python libraries supported (vs supporting another gdb)?                                                                       |

[More graph databases here.](https://docs.google.com/spreadsheets/d/1XGapLHpSd2Ta8019VlwYX-K-n7QqgrVkmxvU4Ws8lHc/edit#gid=0)
