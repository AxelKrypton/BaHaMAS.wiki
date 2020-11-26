The structure of `BaHaMAS` is relatively simple and can be drawn in the following way.

<div align="center">

```mermaid

graph TD
  A[/BaHaMAS\]:::main --> B(Generic code)
  B:::generic --> IL{{"LQCD software Interface"}}:::interfaceL
  A -.-> IS
  A -.-> IL
  B --> IS{{"Schedulers Interface"}}:::interfaceS
  subgraph IMPL["#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>#160;<br/>Implementations"]
    D(SLURM):::implemS
    E(CL2QCD):::implemL
    F(openQCD-FASTSUM):::implemL
  end
  IS --> D
  IL --> E
  IL --> F

  classDef main fill:#32cd32;
  classDef generic fill:#ff9000;
  classDef interfaceL fill:#d0ffff;
  classDef implemL fill:#00bfff;
  classDef interfaceS fill:#ffffe0;
  classDef implemS fill:#ffff6f;
  classDef Invisible fill:#fff,stroke-dasharray:0 10
  classDef red fill:#fafafa
  class IMPL red
```

</div>