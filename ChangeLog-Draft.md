**⚠ Feel free to edit this page.**

New in 2018.02

Unicode:
+ …

JIT:
+ Lots of templates for the expression JIT added

Spesh:
+ …

Garbage Collection/Memory:
+ …

Miscellaneous:
+ …

New in 2018.02

c27af6a54 Fix missing argument to syncsocket error message
cf523c89c Fix SEGV in profiler by testing the current thread's frame in heap snapshot

Misc:
c6519f4c3 Clean up one-shot timers after firing

Strings:
- Add windows-1251 (Cyrillic) decode/encode support
- Refactor so code is shared between windows-1251 & 1252
- Fix a bug causing encoding of ›, ˜, œ, ž, Ÿ, ™ and š with windows-1252 (Latin)
  to throw or fail encoding

Spesh:

22d2db5e0 Move annotations to istrue when split from if_o
c7774e37d Always split if_o into istrue and if_i
39928851f Fix MVM_spesh_log_decont not logging anything
004680a03 Don't spesh log if we have a spesh_cand
720705d25 Don't optimize getattr unless known concrete
da41e397f Implement unmanaged_size in MVMSpeshLog repr
7e7ee8d3d Run basic facts discovery on inlined code

IO:
- Fix EOF detection on zero-size files

4f6938800 Remove superfluous DEOPT_ONE_INS annotation on some deconts
0e737146b Work around a segfault caused by type tuple without type information
d2da85f1b Revive removal of dead instructions after the first inlined function
7fdc6aa3d Fix SEGV when opening MVM_*_LOG files; dogbert17++
dd72e1f1e Disable box_i template for the time being
7434f5e33 Add CHECK_RETURN guard node

JIT:
a01cdb449 Disable getlexstatic_o for the time being for stability reasons
00d19a641 Fix segfault in JIT bytecode dumper on code without static frame
9a2d34676 Add NOOP expr JIT operator
783a4f07c Don't output PHI in expr JIT log
8f194be2b Better error in boxed ref for repr_id mismatch
3055debef Add tiles for binary XOR and NOT
296620e86 Fix a miscompile in sp_p6ogetvt_o 

7abf248f3 Make MVM_spesh_manipulate_remove_handler_successors() public
Add JIT template for iter, pop_o, pop_s, pop_n, pop_i, shift_o, shift_s, shift_n,
shift_i, bindpos_o, bindpos_s, bindpos_n, bindpos_i, push_s, push_n, push_o,
getlexstatic_o, bindkey_i, bindkey_n, bindkey_s, bindkey_o, istype,
setelemspos, can, bnot_i, bxor_i, bor_i, band_i, isconcrete, hllize, lastexpayload,
getdynlex, box_i, eq_s, push_i, smrt_numify, smrt_strify, sp_resolvecode, create,
capturelex, takeclosure, getcode, takedispatcher, trunc_i*, atkey_o



63f92e0b3 Only BAIL on DEOPT_ONE annotations on actual guard ops in expr JIT
f80d610cc Clean up handler successors after throwish ops become non-throwing
9a9d2ef05 Remove more pointless gotos
4e61d6220 Merge non-control-flow basic blocks
d6c2a3776 Put inlined blocks between their caller and its succ
42ceffa9d Fix another off-by-one in uninline

Tooling:
- Update release_guide.md with info on generating releases.html
- Add script that generates moarvm.org/releases.html
- Edit the ChangeLog to include the original release
- Add script to generate Windows-1251 and 1252 codetables has been added
