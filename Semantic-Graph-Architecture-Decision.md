Graphs were always mysterious to me so why not do some wild shit with it ;D. I want to be honest about what that means. It means I'm going ahead in this direction, not that I've tested this design at scale or had anyone else check it over. This is a one-person project, so there's no second reviewer catching my blind spots — which is exactly why I've tried to write down my own doubts below instead of skipping them. Some of the notes further down are places where I'm guessing, not places where I have proof. It is just me and free LLMs going back and forth on topics and a little light reading on articles I find online. I plan to revisit those guesses once the first working piece (G1, below) gives me real data.

## Scope

This document is me explaining to myself (and to anyone reading this wiki later thanks to free LLMs) why I want to add a graph-based semantic layer to the project, and being upfront about which parts of that reasoning are solid and which parts are just a hunch for now.

My short-term goal is a **Code Semantic Auditor** for LLM-generated code. In plain terms: a tool that looks at code written by a language model and checks whether it follows my project's architectural rules, not just whether it runs or passes tests.

My long-term goal is much less certain. I'd like to reuse the same graph system for other things later: scientific document processing, knowledge extraction, citation tracking, provenance management, auditing LLM-generated text in general, LaTeX generation, and eventually formal verification with tools like Lean.

```mermaid
flowchart LR
    A[Code Semantic Auditor<br/>near-term, concrete] --> C[Shared Semantic Graph Core]
    C -.hoped for.-> B[Scientific document processing,<br/>citation tracking, provenance,<br/>LaTeX generation, formal verification<br/>long-term, uncertain]
```

**A note worth reading.** Putting a code-auditing tool and a scientific-knowledge tool under one "semantic graph" plan is a real risk, not just a big ambition, and it's a risk I'm taking mostly alone, which makes it worth naming clearly. These are different problems. They need different kinds of nodes, they break in different ways, and I'll use the graph for different reasons depending on which one I'm working on. I'm assuming one shared design can serve both, but that's an assumption, not something I know yet. Tools built to do "everything" often end up doing nothing very well, because the ideas that make code analysis useful (calls, scopes, types) are not the same ideas that make scientific claims useful (evidence, arguments, citations). A safer way for me to think about this: let the scientific use case shape where I leave room to extend the design, but not treat it as an equal requirement from day one.

## Problem Statement

LLM-generated code needs more than a syntax check and a test run. I want the system to keep track of:

- architectural boundaries
- component responsibilities
- contracts
- authority restrictions
- information flow
- design decisions

My reasoning is that a graph is needed because meaning lives in the relationships between things, not in the things by themselves. A function is partly defined by what it calls, what calls it, and what state it's allowed to touch.

**A note worth reading.** This is a fair idea, but I've stated it here as if it were already proven, when it's really just my opinion. A lot of this relationship tracking already exists without being called a "semantic graph." Control-flow graphs, call graphs, and syntax trees are graphs too, in the plain mathematical sense, and tools like linters, type checkers, and dependency checkers already catch a good chunk of the problems on my list — type systems catch bad contracts, taint analysis catches bad information flow, tools like ArchUnit or dependency-cruiser catch broken module boundaries. This section would be stronger if I said plainly what those tools miss. My best guess: most static analysis tools work one language at a time and only look at structure, while I want one shared, queryable model of *why* code exists and what decision it reflects — which is closer to a documentation and traceability problem than a plain analysis problem. As it's written now, someone could fairly ask me "why not just use an existing static analysis tool plus a good linter config," and I haven't answered that yet.

## Selected Graph Model

The model I've picked is a directed attributed multigraph:

G = (V, E, R, A)

where:

- V = entities/nodes
- E = relationships/edges
- R = relationship types
- A = attributes

Examples:

- Software: `main.py IMPORTS research.evidence`
- Execution: `main.py CALLS get_reading_summary()`
- Scientific: `Claim001 SUPPORTED_BY Paper001`

Drawn out, those three examples look like this:

```mermaid
graph LR
    main[main.py] -- IMPORTS --> evidence[research.evidence]
    main -- CALLS --> summary["get_reading_summary()"]
    Claim001 -- SUPPORTED_BY --> Paper001
```

Here's roughly what that looks like as plain Python, before any graph library gets involved:

