### Benchmark Results
Scale factor describes the number of rows of the fact table (the table that is hashed).
#### Managed Accessors
- setup:
  - scale factor: 10 000
  - predicates = {equals, equals}
  - commit: [92ee250467f9688a5c1c43ce972c389c9d90cccf](https://github.com/mweisgut/hyrise/commit/92ee250467f9688a5c1c43ce972c389c9d90cccf)

```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              3378412 ns    3378385 ns        173
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        5996334 ns    5994931 ns        121
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             8204518 ns    8203563 ns         86
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             11413487 ns   11413144 ns         63
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments           87412387 ns   87408920 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           117193262 ns  117164077 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           302218080 ns  302216880 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          526444197 ns  526315024 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                        2853452 ns    2853395 ns        252
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                  3895244 ns    3895167 ns        183
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                       5001512 ns    5001385 ns        137
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                        7080442 ns    7080245 ns         99
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                     48565779 ns   48555994 ns         14
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                      66916227 ns   66914179 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                     143123055 ns  143120519 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                    242798011 ns  242742311 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          3836675 ns    3836643 ns        181
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    5765210 ns    5765102 ns        121
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         6918175 ns    6918025 ns        101
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         10691896 ns   10689699 ns         66
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       72931123 ns   72930780 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       109281977 ns  109278119 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       306883693 ns  306874502 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      609324932 ns  609322062 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                    4670415 ns    4670218 ns        148
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments              7269461 ns    7269322 ns         97
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                   8725324 ns    8725261 ns         80
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                   13865321 ns   13863462 ns         51
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                 89848638 ns   89847103 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                 138102245 ns  138099026 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                 293626547 ns  293617874 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments                542314291 ns  542311579 ns          1
```
- setup:
  - scale factor: 100 000
  - predicates = {equals, equals}
  - commit: [4b2b011ef75c0bc5f1b6424e0476c3f022f7288f](https://github.com/mweisgut/hyrise/commit/4b2b011ef75c0bc5f1b6424e0476c3f022f7288f)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             73730731 ns   73314296 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       79649299 ns   79648885 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments           103185347 ns  103181196 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments            149578905 ns  149545769 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         1062805176 ns 1062784474 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          1448532343 ns 1448479356 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          3003543377 ns 3003443558 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         5625525236 ns 5625374942 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                       41532909 ns   41531653 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                 53596130 ns   53594785 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                      81322882 ns   81320832 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                      101439510 ns  101436907 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                    729273558 ns  729269864 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                     894294024 ns  894281051 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                    1691813707 ns 1691794960 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                   2710622311 ns 2710562711 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         60233235 ns   60231636 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   80809196 ns   80807247 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments       111727357 ns  111724335 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments        154155827 ns  154145850 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     1153271675 ns 1153237199 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      1561974525 ns 1561934905 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      3357390642 ns 3357296403 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     6646689415 ns 6645339086 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                   72124481 ns   72120773 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments            105472008 ns  105471437 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                 141868782 ns  141867977 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                  197223246 ns  197218350 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments               1216302156 ns 1216259636 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                1717544079 ns 1717501632 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                3411462545 ns 3410200404 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments               6028929710 ns 6028823257 ns          1
```
- setup:
  - scale factor: 1 000 000
  - predicates = {equals, equals}
  - commit: [9d04ad2bf1f107075178b5cc836af58195524aa1](https://github.com/mweisgut/hyrise/commit/9d04ad2bf1f107075178b5cc836af58195524aa1)
```

```
- setup:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [9ce937d6771234d0732599de99c5e4d3de6486e0](https://github.com/mweisgut/hyrise/commit/9ce937d6771234d0732599de99c5e4d3de6486e0) 
```

```
- setup:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [0677f73ef9d9c0e7fb2c94534d27aac4c6398b4e](https://github.com/mweisgut/hyrise/commit/0677f73ef9d9c0e7fb2c94534d27aac4c6398b4e)
```

```
- setup:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [8a39ea83891e7c5cd61f2bce69cc71c729d54378](https://github.com/mweisgut/hyrise/commit/8a39ea83891e7c5cd61f2bce69cc71c729d54378)
```

```
##### additional setups, less priority since the generated tables are based on equals predicate. 

- setup:
  - scale factor: 10 000
  - predicates = {equals, greater than}
  - commit: [5c797c9978bb3cb8b3f05241bf431f24c055d97a](https://github.com/mweisgut/hyrise/commit/5c797c9978bb3cb8b3f05241bf431f24c055d97a)
- setup:
  - scale factor: 100 000
  - predicates = {equals, greater than}
  - commit: [05f95b9d037b123220a1c7f9507f9d08c3b44986](https://github.com/mweisgut/hyrise/commit/05f95b9d037b123220a1c7f9507f9d08c3b44986)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals, greater than}
  - commit: [1c8f7a3ac07901df6434bd60a51c64d7e1fe72a7](https://github.com/mweisgut/hyrise/commit/1c8f7a3ac07901df6434bd60a51c64d7e1fe72a7)
- setup:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [58a693593ed5f20a9a3ef50d57332ecb58cb0d6a](https://github.com/mweisgut/hyrise/commit/58a693593ed5f20a9a3ef50d57332ecb58cb0d6a)
- setup:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [af4100e4cb72c5ba6f6b62962ab0ef8916a5a94e](https://github.com/mweisgut/hyrise/commit/af4100e4cb72c5ba6f6b62962ab0ef8916a5a94e)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [4a19517bd223e6546d5810f9b37f27a2929c6db0](https://github.com/mweisgut/hyrise/commit/4a19517bd223e6546d5810f9b37f27a2929c6db0)
- setup:
  - scale factor: 10 000
  - predicates = {}
  - commit: [c1e172ef93fcc90ae94dfe0cb60d27e6e683ac47](https://github.com/mweisgut/hyrise/commit/c1e172ef93fcc90ae94dfe0cb60d27e6e683ac47)
- setup:
  - scale factor: 100 000
  - predicates = {}
  - commit: [6ee7a9c56cadc9ba8af39bd67d3d5ffad5d4075a](https://github.com/mweisgut/hyrise/commit/6ee7a9c56cadc9ba8af39bd67d3d5ffad5d4075a)
- setup:
  - scale factor: 1 000 000
  - predicates = {}
  - commit: [872930b9f1b768c678dffdccaef3269635c3f873](https://github.com/mweisgut/hyrise/commit/872930b9f1b768c678dffdccaef3269635c3f873)

#### Old Hyrise Multi Predicate Join Processing
- setup:
  - scale factor: 10 000
  - predicates = {equals, equals}
  - commit: [c5f0655f5c5aad3e1b39aaf3b1c5282a03536f69](https://github.com/mweisgut/hyrise/commit/c5f0655f5c5aad3e1b39aaf3b1c5282a03536f69)
- setup:
  - scale factor: 100 000
  - predicates = {equals, equals}
  - commit: [6555551673725201dec81a0083b19a1de4ca6e20](https://github.com/mweisgut/hyrise/commit/6555551673725201dec81a0083b19a1de4ca6e20)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals, equals}
  - commit: [5b74347efd8cdd17b18b7af86feb00721dce806c](https://github.com/mweisgut/hyrise/commit/5b74347efd8cdd17b18b7af86feb00721dce806c)
- setup:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [8e781c8bbf9a61c3c5774d72ba8b8541c831565b](https://github.com/mweisgut/hyrise/commit/8e781c8bbf9a61c3c5774d72ba8b8541c831565b)
- setup:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [58b5d4d7ba4a53963878c4630db1ac4e1ea03434](https://github.com/mweisgut/hyrise/commit/58b5d4d7ba4a53963878c4630db1ac4e1ea03434)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [60838da120e0470d82fcadc2d8351b26970c4809](https://github.com/mweisgut/hyrise/commit/60838da120e0470d82fcadc2d8351b26970c4809)

##### additional setups, less priority since the generated tables are based on equals predicate. 

This processing strategy is a composition of a single hash join followed by table scans.
- setup:
  - scale factor: 10 000
  - predicates = {equals, greater than}
  - commit: [6638f581cb7931cabde52a58bdd4d80be44f91c8](https://github.com/mweisgut/hyrise/commit/6638f581cb7931cabde52a58bdd4d80be44f91c8)
- setup:
  - scale factor: 100 000
  - predicates = {equals, greater than}
  - commit: [c5cc5b157993ac309f42a35be7c24654b3debdb8](https://github.com/mweisgut/hyrise/commit/c5cc5b157993ac309f42a35be7c24654b3debdb8)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals, greater than}
  - commit: [b06c22129f28a42bdf36905fabac917e695a9d07](https://github.com/mweisgut/hyrise/commit/b06c22129f28a42bdf36905fabac917e695a9d07)
- setup:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [5fc31d1dd628ee0bb376a6ff1f0d59ef7676cd54](https://github.com/mweisgut/hyrise/commit/5fc31d1dd628ee0bb376a6ff1f0d59ef7676cd54)
- setup:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [3f253f0162cdd68f5a5e3426adeb88b0b2869487](https://github.com/mweisgut/hyrise/commit/3f253f0162cdd68f5a5e3426adeb88b0b2869487)
- setup:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [84f66c3c78fcdc2983028b1b2f82712bb18419a2](https://github.com/mweisgut/hyrise/commit/84f66c3c78fcdc2983028b1b2f82712bb18419a2)
- setup:
  - scale factor: 10 000
  - predicates = {}
  - commit: [8ba96db7fae03ca24df451da3b60dc16f6863c8f](https://github.com/mweisgut/hyrise/commit/8ba96db7fae03ca24df451da3b60dc16f6863c8f)
- setup:
  - scale factor: 100 000
  - predicates = {}
  - commit: [2dbbf74864520aa660b85d24c701c74756261276](https://github.com/mweisgut/hyrise/commit/2dbbf74864520aa660b85d24c701c74756261276)
- setup:
  - scale factor: 1 000 000
  - predicates = {}
  - commit: [eae6ba4dfb5ee8dbe096a0100d824660526c4837](https://github.com/mweisgut/hyrise/commit/eae6ba4dfb5ee8dbe096a0100d824660526c4837)