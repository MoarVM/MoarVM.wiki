**⚠ Feel free to edit this page.**

New in 2018.01

Unicode:
+ ucd2c.pl: Fix White_Space/space Unicode property and several other property aliases
+ ucd2c.pl: code cleanup and refactoring

JIT:
+ jit isprime_I
+ c602235ef Un-bitrot tools/parse_jitgraph.p6
+ 27dc010db Refactor search_frame_handlers_lex for readability
+ 21267d80f Implement tile for OR operator

Spesh:
+ 473344916 Mark sp_rebless as :noinline
+ 7ea08024e Fix off-by-one error in uninline
+ 85b2c5f82 Pay attention to return op in cross-HLL inlines
+ ed7c1234f Optimize not_i when its input is a known value
+ 671bf1dbf Add some missing fact dependencies
+ 38a7f5771 Remove bogus comment and known value fact tweak
+ c1da6f968 Make instruction deletion within dead BBs a no-op
+ 65098f05b Make log facts tolerate the odd outlier
+ 1e2a3fbe9 Place facts on a `clone` op
+ 4a0a912ef New spesh-bisect.pl tool
+ 8414888be Fix OSR of thread entry frame
+ db706bb7d Allow some cross-HLL inlining, this means we can inline bits of NQP (usually guts like Block.clone) into Perl 6 routines that call them.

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
+ Debug log
  + 47769a5a7 b13ffb5d4 954ea1a9e Fix spelling typos in GC debug log
  + 571034087 Remove strange segfault-inducing debug code

Miscellaneous:
+ Refuse to `make release` with dirty work tree
+ Fix off-by-one error when checking inline boundaries in MVM_frame_find_contextual_by_name()
+ Make it more clear where new ops are meant to go to in src/core/optlist
+ 25dda671d Fix leak when args bind error would unwind rather than return
+ 3c1cea5cf On Windows (not using Visual Studio), print size_t with %Iu.
+ 4541cf6f6 Fix crash in TTY flushing on WSL (Bash on Win10)
+ 09482f9bd cb4c1941a Do less work in zeroing out VMArray
+ 736cfaa1e Zero out cut off elements when downsizing VMarray
+ 912f96783 Fix incorrect EOF detection on seek'ed handles