```python
from dataclasses import dataclass, field

@dataclass
class SemanticNode:
    id: str
    kind: str                     # e.g. "module", "function", "claim"
    attributes: dict = field(default_factory=dict)

@dataclass
class SemanticEdge:
    source: str                   # SemanticNode.id
    target: str                   # SemanticNode.id
    relation: str                 # e.g. "IMPORTS", "CALLS", "SUPPORTED_BY"
    attributes: dict = field(default_factory=dict)

# main.py IMPORTS research.evidence
edge = SemanticEdge(source="main.py", target="research.evidence", relation="IMPORTS")
```

I chose a multigraph (rather than a simple graph) because two entities can be connected by more than one kind of relationship at the same time. For example, module A might both `IMPORT` and `CALL` module B. A simple graph would force those into one edge and lose information — with the classes above, that's just two separate `SemanticEdge` objects with the same source and target but a different `relation`.

**A note worth reading.** This is a normal and defensible choice. It's very close to what the code-analysis world calls a **Code Property Graph (CPG)** — a graph that merges the syntax tree, the control-flow graph, and the data-flow graph into one structure with typed nodes and edges. This idea was introduced by Fabian Yamaguchi and others, and it's already built as an open-source tool called Joern. It would be worth me comparing this plan against CPGs directly instead of starting from zero, because CPGs already solve problems I haven't dealt with yet: how to combine syntax, control flow, and data flow into one graph without it turning into a mess, how to make it work across different programming languages, and how to query it fast on large codebases. There's a real chance I end up building a weaker copy of something that already exists and is already tested. On the "Scientific" example — `Claim001 SUPPORTED_BY Paper001` — this is thinner than what scientific provenance work usually needs (more on this below). Real evidence links usually need extra detail: how confident the support is, whether it supports or contradicts, and which exact passage is being cited. None of that fits in my plain triple or my plain `SemanticEdge` above — I'd need to put that detail in the `attributes` dict, and I haven't decided yet what goes in there.

## RDF and OWL Compatibility

I want the semantic graph to work with RDF.

RDF gives you the basic triple: Subject → Predicate → Object.

OWL adds rules and meaning on top of RDF. For example:

> ApplicationComponent cannot mutate ScientificState.

The benefit I'm after is that this lets the system catch architectural violations, not just record structure — it would notice not just that a mutation happened, but that the mutation wasn't allowed.

```mermaid
graph LR
    subgraph RDF triple
        S[ApplicationComponent] -- mutates --> O[ScientificState]
    end
    O -. "OWL rule says: not allowed" .-> S
```

**A note worth reading.** Working with RDF is a reasonable long-term goal, but it comes with real costs that I've skipped over here. OWL reasoning, especially the more expressive parts of OWL, does not scale well. Large OWL knowledge bases with rich rules run into real performance walls — that's exactly why lighter versions like OWL-RL and OWL 2 EL exist, and why systems built for scale, like SAOR ("Scalable Authoritative OWL Reasoning"), had to deliberately cut down the rules they support just to run on web-sized data. OWL also has a reputation for being hard to use on its own: papers on the topic describe it as complex and hard for people without a background in logic to write and debug correctly. That matters a lot for me specifically, since I'm the only one who'll be maintaining this — I'm not an ontology specialist, and future-me debugging this at 11pm won't be either. I should say clearly which part of OWL (if any) I'm actually targeting, and treat "works with RDF" and "uses OWL reasoning" as two separate decisions with very different price tags. Exporting to RDF is cheap and low-risk. Relying on OWL reasoning to catch architecture violations is a much bigger and less certain bet — one I could likely put off for a long while by using something simpler, like a small rule engine or hand-written graph queries, before OWL's extra power is actually needed.

## Future Formal Verification

My long-term plan looks like this:

Semantic Graph → OWL Ontology → Formal Specification → Lean Verification

```mermaid
flowchart LR
    A[Semantic Graph] --> B[OWL Ontology]
    B --> C[Formal Specification]
    C --> D[Lean Verification]

    style A fill:#dfe,stroke:#333
    style B fill:#eef,stroke:#333
    style C fill:#fee,stroke:#333,stroke-dasharray: 5 5
    style D fill:#fee,stroke:#333,stroke-dasharray: 5 5
```

The last two boxes are dashed on purpose here — they're the parts I have the least confidence in actually reaching.

I want to be clear that my goal right now is not to generate formal proofs, only to build stable structures that could be formalized later. That's a fair and important thing for me to keep saying, and I should keep it front and center so I don't quietly start treating it as a near-term deliverable.

