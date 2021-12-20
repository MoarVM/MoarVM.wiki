**⚠ Feel free to edit this page.**

New in 2021.12:

+ Core:
    + [fd571614e][9266e794d][7eca0ed3c][d83edbeac] Allocate frame work and,
      when possible, environment registers on the callstack
    + [1bd61725d] Negative numbers should not be prime
    + [24392a32c] Fix segfaults when a frame has more than 8192 locals
    + [9903a543d][fcddd1210][4d145b465][938098118] Some small optimizations for
      frame allocation
    + [a2a82f990] When NativeCall is libffi, copy `ffi_ret_type` and
      `ffi_arg_types`
    + [a3c17d0f5] When NativeCall is libffi, don't leak ffi_arg_types during GC
    + [08d41d5e3] Avoid thread safety issues in intern lookups
    + [ea5a86a1e] Fix threading issues caused by misalignment in --valgrind
      builds
    + [8aca849f9] Remove counter productive NULL checks in decont ops
    + [68b8f429f][ed0c8ec06][4cdce310f][0a5b37a17] Dispatcher replace arg
      syscall
    + [05b346856][485ca825f][f58cf69f0][139f54aa7][feba1cd57][3f45b2346]
      [8e197406f][776a1e3c6][4adf3a2ce][ce19abf2e][0f43204ec][2f423b201]
      [b8e90bf8f][cb7deb4bb][843cf0f33][cd3b759b4][f2685cd92][9f22ccc23]
      Migrate special return to callstack and simplify return handling
    + [9d5bcfc5d] Mark nqp::radix as :pure
    + [e3614b05c][8b33b49a5][1eb6bd4cd][58cb30a89][3f6ffa19c][3881e22e2]
      [7dd493416][d44be4f25][2acd842aa][b0b0638ea][a9c3db5d0][7de494390]
      [ece63176d][402679839][8aac4bf7b][d59562096][5b4773414][e403ec598]
      [21f6f3238][87442f531][ee4049077][960d87dbb][1e0d70c42][2e2f66077]
      [4fd9c73ad][cfcab8475][d843f4ab5][cd9541bed][9bbd50cd6][795d75ed4]
      [785d3e033][e1b5e35d2][c451feded][359639702][45692bbc8] New disp
      nativecall libffi
    + [bd83921de] Properly extend int return values of native calls to 64 bits
    + [0006714d0] Fix use of uninitialized memory in native callbacks with
      libffi
    + [2a124542e] Close socket on async error during an async connection
    + [e7e0bdc00][469bf9133][6903c952d][c15c093d5] Fix various callstack region
      record related failures

+ GC:
    + [cd809ee47][0821570aa] Fix possible access to fromspace in
      code_pair_configure_container_spec
    + [81082e1c3] Fix possible access to fromspace after
      MVM_capture_replace_arg
    + [6fd623291] Fix possible access to fromspace in MVM_disp_program_run

+ JIT:
    + [52c4a6d75] Improve the jit implementation of nqp::abs_i
    + [ba03cb2e5] Use callp instead of call in jit of new(mixin)type
    + [4c3f4cde4] Lego JIT of getcurhllsym
    + [4c6755f47] Fix race conditions in JIT compiled dispatches
    + [8a91bf8eb] Fix JITed return from nested runloops

+ Spesh:
    + [14a8befd1] Eliminate hllbool/boot-boolify-boxed-int pairs in spesh
    + [10e5344c3] show annotation for delayed temps in spesh log
    + [44c88da7c] Fix invalid pred chain caused by
      MVM_spesh_manipulate_split_BB_at
    + [8a684b330] Fix out of bounds read of PHI facts in spesh
    + [bb719a630] Fix uninitialized register after PEA and inlining

+ Strings:
   + [9a37bb61d] Use alloca in MVM_string_memmem_grapheme32str...