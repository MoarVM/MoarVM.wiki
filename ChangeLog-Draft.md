**⚠ Feel free to edit this page.**

New in 2018.04

Miscellaneous:
+ …

Strings:
+ …

Spesh:
+ …

JIT:
+ …

Tooling:
+ …

Unicode:
+ …

Garbage Collection/Memory:
+ …

docs:
+ Add Appveyor badge    README.markdown
+ Fix a minor typo in an old ChangeLog entry    docs/ChangeLog
+ Fix missing `:` in ChangeLog, causing website not to generate right   docs/ChangeLog

src/math:
+ Share INFINITY def between files that use it  src/math
+ Define INFINITY for MVC       src/math
+ Use proper INFINITY constant  src/math
+ Fix drift in Num->Str roundtrip; Make nqp::div_In 14x slower  src/math
+ Tweak naming of double mantissa size define   src/math
+ Fix handling of denormals in nqp::div_In      src/math
+ More post-Grisu3 Num renderer polishing       src/math
+ Generalize mp_get_double()    src/math
+ Mod post-Grisu3 Num renderer… src/math
+ Stringify Num using Grisu3 algo       src/math src/core build/Makefile.in

src/strings:
+ Use an array instead of a big switch for ShiftJIS decoding    src/strings tools/lib tools/generate_encoding_codetables.p6 build/Makefile.in
+ Vect. turn_32bit_into_8bit_unchecked, 10% speedup for string_escape   src/strings
+ Vectorize string flip operation for flat strings, ~25% speedup        src/strings
+ Fix scanning loop in string cmp ASAN errors   src/strings
+ Speed up string cmp another 2-3x when both strings are flat   src/strings
+ Speed up string cmp by 3-5x by using grapheme iterator        src/strings
+ Use Configure.pl to generate vectorization defines    src/strings build/config.h.in Configure.pl build/setup.pm
+ Don't use graph iter struct directly. Get vect. working on GCC 6+7    src/strings build/config.h.in
+ Speed up collapse_strands 4x by full rewrite targeting SIMD optims    src/strings
+ Use char* for pointer addition to please MSVC src/strings
+ Speed up index 50% for flat haystack and diff type needle     src/strings
+ Fix compiler warning by explicitly casting to MVMuint8*       src/strings
+ Use windows-932 instead of shiftjis for enc name      src/strings
+ Make sure to throw in shiftjis decode if byte after lead      src/strings
+ Ensure a failed JIS result is distinct from 0 src/strings tools/generate_encoding_codetables.p6
+ Add shiftjis decode and decodestream support  src/strings tools/generate_encoding_codetables.p6
+ Fix windows1252/1 decodestream replacement with last pos repl.        src/strings
+ Fix buffer overflow in shiftjis encode        src/strings
+ Implement ShiftJIS encode support     src/strings build/Makefile.in src/moar.h

src/profiler:
+ getrusage allocates, so log that in the profile.      src/profiler

Ops:
+ Re-run update_ops for new getsignals op mapping       lib/MAST src/core
+ Revert "Map getsignals op via update_ops"     lib/MAST src/core
+ Map getsignals op via update_ops      lib/MAST src/core

Libraries:
+ Bump libtommath with fix for building on Solaris      3rdparty libtommath
+ Add libatomic_ops as a submodule instead of in-tree   3rdparty libatomic_ops src/atomic_ops libatomic_ops/src atomic_ops/sysdeps sysdeps/loadstore loadstore/acquire_release_volatile.template loadstore/char_acquire_release_volatile.h loadstore/int_acquire_release_volatile.h loadstore/short_acquire_release_volatile.h sysdeps/all_aligned_atomic_load_store.h sysdeps/all_acquire_release_volatile.h .gitmodules

src/core:
+ fix confused pointer offsetting from FSA DEBUG        src/core
+ Correct lazy static lexical deserialization   src/core
+ fix wrong int size for string register in getstringfrom       src/core
+ Fix small integer return values of libffi callbacks   src/core
+ Fix memory corruption when running with FSA_SIZE_DEBUG set    src/core
+ Fix loading bytecode on big endian systems    src/core
+ Simplify rooting by using MVMROOT2    src/core
+ Add missing MVMROOTing of a frame     src/core
+ fix bytecodedump to understand inlines        src/core
+ Add missing include for Grisu3 dtoa function  src/core
+ Modify as suggested in code-review: jnthn++   src/core src/io

Other:
+ Use tabs for Makefile and Makefile.in in .editorconfig        .editorconfig

