**⚠ Feel free to edit this page.**

New in 2018.05

6model:
+ Update outdated comment on slice behavior
+ Fix warning about missing cast
+ Improve debug helper for p6opaque dumping
+ Modify slice op's usage of negative values
+ Serialize hashes sorted for more reproducible builds
+ Add CPPStruct/CUnion-reprs where it was forgotten
+ Implement one dimensional inlined shaped CArrays
+ Fix missing bounds check in NFA results push
+ Change multidim implementation exception message
+ Make error msg lowercase; match overall msg style
+ Add 'slice' positional op for VMArray
+ For NFAs with many codepoints, use binary search

Debug Server:
+ Don't use %b in format string
+ Have to use FSA consistently for this field
+ Use official API for thread lock count
+ Debugserver: allow unrecognized fields in messages
+ Throw out superfluous debugspam
+ Bump minor protocol version for new messagetype
+ Debugserver: add a "handle equivalence class" command

Documentation:
+ Add instructions to the release guide about gpg signing

IO:
+ Push error string argument in the right place
+ Check we have a concrete OS handle in IO ops
+ Remove repeated MVMROOT
+ Root correct object when pushing host/port info
+ Fix error reporting regression
+ Close server socket handle when client side closes

JIT:
+ Add getlexcaller, sp_getstringfrom, iterkey_s, iterval, splice, slice, cmp_i,
  string cmp, lexprimspec, ctxlexpad, captureposarg, inf, neginf, currentthread,
  unless_s, if_s, threadlockcount, capturenamedshash JIT expr templates
+ Implement 'SAVE_RV' JIT node as RV mode
+ Fix ctxlexpad
+ captureexistsnamed
+ Disable ctxlexpad inlining
+ Enable ctxlexpad and hllizefor (with constant argument)
+ Put jit templates in same order as ops in interp.c

Ops:
+ Add new slice op

Profiler:
+ Extract recursion loop for smaller stack frames
+ Don't uninstrument any more
+ Store the size we malloc and use it with strncpy
+ Fix off-by-one in profile's GC dumping
+ Insert prof_allocated in the exact right place
+ Commit a missing break statement
+ Fix optional parameter allocations

Spesh:
+ Add bytecode size to inline log
+ Fix format string parameters
+ Put sizes of spesh graphs into the spesh log
+ Don't leek CUUID/name
+ Log graph of inlinee prior to inlining
+ Wrap debug printing
+ Set type facts on a resolved method
+ Specialize isnull

Strings:
+ Randomly seed a hash secret to mitigate ease of DOS attack
+ Make sure code and declarations are not mixed to make compilers happy
+ Make sure cached_hash_code is never 0 to prevent hashing needlessly
+ Factor out the memmem wrapper for searching Grapheme32 blobs
+ In str index avoid checking for concreteness multiple times
+ Use strtol instead of strtoll since MSVC doesn't define strtoll
+ Make sure getstrfromname will resolve generated names
+ Use <private-use-XXXX> and <surrogate-XXXX> for as Unicode names for private
  use and surrogates as recommended by Unicode
+ Use all uppercase for Hangul Syllable names
+ Fix issues with previous commit overzealously removing brackets
+ Fix CJK Unified Ideograph and other derived Unicode names to match Unicode spec
+ Add a new MVMhashv type for representing the hash value
+ Check hash value before str eq in hash buckets. 15% faster hash lookups and insertion
+ Implement memmem_two_uint32, up to 45% faster index of short 32bitstr
+ Implement a optimized memmem 32 bit search 4-15x faster

Tooling/Build:
+ Add update-changelog.p6 tool
+ Move uthash.h from 3rdparty to src/strings since it is heavily modified and
  cannot be substituted for the generic version of the library
+ Make jit-comparify break on 'ret'
+ Unbreak jit-bisect.pl
+ Ensure `make realclean` cleans 3rdparty/cmp
+ [jit-bisect.pl] spesh bisect is 1-based
+ More indentation fixes
+ Fix makefile indentation
+ Report time spent on JIT in spesh-time.p6 tool

src/core:
+ Correct op name in exception message
+ Remove explicit temp rooting in 'slice' interp op