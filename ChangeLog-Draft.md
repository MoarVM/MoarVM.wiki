**⚠ Feel free to edit this page.**

New in 2018.01

Unicode:
+ ucd2c.pl: Fix White_Space/space Unicode Property +many other improvements
+ ucd2c.pl code cleanup and refactoring

JIT:
+ jit isprime_I
+ c602235ef Un-bitrot tools/parse_jitgraph.p6
+ 27dc010db Refactor search_frame_handlers_lex for readability
+ 21267d80f Implement tile for OR operator

Iter:
+ …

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
db706bb7d Allow some cross-HLL inlining
Mark ops that actually use data that involves the current HLL. Then
    only refuse to inline if one of those ops is encountered. This means
    we can inline bits of NQP (usually guts like Block.clone) into Perl 6
    routines that call them.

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
+ Fix off-by-one error when checking inline boundaries in MVM_frame_find_contextual_by_name()
+ Make it more clear where new ops are meant to go to in src/core/optlist

Unsorted:
+ 47769a5a7 Fix typo
+ 571034087 remove strange segfault-inducing debug code
+ 8414888be Fix OSR of thread entry frame
+ 4541cf6f6 Fix crash in TTY flushing on WSL (Bash on Win10)
+ 954ea1a9e Fix a bunch of typos found by lintian
+ b13ffb5d4 Fix typo
+ 3c1cea5cf On Windows (not using Visual Studio), print size_t with %Iu.
+ cb4c1941a Do even less work in VMArray clearing
+ 09482f9bd Do less work in zeroing out VMArray
+ 736cfaa1e Zero out cut off elements when downsizing VMarray
+ 912f96783 Fix incorrect EOF detection on seek'ed handles
+ 25dda671d Fix leak when args bind error would unwind rather than return