src/jit:
+ inline simple cu string access into exprjit template  src/jit
+ Rename ^spesh_slot to ^spesh_slot_addr and add ^spesh_slot_value      src/jit
+ JIT expr templates for getstringfrom and getwvalfrom  src/jit
+ Revert "add an exprjit for sp_getwvalfrom"    src/jit
+ add an exprjit for sp_getwvalfrom     src/jit
+ throw out problematic impl of floor_n in jit  src/jit
+ jit floor_n   src/jit
+ jit continuationinvoke        src/jit src/core
+ jit ctx (to benefit Promise.start)    src/jit
+ jit a few ops that ThreadPoolScheduler uses   src/jit src/6model

src/6model:
+ Make tryfindmeth not throw in some cases it did       src/6model
+ Add missing write barrier enforcement in CPPStruct    src/6model
+ Missing write barrier enforcement in CStruct  src/6model
+ Fix missing GC mark of deserializer contexts list     src/6model
+ Use FSA for all_scs list      src/6model src/moar.c
+ Rename mutex for more clarity over what it covers     src/6model src/moar.c src/core
+ Fix segfault on concurrent array access while resizing        src/6model

Tooling/Build:
+ Move libatomic_ops module to a different directory    Configure.pl .gitmodules build/setup.pm build/Makefile.in build/check.mk.in 3rdparty {libatomic_ops => libatomicops}
+ Tell user to delete folder if submodule dir already exists    Configure.pl
+ Don't build specify -D_FILE_OFFSET_BITS for dyncall   build/setup.pm
+ Fix solaris 32 bit build      build/setup.pm
+ Fix Configure.pl --asan flag on clang Configure.pl
+ Fix some warnings caused when --show-vect-failed uses default value   Configure.pl
+ Add --show-autovect --show-autovect-failed flags working for Configure.pl     Configure.pl
+ Make sure shiftjis_codeindex.h is added to Makefile.in        build/Makefile.in
+ Update generate_encoding_codetables.p6 to gen shiftjis switch tools/generate_encoding_codetables.p6
+ Have UCD-Download also download Shift-JIS code index  tools/UCD-download.p6

src/io:
+ Mark thread blocked around getaddrinfo        src/io
+ Add parens to a #define to silence compiler warnings  src/io
+ make getrusage op modify an existing array    src/io src/jit src/spesh lib/MAST src/core src/profiler
+ Convey the process ID of a started child      src/io
+ Sig shifting macro; Protect against subtle errors     src/io
+ Guard against negative and zero signals       src/io
+ Fix Win build; num SIG_WANTED elems explicit  src/io
+ Fix initial declarations in loop; Not in C89  src/io
+ Populate valid_sigs flag set handler fn if not set    src/io
+ Create bit-flag to indicate signals found on host     src/io src/core
+ Create getsignals op to query for valid sigs  src/io src/core

src/spesh:
+ [JIT] Measure and report time spent on JIT compilation        src/spesh
+ free copied spesh_slots in one missing place  src/spesh
+ keep wvals if only dep needs changing src/spesh
+ we can re-use these spesh slots.      src/spesh
+ get rid of spesh retry mechanism      src/spesh
+ Fix fixing of wvals during inline     src/spesh lib/MAST src/core
+ remove wval-deserialization-retry mechanism for now   src/spesh
+ fix wrong pointer type        src/spesh
+ init a field we access right away     src/spesh
+ [Spesh] fix negated spesh of known type       src/spesh
+ [Spesh] Add optimize_unbox    src/spesh
+ [Spesh] Switch order of insert        src/spesh
+ [Spesh] unbreak rakudo by not optimizing isconcrete in istrue src/spesh
+ [Spesh] optimize more cases of istrue known type      src/spesh
+ [Spesh] Optimize known values for istrue      src/spesh
+ [Spesh] remove object boolification from optimize_iffy        src/spesh
+ spesh worker: when wval fix fails, retry a few times  src/spesh src/6model
+ discover type of getrusage in spesh   src/spesh
+ Fix "'optimize_iffy' : not all control paths return a value"  src/spesh
+ Fix optimization of zombie conditional causing segfault       src/spesh
+ insert null-out-instructions before prof_enter        src/spesh

src/debug:
+ debugserver: cut module names out of filenames        src/debug
+ only suspend on actually must-suspend breakpoints     src/debug
+ metadata for ReentrantMutex and Semaphore     src/debug

src/gc:
+ Ensure memory blocks in the nursery are aligned where necessary       src/gc
+ global destruction shall suspend other threads        src/gc
+ Spot use of an item already put in a gen2 freelist    src/gc src/6model
+ Register sig_hash as an Instance root src/gc