`BaHaMAS` was born back in time as a collection of scripts and at the beginning it was highly specialized, since the only use case was to use it help the daily work of the authors, namely to run it in the most specific possible setup. However, the number of new required features was pretty large and it became soon clear that a way better design was needed. Moreover, in its nature the software had to be flexible, since it was likely to have to extend it in the future. In this spirit lots of refactoring work has been constantly done in the last years and the abstract functionality was finally completely disentangled from the low-level implementation, which depends on one hand on which scheduler is used and on the other hand which LQCD software has to be run. 

At the moment, the structure of `BaHaMAS` is relatively simple and can be drawn in the following way. At the top-level the `BaHaMAS` executable is found, which is also the entry point for the new developer to read the code. There, different small blocks of codes referring to the several available execution modes can be found in a big `case` construct. Each block is made of function calls which are small abstract tasks, which are implemented in **Generic Code**. Here, in turn, other operations are carried out and at some point the type of scheduler or the LQCD software plays a role in the implementation. This is then disentangled from the generic code via an interface, whose task is then to call the correct function from the implementation at lower level. Such _correct call_ is made at run-time, depending on how the user runs or set up `BaHaMAS`.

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

Few comments about the diagram above are probably helpful.

* The dashed arrow connecting the `BaHaMAS` executable to the interfaces is meant to emphasize that some specific functionality might be called directly at the top-level, but this is rather a corner case.

* The interfaces are the place where to read in order to understand which functions must be added either to provide an implementation for a new scheduler or to support a new LQCD software.
