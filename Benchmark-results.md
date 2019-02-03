### Benchmark Results
Scale factor describes the number of rows of the fact table (the table that is hashed).

Run on (32 X 2500 MHz CPU s)  
CPU Caches:  
  L1 Data 32K (x32)  
  L1 Instruction 32K (x32)  
  L2 Unified 256K (x32)  
  L3 Unified 25600K (x32)  
  
#### Managed Accessors, optimized probing phase for single predicate
- setup MAP_1_10: 2.2.19, 21:10
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [f993711eb7f90ad89dc949e1fdd340108d6615a6](https://github.com/mweisgut/hyrise/commit/f993711eb7f90ad89dc949e1fdd340108d6615a6)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              1421735 ns    1421738 ns        461
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        2466764 ns    2466746 ns        281
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             3521124 ns    3521019 ns        203
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments              5643410 ns    5643371 ns        124
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments           39949155 ns   39947510 ns         20
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments            53850004 ns   53849460 ns         14
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           116069674 ns  116069950 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          226765156 ns  226765774 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                        1401574 ns    1401562 ns        498
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                  1874059 ns    1874042 ns        396
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                       2322635 ns    2322641 ns        291
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                        3004526 ns    3004535 ns        245
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                     20263286 ns   20263107 ns         34
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                      27282400 ns   27282478 ns         25
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                     119643688 ns  119642401 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                    234513442 ns  234505612 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          1747577 ns    1747565 ns        397
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    2372232 ns    2372212 ns        306
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         3093117 ns    3093086 ns        225
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments          4191597 ns    4191609 ns        168
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       29007057 ns   29006193 ns         24
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments        42236356 ns   42154336 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       161662757 ns  161662859 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      306428671 ns  306422878 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                    1781082 ns    1781067 ns        372
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments              2435293 ns    2435274 ns        308
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                   3129390 ns    3129356 ns        228
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                    4017135 ns    4017094 ns        173
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                 28144966 ns   28144568 ns         24
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                  40110686 ns   40110779 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                 148168325 ns  148166200 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments                300107479 ns  299642686 ns          2
```
- setup MAP_1_100: 2.2.19, 21:05
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [d0f9ba8373a34e515512f0a8fbbec40d1cc0f8d2](https://github.com/mweisgut/hyrise/commit/d0f9ba8373a34e515512f0a8fbbec40d1cc0f8d2)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             28476735 ns   28474538 ns         24
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       26003150 ns   26001353 ns         26
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments            42634108 ns   42632879 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             56994713 ns   56991391 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments          450911880 ns  450884017 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           565521240 ns  564686341 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          1123453617 ns 1123370794 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         2173828125 ns 2172843994 ns          1                                                                                                                                        
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                       18123131 ns   18121901 ns         38                                                                                                                                        
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                 23524555 ns   23522602 ns         30                                                                                                                                        
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                      42785210 ns   42782986 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                       59512789 ns   59509171 ns         11
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                    434543133 ns  434514294 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                     572267294 ns  572240122 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                    1157846212 ns 1157759648 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                   2141950607 ns 2141825695 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         29517941 ns   29517115 ns         23
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   36914838 ns   36911149 ns         19
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments        57023446 ns   57020140 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         71600652 ns   71594562 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments      548534632 ns  548527830 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       739929438 ns  739916336 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      1607331038 ns 1607274589 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     3404442072 ns 3404367710 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                   31034874 ns   31034514 ns         23
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments             39906330 ns   39905171 ns         18
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                  58590174 ns   58588379 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                   70618868 ns   70617776 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                535978794 ns  535971314 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                 743350983 ns  743313182 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                1604806423 ns 1604752093 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments               3403049469 ns 3402937107 ns          1
```

#### Managed Accessors
- setup MA_2_10:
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
- setup MA_2_100:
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
- setup MA_2_1000:
  - scale factor: 1 000 000
  - predicates = {equals, equals}
  - commit: [9d04ad2bf1f107075178b5cc836af58195524aa1](https://github.com/mweisgut/hyrise/commit/9d04ad2bf1f107075178b5cc836af58195524aa1)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments           1220310450 ns 1215781846 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments     1063014030 ns 1063008136 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments          1387262106 ns 1387230113 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments           1814661264 ns 1814609349 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         10671880245 ns 10671650044 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          14728490829 ns 14728099054 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          30824578047 ns 30823069281 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         62497152090 ns 62489838083 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                      860888243 ns  860832560 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                922380447 ns  922321113 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                    1327780247 ns 1327743111 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                     1576435089 ns 1576353893 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                   10168060303 ns 10166185250 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                    10204119205 ns 10203159314 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                    18397034407 ns 18396153781 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                   28802216768 ns 28801002904 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments        974298477 ns  974258420 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments 1198701620 ns 1198613315 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments      1659029722 ns 1658928841 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments       2133422613 ns 2133288926 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     12682321310 ns 12681754199 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      16086545467 ns 16085616485 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      40633897781 ns 40631256150 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     97930007458 ns 97925026339 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                 1369404316 ns 1369361364 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments           1608587265 ns 1608545264 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                2092307091 ns 2092222243 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                 2322948456 ns 2322825917 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments               13589670897 ns 13588197426 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                18487054586 ns 18486308414 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                35510296583 ns 35508789206 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments               63823359489 ns 63820916977 ns          1
```
- setup MA_1_10:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [9ce937d6771234d0732599de99c5e4d3de6486e0](https://github.com/mweisgut/hyrise/commit/9ce937d6771234d0732599de99c5e4d3de6486e0) 
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              1867269 ns    1867253 ns        293
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        3465915 ns    3465853 ns        204
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             4648896 ns    4648765 ns        155
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments              7440551 ns    7440384 ns         89
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments           52403545 ns   52403234 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments            73707962 ns   73707605 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           161236107 ns  161235134 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          305317402 ns  305308173 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                        1865234 ns    1865173 ns        377
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                  2591261 ns    2591200 ns        275
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                       3348886 ns    3348860 ns        209
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                        4491065 ns    4490981 ns        158
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                     28065910 ns   28065768 ns         25
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                      41873848 ns   41873052 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                     160888731 ns  160884161 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                    304677844 ns  304666705 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          2286056 ns    2286036 ns        314
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    3207863 ns    3207786 ns        222
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         3894553 ns    3894520 ns        181
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments          5666008 ns    5665779 ns        125
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       36499237 ns   36499057 ns         19
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments        54860665 ns   54858990 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       207493941 ns  207488159 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      387495995 ns  387475397 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                    2409303 ns    2409255 ns        313
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments              3199460 ns    3199431 ns        213
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                   3851756 ns    3851676 ns        181
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                    5730158 ns    5730109 ns        124
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                 36653581 ns   36652571 ns         19
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                  54776980 ns   54776577 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                 204142968 ns  204137344 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments                399180532 ns  399164883 ns          2
```
- setup MA_1_100:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [0677f73ef9d9c0e7fb2c94534d27aac4c6398b4e](https://github.com/mweisgut/hyrise/commit/0677f73ef9d9c0e7fb2c94534d27aac4c6398b4e)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             49663051 ns   49662772 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       43238968 ns   43238728 ns         16
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments            54481451 ns   54481152 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             79744471 ns   79744025 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments          532786131 ns  532773311 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           743525267 ns  742430220 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          1566416979 ns 1566357452 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         2915266991 ns 2915176749 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                       26962821 ns   26962147 ns         26
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                 35642600 ns   35641639 ns         20
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                      53710222 ns   53708024 ns         13
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                       79568068 ns   79563627 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                    534821749 ns  534818819 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                     752742767 ns  752724583 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                    1496894121 ns 1496851998 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                   2874567270 ns 2874494613 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         38920136 ns   38919899 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   46487125 ns   46486260 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments        67766406 ns   67764632 ns         11
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         82958168 ns   82955064 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments      637625456 ns  637583646 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       887368679 ns  887326000 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      2072536469 ns 2072496917 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     3998154163 ns 3997279439 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                   36917774 ns   36916823 ns         19
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments             46604077 ns   46601197 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                  64700985 ns   64699557 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                   82407739 ns   82405513 ns          9
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                641491413 ns  641467782 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                 891306877 ns  891270583 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                1915219307 ns 1915179980 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments               4018655300 ns 4018534408 ns          1
```
- setup MA_1_1000:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [8a39ea83891e7c5cd61f2bce69cc71c729d54378](https://github.com/mweisgut/hyrise/commit/8a39ea83891e7c5cd61f2bce69cc71c729d54378)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments            490707994 ns  490699380 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments      582588196 ns  582569655 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments           760746479 ns  760742154 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments            942904949 ns  942869278 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         5527199984 ns 5527149596 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          7549682856 ns 7549600534 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          15540794373 ns 15540629829 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         29306645155 ns 29305211915 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                      438424349 ns  438402834 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                551262856 ns  551259367 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                     728169680 ns  728151615 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                      940403700 ns  940386990 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                   5455840588 ns 5455792003 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                    7483458519 ns 7483376188 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                    15558395624 ns 15558003832 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                   29817637682 ns 29816421618 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments        626507282 ns  626503721 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments  684930086 ns  684925858 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments       934452295 ns  934431762 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments       1161813259 ns 1161796871 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     8792266369 ns 8791895971 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      11694532871 ns 11693031538 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      21379853964 ns 21378860905 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     54990640163 ns 54988778869 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                  575840473 ns  575822618 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments            634606838 ns  634575120 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                 848755598 ns  848750271 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                 1009042978 ns 1009022756 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments               6531642199 ns 6531555843 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                9396522999 ns 9395784779 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                20051174164 ns 20050448420 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments               59588664532 ns 59586133640 ns          1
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
- setup OLD_2_10:
  - scale factor: 10 000
  - predicates = {equals, equals}
  - commit: [c5f0655f5c5aad3e1b39aaf3b1c5282a03536f69](https://github.com/mweisgut/hyrise/commit/c5f0655f5c5aad3e1b39aaf3b1c5282a03536f69)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              3166885 ns    3166861 ns        179
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        5497158 ns    5496889 ns        132
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             7994175 ns    7993948 ns         89
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             10763801 ns   10763443 ns         69
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments           85853189 ns   85848946 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           116748469 ns  116747788 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           279463410 ns  279444793 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          523098826 ns  523087449 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          3655812 ns    3655791 ns        157
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    5350140 ns    5350107 ns        124
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         6498846 ns    6498657 ns        109
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         10148565 ns   10148399 ns         72
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       66725135 ns   66722690 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       102725336 ns  102723234 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       322619796 ns  322613558 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      611157656 ns  611137786 ns          1
```
- setup OLD_2_100:
  - scale factor: 100 000
  - predicates = {equals, equals}
  - commit: [6555551673725201dec81a0083b19a1de4ca6e20](https://github.com/mweisgut/hyrise/commit/6555551673725201dec81a0083b19a1de4ca6e20)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             66944317 ns   66914875 ns         11
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       82084537 ns   81971437 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments           153990944 ns  153988365 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments            176381111 ns  176363064 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         1133782625 ns 1127496388 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          2945748091 ns 2944954033 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          3110184908 ns 3110042502 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         5392951488 ns 5392805837 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         63694824 ns   63694480 ns         11
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   80969274 ns   80968811 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments       113940398 ns  113936367 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments        164547622 ns  164544283 ns          4
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     1121140718 ns 1121122458 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      1438543558 ns 1438522363 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      3368088484 ns 3368027195 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     6404552460 ns 6404431374 ns          1
```
- setup OLD_2_1000:
  - scale factor: 1 000 000
  - predicates = {equals, equals}
  - commit: [5b74347efd8cdd17b18b7af86feb00721dce806c](https://github.com/mweisgut/hyrise/commit/5b74347efd8cdd17b18b7af86feb00721dce806c)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments            841163635 ns  841158640 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments      997012854 ns  996997158 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments          1368184328 ns 1368166788 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments           1722885370 ns 1722834199 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         10586908579 ns 10586638683 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          14135154247 ns 14133882774 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          27720059395 ns 27715598334 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         55619521379 ns 55617122998 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments       1192554951 ns 1192514012 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments 1391031027 ns 1390700410 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments      1958028316 ns 1957918203 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments       2185306549 ns 2185216895 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     12010376453 ns 12009401289 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      13929145098 ns 13928647446 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      31442385197 ns 31440342672 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     77406886816 ns 77401150435 ns          1
```
- setup OLD_1_10:
  - scale factor: 10 000
  - predicates = {equals}
  - commit: [8e781c8bbf9a61c3c5774d72ba8b8541c831565b](https://github.com/mweisgut/hyrise/commit/8e781c8bbf9a61c3c5774d72ba8b8541c831565b)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              2187522 ns    2187505 ns        457
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        2852671 ns    2852638 ns        248
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             4469964 ns    4469924 ns        158
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments              5029661 ns    5029627 ns        137
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments           47423967 ns   47423693 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments            63623925 ns   63621618 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           135830832 ns  135829107 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          258747419 ns  258741262 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          1962288 ns    1962271 ns        339
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    2614723 ns    2614670 ns        272
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         3398326 ns    3398310 ns        204
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments          4667071 ns    4666976 ns        150
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       43049842 ns   43049617 ns         16
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments        44163048 ns   44162847 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       213538329 ns  213517609 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      431738138 ns  431707902 ns          2
```
- setup OLD_1_100: 2.2.19, 21:17
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [58b5d4d7ba4a53963878c4630db1ac4e1ea03434](https://github.com/mweisgut/hyrise/commit/58b5d4d7ba4a53963878c4630db1ac4e1ea03434)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             28443203 ns   28442831 ns         25
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       24825635 ns   24824652 ns         23
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments            42030990 ns   42031069 ns         16
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             58745066 ns   58744185 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments          427688837 ns  427685606 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           584104061 ns  584105873 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          1127283573 ns 1127276061 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         2147531748 ns 2147508697 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         29885354 ns   29884980 ns         23
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   37882479 ns   37882034 ns         19
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments        59120615 ns   59118924 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         71015692 ns   71015781 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments      539923429 ns  539915853 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       722984314 ns  722985915 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      1620638609 ns 1620620996 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     3377990484 ns 3377968473 ns          1
```
- setup OLD_1_100_2:
  - scale factor: 100 000
  - predicates = {equals}
  - commit: [58b5d4d7ba4a53963878c4630db1ac4e1ea03434](https://github.com/mweisgut/hyrise/commit/58b5d4d7ba4a53963878c4630db1ac4e1ea03434)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments             35837889 ns   35834737 ns         16
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments       36465716 ns   36464524 ns         20
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments            51310444 ns   51310131 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             71249080 ns   71247151 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments          500905037 ns  500888048 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           656639814 ns  656414649 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          1298693419 ns 1297523529 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         2499603748 ns 2498310387 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments         35833704 ns   35833492 ns         20
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments   41936075 ns   41935842 ns         17
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments        61346412 ns   61252808 ns         12
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments         72450495 ns   72447703 ns         10
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments      584752321 ns  584725532 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments       803160906 ns  802051647 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      1720594168 ns 1719310327 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     3597869158 ns 3597729356 ns          1
```
- setup OLD_1_1000:
  - scale factor: 1 000 000
  - predicates = {equals}
  - commit: [60838da120e0470d82fcadc2d8351b26970c4809](https://github.com/mweisgut/hyrise/commit/60838da120e0470d82fcadc2d8351b26970c4809)
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments            557884455 ns  557859286 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments      675544739 ns  675531674 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments           730770111 ns  730723756 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments            903491020 ns  900516915 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments         4972696781 ns 4972589622 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments          6617528439 ns 6617380309 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments          16353487492 ns 16147063152 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments         25233990431 ns 25232567586 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments        564304352 ns  564301234 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments  877266169 ns  877257953 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments       935934782 ns  935900239 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments       1064738989 ns 1064685149 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments     6244138718 ns 6243995452 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments      8556412697 ns 8556266238 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments      17729596853 ns 17728972113 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments     37497244596 ns 37496211554 ns          1
```

### Old way of checking after probing

- setup AP_2_10:
  - scale factor: 10 000
  - predicates = {equals, equals}
  - this is the old way of probing
  - commit: 8e19bba76ef5b37a3cff62c3a5c76de75bc62100 
```
----------------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                                 Time           CPU Iterations
----------------------------------------------------------------------------------------------------------------------------------------
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_value_segments              3215730 ns    3215736 ns        221
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_value_segments        5647311 ns    5647150 ns        130
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_value_segments             7933869 ns    7933554 ns         87
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_value_segments             12700926 ns   12700296 ns         55
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_value_segments          103648731 ns  103643875 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_value_segments           113753898 ns  113747636 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_value_segments           262959083 ns  262952892 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_value_segments          495864511 ns  495834735 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_value_segments                        2711081 ns    2710987 ns        259
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_value_segments                  4195852 ns    4195818 ns        165
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_value_segments                       4854206 ns    4854164 ns        145
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_value_segments                        7666488 ns    7666312 ns         91
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_value_segments                     46128591 ns   46126788 ns         15
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_value_segments                     111166994 ns  111166320 ns          6
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_value_segments                     269006570 ns  269001273 ns          3
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_value_segments                    481031418 ns  481023403 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_with_scan_using_reference_segments          3561823 ns    3561792 ns        200
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_with_scan_using_reference_segments    5290585 ns    5290470 ns        134
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_with_scan_using_reference_segments         6555566 ns    6555430 ns        108
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_with_scan_using_reference_segments          9997966 ns    9997758 ns         73
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_with_scan_using_reference_segments       66989313 ns   66984963 ns         11
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_with_scan_using_reference_segments        99113022 ns   99110342 ns          7
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_with_scan_using_reference_segments       315230727 ns  315228897 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_with_scan_using_reference_segments      588443279 ns  588424039 ns          1
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To5_using_reference_segments                    4764777 ns    4764735 ns        147
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To2Point5_using_reference_segments              8155877 ns    8155627 ns         88
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To10_using_reference_segments                   9190553 ns    9190346 ns         79
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To5_using_reference_segments                   15550173 ns   15549308 ns         46
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_1To100_using_reference_segments                 88472366 ns   88471775 ns          8
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_2To50_using_reference_segments                 154085159 ns  154079094 ns          5
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_5To20_using_reference_segments                 444720626 ns  444710833 ns          2
MicroBenchmarkBasicFixture/BM_Multi_Predicate_Join_10To10_using_reference_segments                869491100 ns  869477600 ns          1
```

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
