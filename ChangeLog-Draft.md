**⚠ Feel free to edit this page.**

New in 2018.04

Miscellaneous:
+ …

Strings:
+ Vect. turn_32bit_into_8bit_unchecked, 10% speedup for string_escape
+ Vectorize string flip operation for flat strings, ~25% speedup
+ Fix scanning loop in string cmp ASAN errors
+ Speed up string cmp another 2-3x when both strings are flat
+ Speed up string cmp by 3-5x by using grapheme iterator
+ Don't use graph iter struct directly. Get vect. working on GCC 6+7
+ Speed up collapse_strands 4x by full rewrite targeting SIMD optims
+ Use char* for pointer addition to please MSVC
+ Speed up index 50% for flat haystack and diff type needle
+ Use windows-932 instead of shiftjis for enc name
+ Add shiftjis decode and decodestream support
+ Fix windows1252/1 decodestream replacement with last pos repl.
+ Implement ShiftJIS encode support

Spesh:
+ …

+ Inline simple cu string access into exprjit template
+ Rename ^spesh_slot to ^spesh_slot_addr and add ^spesh_slot_value
+ JIT expr templates for getstringfrom and getwvalfrom
+ Revert "add an exprjit for sp_getwvalfrom"
+ Add an exprjit for sp_getwvalfrom
+ Throw out problematic impl of floor_n in jit
+ JIT floor_n, continuationinvoke
+ JIT ctx (to benefit Promise.start)
+ JIT a few ops that ThreadPoolScheduler uses
+ Measure and report time spent on JIT compilation

Tooling:
+ …

Unicode:
+ …

Garbage Collection/Memory:
+ Ensure memory blocks in the nursery are aligned where necessary       src/gc
+ Global destruction shall suspend other threads        src/gc
+ Spot use of an item already put in a gen2 freelist    src/gc src/6model
+ Register sig_hash as an Instance root src/gc

docs:
+ Add Appveyor badge    README.markdown
+ Fix a minor typo in an old ChangeLog entry
+ Fix missing `:` in ChangeLog, causing website not to generate right

Math:
+ Fix drift in Num->Str roundtrip; Make nqp::div_In 14x slower
+ Tweak naming of double mantissa size define
+ Fix handling of denormals in nqp::div_In
+ More post-Grisu3 Num renderer polishing
+ Generalize mp_get_double()
+ Mod post-Grisu3 Num renderer…
+ Stringify Num using Grisu3 algo

Profiler:
+ getrusage allocates, so log that in the profile

Ops:
+ Re-run update_ops for new getsignals op mapping       lib/MAST src/core
+ Revert "Map getsignals op via update_ops"     lib/MAST src/core
+ Map getsignals op via update_ops      lib/MAST src/core

Libraries:
+ Bump libtommath with fix for building on Solaris
+ Add libatomic_ops as a submodule instead of in-tree

src/core:
+ Fix confused pointer offsetting from FSA DEBUG
+ Correct lazy static lexical deserialization
+ fix wrong int size for string register in getstringfrom
+ Fix small integer return values of libffi callbacks
+ Fix memory corruption when running with FSA_SIZE_DEBUG set    src/core
+ Fix loading bytecode on big endian systems    src/core
+ Simplify rooting by using MVMROOT2    src/core
+ Add missing MVMROOTing of a frame
+ Fix bytecodedump to understand inlines
+ Add missing include for Grisu3 dtoa function
+ Modify as suggested in code-review: jnthn++

6Model:
+ Make tryfindmeth not throw in some cases it did
+ Add missing write barrier enforcement in CPPStruct
+ Missing write barrier enforcement in CStruct
+ Fix missing GC mark of deserializer contexts list
+ Use FSA for all_scs list
+ Rename mutex for more clarity over what it covers
+ Fix segfault on concurrent array access while resizing

Tooling/Build:
+ Move libatomic_ops module to a different directory
+ Tell user to delete folder if submodule dir already exists
+ Don't build specify -D_FILE_OFFSET_BITS for dyncall   build/setup.pm
+ Fix Solaris build by fixing a compilation error in libtommath
+ Fix Solaris 32-bit build: don't build specify -D_FILE_OFFSET_BITS for dyncall
+ Fix Configure.pl --asan flag on clang
+ Add --show-autovect --show-autovect-failed flags to Configure.pl
+ Use Configure.pl to generate vectorization defines on clang, so we get a warning
  if vectorization fails for specific loops

IO:
+ Mark thread blocked around getaddrinfo        src/io
+ Add parens to a #define to silence compiler warnings  src/io
+ Make getrusage op modify an existing array
+ Convey the process ID of a started child      src/io
+ Sig shifting macro; Protect against subtle errors     src/io
+ Guard against negative and zero signals       src/io
+ Fix Win build; num SIG_WANTED elems explicit  src/io
+ Fix initial declarations in loop; Not in C89  src/io
+ Populate valid_sigs flag set handler fn if not set    src/io
+ Create bit-flag to indicate signals found on host     src/io src/core
+ Create getsignals op to query for valid sigs  src/io src/core

Spesh:
+ Gree copied spesh_slots in one missing place
+ Keep wvals if only dep needs changing
+ We can re-use these spesh slots.
+ Get rid of spesh retry mechanism
+ Fix fixing of wvals during inline
+ Remove wval-deserialization-retry mechanism for now
+ Fix wrong pointer type
+ Init a field we access right away
+ Fix negated spesh of known type
+ Add optimize_unbox
+ Switch order of insert
+ unbreak rakudo by not optimizing isconcrete in istrue
+ optimize more cases of istrue known type
+ Optimize known values for istrue
+ Remove object boolification from optimize_iffy
+ Spesh worker: when wval fix fails, retry a few times
+ Discover type of getrusage in spesh
+ Fix "'optimize_iffy' : not all control paths return a value"
+ Fix optimization of zombie conditional causing segfault
+ Insert null-out-instructions before prof_enter

Debug Server
+ debugserver: cut module names out of filenames
+ Only suspend on actually must-suspend breakpoints
+ Metadata for ReentrantMutex and Semaphore