**A note worth reading.** This section is honest about being a long shot, and it should stay that way, because the gap between "a graph of code relationships" and "a proof checked by Lean" is bigger than the arrow diagram makes it look. There are two separate hard problems hiding in that gap. First, there's the problem of getting the specification right in the first place. Even in well-known, successful formal verification projects, matching the formal spec to what the system is actually supposed to do is hard and takes a lot of back-and-forth — the seL4 microkernel project, one of the most cited examples of formal verification working, needed a lot of iteration just to get the spec to match the intended behavior. The wider research on formal methods has long pointed out that a "verified" system is only correct relative to its spec, and a wrong spec can hide bugs just as easily as bad code can. Second, a tool like Lean checks that a proof is logically valid, but it can't tell me whether the statement being proved is actually the thing I wanted proved. So I could end up with a fully checked, correct-looking proof of the wrong claim, if my translation from "what I meant" to "what I wrote in Lean" went wrong somewhere. For me, that means the hardest part of that arrow diagram isn't a graph engineering problem at all — it's the much harder problem of turning architectural intent into precise logic, and no amount of graph tooling makes that easier for a solo project. It would help me to say this plainly in the roadmap, and to treat Lean verification as a distant, low-confidence idea rather than something I'm building toward on a schedule.

## Graph Library Strategy

I want to keep the semantic graph model separate from any one graph library. Proposed structure:

Semantic Graph Model → Graph Backend Adapter → Graph Processing Library

```mermaid
flowchart TD
    Model[Semantic Graph Model] --> Adapter[Graph Backend Adapter]
    Adapter --> NX[NetworkX<br/>prototyping]
    Adapter --> IG[igraph<br/>production analysis]
    Adapter --> GT[graph-tool<br/>massive graphs]
    Adapter --> SNAP[SNAP<br/>fast algorithms]
    Adapter --> SciPy[SciPy<br/>sparse/numeric ops]
```

Candidate libraries:

- **NetworkX** — good for prototyping, development, small and medium graphs, and works well inside the Python ecosystem.
- **igraph** — built for production-scale graph analysis, clustering, and centrality.
- **graph-tool** — built for very large graphs and heavy computation.
- **SNAP** — built for fast graph algorithms.
- **SciPy** — sparse graph operations and numerical analysis.

A minimal version of the adapter idea, so `SemanticGraph` doesn't care which backend is underneath:

```python
from abc import ABC, abstractmethod

class GraphBackendAdapter(ABC):
    @abstractmethod
    def add_node(self, node: SemanticNode) -> None: ...

    @abstractmethod
    def add_edge(self, edge: SemanticEdge) -> None: ...

    @abstractmethod
    def neighbors(self, node_id: str) -> list[str]: ...


class NetworkXAdapter(GraphBackendAdapter):
    def __init__(self):
        import networkx as nx
        self._g = nx.MultiDiGraph()

    def add_node(self, node: SemanticNode) -> None:
        self._g.add_node(node.id, kind=node.kind, **node.attributes)

    def add_edge(self, edge: SemanticEdge) -> None:
        self._g.add_edge(edge.source, edge.target, relation=edge.relation, **edge.attributes)

    def neighbors(self, node_id: str) -> list[str]:
        return list(self._g.successors(node_id))
```

**A note worth reading.** Keeping the model separate from any one library is good practice and worth keeping — it stops me from getting locked into one library's way of doing things this early. That said, the speed difference between these libraries is much bigger than my bullet list makes it sound, and it's worth spelling out so I pick a backend based on numbers, not a guess. In one commonly cited test, on a directed graph with about 40,000 nodes and 300,000 edges, NetworkX took around 10 seconds to compute PageRank, while igraph took about 0.07 seconds, and graph-tool with multiple threads took a small fraction of a hundredth of a second. On betweenness centrality in the same test, NetworkX took hours where graph-tool took under two minutes. A separate, bigger benchmark across several real datasets found NetworkX was consistently ten to a hundred times slower than igraph, graph-tool, SNAP, and NetworKit on tasks like PageRank, k-core, and connected components. None of this means NetworkX is a bad pick for G1 — for prototyping, and for graphs in the low thousands of nodes, which is likely where my own codebase's graph will sit for a long time, its ease of use is worth more than raw speed, and these benchmarks are usually run on graphs much bigger than a typical codebase's dependency graph. But I should be honest with myself that "swap the backend later" isn't completely free. NetworkX's plain-Python design shapes how I'll naturally write the adapter code, and some of that convenience — like attaching any Python object to a node — doesn't carry over cleanly to the C/C++-based libraries. So I need to keep the `GraphBackendAdapter` boundary strict from the start if I want a later swap to actually be easy. It's also worth pointing out SciPy is a different kind of thing from the other four — it doesn't have a graph object model at all, only sparse-matrix tools that a graph can be turned into for specific number-crunching. It's less a peer to NetworkX/igraph/graph-tool/SNAP and more of a fallback for math-heavy operations.

