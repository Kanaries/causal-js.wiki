# causal.js Wiki

causal.js is a JavaScript and TypeScript toolkit for learning causal graphs from data and reasoning about intervention effects. The core library runs in Node.js and browsers. [Installation and quick start](https://github.com/Kanaries/causal-js#quick-start)

## Causal discovery

- **PC** learns a graph from conditional independence tests. The guide walks through skeleton search, collider orientation, and reading a CPDAG, with a runnable example. [PC algorithm](https://github.com/Kanaries/causal-js/wiki/PC-Algorithm)
- The discovery catalog lists the algorithms shipped in `@kanaries/causal`, their assumptions, and their worker support. [Supported algorithms](https://github.com/Kanaries/causal-js#supported-algorithms)

## From a graph to an effect

- Start with `discoverGraph()` and follow the workflow through graph resolution, adjustment, identification, and validation. [End-to-end workflow](https://github.com/Kanaries/causal-js/blob/main/docs/tasks/end-to-end-workflow.md)
- Choose how to handle unresolved orientations before running DAG-based tasks. [From discovery to causal tasks](https://github.com/Kanaries/causal-js/blob/main/docs/tasks/discovery-to-tasks.md)
- For symbolic identification on a directed acyclic graph or an acyclic directed mixed graph, see the experimental complete ID backend. [Complete ID](https://github.com/Kanaries/causal-js/blob/main/docs/tasks/id-identification.md)

## Reference

- [Graph IR format](https://github.com/Kanaries/causal-js/blob/main/docs/graph-ir-format.md)
- [Task result contract](https://github.com/Kanaries/causal-js/blob/main/docs/tasks/result-contract.md)
- [External regression and parity testing](https://github.com/Kanaries/causal-js/blob/main/docs/testing/external-regression.md)
