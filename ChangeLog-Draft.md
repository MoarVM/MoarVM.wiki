New in 2025.06

Core:
+ Bump mimalloc to v2.2.3 again [b06d3863]
+ Silence Clang/MSVC warning [b67b947b]
+ Fix two GCC compiler warnings [4091ba17][f9202736]
+ Update libuv to version 1.51.0 [c8bf28ad]
+ Offer full file path including module name in debug server protocol. [4419c711]
+ In bytecode validation, output name of register/operand type [bcfedbd0]
+ Less memory waste binslurp and normalizecodes (#1938) [78acd73d]
+ Bump mimalloc 2.2.4 [0d74aa14]

Documentation:
+ First cut at doc for handling UNIDATA file formats [ae9009bb][66f31681]

GC:

JIT:

Spesh:

Strings:
+ Massive refactoring and cleanup of UCD-download.raku [4dc5409f]
+ Massive refactoring and cleanup of ucd2c.pl [a0f29ef7][97beef8b][d818a8ff]
  [ed985655][7c27fbeb][7c5be29d][eb066c79][2bee37a0][e68d9893][e205f909]
  [39d75a9e][df219376][3851f580][75cc865a][b4ac5708][6c9df473][1a8f536f]
  [9a0890b7][a579e6c5][70536328][306bcaa7][7820347f][5ef14050][af364af6]
  [cf90d4a3][5372758e][8c437b8e][d79302e5][ab4d3ba7][fa99f35a][e52bf832]
  [81cbd006][0fe4f392][e894cbc4][2873c5b3][28b7d637][bcf6a849][e4526818]
  [f2df765e][7d5e76a2][647a7be0][80bbaf15][1bd67c3f][6c2c0e8b][f2c781f9]
  [7078d64b][143f4828][5cf8ecec][01a83dc9][18c88010][bb793f7c][b9de9c80]
  [4eb78270][cea55745]

CI:
+ Stop using Windows 2019 runner [58eda115]