## Implementation Roadmap

```mermaid
flowchart TD
    G1[G1 Semantic Graph Core] --> G2[G2 NetworkX Backend]
    G2 --> G3[G3 Connect Current Code Auditor]
    G3 --> G4[G4 RDF Export]
    G4 --> G5[G5 OWL Ontology Layer]
    G3 --> G7a[G7 rules, traversal-only version]
    G2 --> G6[G6 Graph Backend Benchmarking]
    G5 --> G7[G7 Semantic Reasoning Rules, full version]
    G6 -.-> G2

    style G7a fill:#dfe,stroke:#333
    style G5 fill:#fee,stroke:#333,stroke-dasharray: 5 5
```

I added a second, dashed path into G7 above (`G7a`) because, as I note further down, I don't think the rule-checking step actually needs to wait for G4/G5 — I can try it directly on top of G2 first.

### G1 — Semantic Graph Core

Create:

- `SemanticNode`
- `SemanticEdge`
- `SemanticGraph`
- serialization

No external graph library needed at this stage — the sketch above (`SemanticNode` / `SemanticEdge`) is basically this step. A minimal `SemanticGraph` with JSON serialization might look like:

```python
import json
from dataclasses import asdict

class SemanticGraph:
    def __init__(self):
        self.nodes: dict[str, SemanticNode] = {}
        self.edges: list[SemanticEdge] = []

    def add_node(self, node: SemanticNode) -> None:
        self.nodes[node.id] = node

    def add_edge(self, edge: SemanticEdge) -> None:
        self.edges.append(edge)

    def to_json(self) -> str:
        return json.dumps({
            "nodes": [asdict(n) for n in self.nodes.values()],
            "edges": [asdict(e) for e in self.edges],
        }, indent=2)
```

**A note worth reading.** Starting without a dependency is a good call — it puts off the NetworkX-vs-igraph-vs-graph-tool question until I have real work to test against, instead of guessing early. The main risk here is leaving the node and edge design too loose before real code starts depending on it. Things like attribute names, the list of relationship types, and how I tell if two `SemanticNode`s are "the same" across two audit runs of a changing codebase — these are cheap for me to get right now and expensive to fix once G3 (below) starts writing real data against them.

### G2 — NetworkX Backend

Turn on graph computation through the adapters built in G1 — the `NetworkXAdapter` sketched above is a first pass at this.

**A note worth reading.** As above, a reasonable default given the likely size of my codebase's graph, but I should set a clear trigger for reconsidering — for example, "if the full-project graph goes past N nodes, or an analysis takes longer than M seconds, go test igraph" — instead of leaving that point undefined and just noticing years later that it's slow.

### G3 — Connect Current Code Auditor

Turn imports, symbols, and findings into `semantic_graph.json`.

**A note worth reading.** This is the step where the plan meets real code, and it's likely to change my earlier design more than any other step. Real codebases have messy cases — dynamic imports, reflection, generated code — that don't fit neatly into a clean `IMPORTS`/`CALLS` model. It may help me to treat G3 as a step that tests the design, not just a step that implements it, and to be ready to change G1's schema based on what it turns up.

### G4 — RDF Export

Generate `semantic_graph.ttl`.

Using `rdflib`, turning my nodes and edges into RDF triples is fairly mechanical:

```python
from rdflib import Graph, Namespace, RDF, Literal

EX = Namespace("http://example.org/semgraph#")

def to_rdf(graph: SemanticGraph) -> Graph:
    g = Graph()
    for node in graph.nodes.values():
        subj = EX[node.id]
        g.add((subj, RDF.type, EX[node.kind]))
        for key, value in node.attributes.items():
            g.add((subj, EX[key], Literal(value)))
    for edge in graph.edges:
        g.add((EX[edge.source], EX[edge.relation], EX[edge.target]))
    return g

# rdf_graph.serialize(destination="semantic_graph.ttl", format="turtle")
```

