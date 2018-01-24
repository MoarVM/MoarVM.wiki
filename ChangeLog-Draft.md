**⚠ Feel free to edit this page.**

New in 2018.01

Unicode:
+ ucd2c.pl: Fix White_Space/space Unicode Property +many other improvements
+ ucd2c.pl code cleanup and refactoring

JIT:
+ jit isprime_I
+ c602235ef Un-bitrot tools/parse_jitgraph.p6

Iter:
+ …

Spesh:
+ …

Math:
+ …

libuv:
+ …

Garbage Collection/Memory:
+ Fix memory leaks reported by ASAN
  + the string stream decoder separator specification buffer(s)
  + the static frame spesh body statistics buffer
  + the spesh plan type stats buffer
  + the spesh plan, when the static frame could not be added
  + In MVM_unicode_name_to_property_value_code()



MVMROOT:
+ …

Miscellaneous:
+ Refuse to `make release` with dirty work tree