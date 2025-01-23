New in 2025.01

Core:
   * [caf97bf0] Fix MVM_setjmp on 32bit Windows
   * [df1715d6] Micro-optimize P6opaque's get_attribute() (#1884) 
   * [7d15fcab] Remove temporary define for migrating Rakudo extops (#1671) 
   * [4f183bc0] Fix OS-is-windows check that doesn't work in this file 
   * [9a1aebb3] Use correct fallthrough annotation (#1885) 
   * [fa5bfd92] Port over "cache devshell dll location" from rakudo CI 
   * [1c2ea87e] Install gdb extension (#1848) 

Documentation:
   * [8102c510] beautify release_guide.md 

GC:

JIT:
   * [dd98cb2e] Don't try to enable the JIT unless it's possible (#1887) 

Spesh:
   * [52d3452e] Guard against out-of-bounds jumps in spesh arg guard program. 

Strings:

CI:
   * [777294c4] Maybe the order jobs are started is alphabetical? 
   * [c1d1f60e] Fix format specifiers clang on OSX complains about 
   * [1f5bf409] GH Actions: Remove the deprecated macos-12 runner 
   * [afc8354b] Do not persist tokens in CI artifacts 
   * [6f3f53c4] Change comment style because gcc complains 


<br><br>
Delete/Ignore:
   * [1caf8d39] Merge pull request #1891 from MasterDuke17/quick_hack_to_try_and_get_windows_jobs_to_start_first_in_CI 
   * [4e79d2a6] Merge pull request #1886 from MoarVM/fix_ci_for_now 
   * [95013c25] Merge pull request #1881 from AntonOks/patch-1 
   * [f4680765] Merge pull request #1876 from MasterDuke17/fix_printf_format_specifiers_clang_on_osx_complains_about 
   * [9ed81b24] Merge pull request #1877 from patrickbkr/no-macos-12-in-ci 
   * [4ca3abda] Merge pull request #1875 from ugexe/patch-23 
   * [c018418e] Merge pull request #1873 from MoarVM/2024.120 