**A note worth reading.** Exporting to Turtle is a fairly cheap, low-risk step, and a sensible way for me to get RDF compatibility without committing to OWL reasoning yet — see the RDF/OWL section above for why that difference matters.

### G5 — OWL Ontology Layer

Define entities (`SoftwareComponent`, `ApplicationComponent`, `ScientificComponent`, `RetrievalComponent`) and relations (`imports`, `calls`, `creates`, `reads`, `writes`, `mutates`).

```mermaid
classDiagram
    SoftwareComponent <|-- ApplicationComponent
    SoftwareComponent <|-- ScientificComponent
    SoftwareComponent <|-- RetrievalComponent

    ApplicationComponent ..> ScientificComponent : imports, calls, creates,\nreads, writes, mutates
```

**A note worth reading.** This is where the cost of OWL stops being theoretical for me. Before building a full ontology layer, it would be worth trying the "forbidden dependency" rules from G7 as plain graph queries or a simple rules engine first (see the code snippet under G7), and only reaching for OWL if that turns out not to be enough. I should let a concrete need justify OWL's complexity, not adopt it just because it's the standard way to add "semantic meaning."

### G6 — Graph Backend Benchmarking

Benchmark NetworkX, igraph, graph-tool, SNAP, and SciPy on graph size, density, operation type, and how often each operation runs.

**A note worth reading.** Good that I've planned this as its own step, with real evidence gathered, instead of just assumed. The benchmarks mentioned earlier give me a decent starting method — compare loading time, shortest path, centrality/PageRank, and clustering across realistic graph sizes — rather than my having to work it out from scratch.

### G7 — Semantic Reasoning Rules

Add checks for forbidden dependencies, authority violations, contract violations, and information loss.

A forbidden-dependency check doesn't need OWL — it's a plain traversal over whatever G2 already built:

```python
def find_forbidden_mutations(adapter: NetworkXAdapter, forbidden: set[tuple[str, str]]) -> list[tuple[str, str]]:
    """forbidden: set of (source_kind, target_kind) pairs that must never MUTATE."""
    violations = []
    for source, target, data in adapter._g.edges(data=True):
        if data.get("relation") != "MUTATES":
            continue
        source_kind = adapter._g.nodes[source].get("kind")
        target_kind = adapter._g.nodes[target].get("kind")
        if (source_kind, target_kind) in forbidden:
            violations.append((source, target))
    return violations
```

**A note worth reading.** This is the step that actually delivers on my stated goal — catching architectural violations in LLM-generated code. It's worth pointing out that it doesn't strictly need everything that comes before it (G4/G5's RDF/OWL layer). A rule like "ApplicationComponent cannot mutate ScientificState" can be checked directly by walking the graph built in G1/G2, the way the snippet above does, with no OWL reasoner involved. It may be worth me trying G7-style rules earlier, directly on top of G2, to get real evidence about whether the rules actually need OWL's extra power before building the ontology layer in G5.

## Final Architecture Decision

I'll move forward with:

- an RDF-compatible semantic graph model
- an OWL-compatible ontology layer
- a graph architecture that isn't tied to one backend library
- room for future formal verification

The first thing I'm building is G1: Semantic Graph Core.

**A note worth reading.** Given the notes above, it might be more honest for me to phrase this decision a bit differently: I'll build a semantic graph model that isn't tied to one backend library, with RDF export and OWL reasoning as *options* to use if and when the rules I need in G7 actually call for them, and with Lean-based formal verification treated as a distant, unscheduled idea rather than a planned deliverable. This isn't me backing out of the roadmap — it's the same roadmap, written in a way that makes clear which parts are solid engineering work I'm already committed to (G1–G4, G6, and rule-checking by graph traversal in G7) and which parts are open bets (G5's OWL layer, and the formal-verification step) that should earn their place with evidence from the earlier steps before I sink much time into them.

## Guiding Principle

Every entity should be described by:

- what it is
- what it relates to
- how it was transformed

The graph layer is meant to support auditing LLM-generated code now, and scientific knowledge work later.

A rough idea of "how it was transformed" using PROV-O terms instead of inventing my own scheme:

```mermaid
graph LR
    Agent(["Agent<br/>(e.g. LLM / script)"]) -- wasAssociatedWith --> Activity["Activity<br/>(the transformation)"]
    Activity -- used --> EntityBefore["Entity<br/>(before)"]
    Activity -- wasGeneratedBy --> EntityAfter["Entity<br/>(after)"]
```

```python
from rdflib import Graph, Namespace, RDF

EX = Namespace("http://example.org/semgraph#")
PROV = Namespace("http://www.w3.org/ns/prov#")

def record_transformation(g: Graph, entity_id: str, activity_id: str, agent_id: str) -> None:
    g.add((EX[entity_id], RDF.type, PROV.Entity))
    g.add((EX[activity_id], RDF.type, PROV.Activity))
    g.add((EX[agent_id], RDF.type, PROV.Agent))
    g.add((EX[entity_id], PROV.wasGeneratedBy, EX[activity_id]))
    g.add((EX[activity_id], PROV.wasAssociatedWith, EX[agent_id]))
```

**A note worth reading.** "How it was transformed" is carrying a lot of weight here and is probably the least worked-out idea in the whole document. It points toward provenance tracking — tracking where something came from and how it changed — which already has a mature answer: a W3C standard called PROV-O, built specifically to describe entities, the activities that created or changed them, and the people or systems responsible, written in OWL2 and meant to be reused across different fields. If I want to track transformation history in the graph, PROV-O (or a lighter version of it, like the snippet above) is a natural thing for me to borrow from instead of inventing a new scheme from scratch. It would also give the scientific-document side of my roadmap — citation tracking, provenance management — a head start, since PROV-O is already used for exactly that in projects like Bio2RDF and various nanopublication systems.

---

## Further Reading

**Graph representations of code**
- Yamaguchi, F. et al., "Modeling and Discovering Vulnerabilities with Code Property Graphs" (the original CPG paper) — on merging syntax trees, control flow, and data flow into one queryable graph. Overview: https://en.wikipedia.org/wiki/Code_property_graph
- Joern — the open-source tool for building and querying CPGs: https://joern.io
- "Representing LLVM-IR in a Code Property Graph" (Küchler & Banse) — on extending CPGs across languages: https://arxiv.org/abs/2211.05627

**RDF, OWL, and reasoning at scale**
- W3C RDF primer: https://www.w3.org/TR/rdf11-primer/
- W3C OWL 2 overview: https://www.w3.org/TR/owl2-overview/
- Hogan, Harth & Polleres, "Scalable Authoritative OWL Reasoning for the Web" — on the trade-offs of OWL reasoning at large scale: https://researchrepository.universityofgalway.ie/entities/publication/8e001e3c-73cd-4c2e-9485-ceaad72a5119
- "Rethinking OWL Expressivity: Semantic Units for FAIR and Cognitively Interoperable Knowledge Graphs" — on why OWL is hard to use compared to plainer graph formats: https://arxiv.org/abs/2407.10720

**Graph library performance**
- graph-tool's own comparison of NetworkX, igraph, and graph-tool: https://graph-tool.skewed.de/performance.html
- "Benchmark of popular graph/network packages" — a wider comparison including SNAP and NetworKit: https://www.r-bloggers.com/2019/05/benchmark-of-popular-graph-network-packages/

**Provenance modeling**
- W3C PROV-O specification: https://www.w3.org/TR/prov-o/
- W3C PROV primer: https://www.w3.org/TR/prov-primer/

**Formal verification and the gap between intent and spec**
- Lean 4 documentation and theorem-proving guide: https://leanprover.github.io/theorem_proving_in_lean4/
- Klein, G. et al., "seL4: Formal Verification of an OS Kernel" — a well-known account of how much work it takes to get a formal spec right: https://sel4.systems/Info/Docs/seL4-report.pdf
- Beg, O'Donoghue & Monahan, "Leveraging LLMs for Formal Software Requirements: Challenges and Prospects" — on the gap between plain-language requirements and formal specs: https://arxiv.org/abs/2507.14330

**Existing tools that already do some of this**
- ArchUnit (Java architecture testing library): https://www.archunit.org
- dependency-cruiser (JavaScript/TypeScript dependency rule checking): https://github.com/sverweij/dependency-cruiser

**Python libraries referenced in the snippets above**
- NetworkX docs: https://networkx.org/documentation/stable/
- rdflib docs: https://rdflib.readthedocs.io/
