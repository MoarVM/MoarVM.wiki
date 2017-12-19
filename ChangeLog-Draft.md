**⚠ Feel free to edit this page.**

New in 2017.12

Miscellaneous:
+ Fix ASAN flags for Darwin platform

Unicode:
+ Fix it so Line_Break property returns XX as the default value, instead of incorrectly returning BK
+ Fix it so Numeric_Type property doesn't return an empty string for codepoints with the Digit property value
+ Make Bidi_Mirrored_Glyph an enum instead of storing the full value of the value in the bitfield
+ Many, many fixes to ucd2c.pl, generating the Unicode database
+ Make error messages consistent which refer to synthetic codepoints.

JIT:
+ Lexical handler lookups no longer prevent a lot of inlines.
+ jit-bisect.pl now uses MVM_SPESH_LIMIT when trying to find pesky spesh bugs
+ Fixed issue with taking a pointer-pointer to a moving object and don't read a NULL struct

Iter:
+ …

Spesh:
+ Extend jit-bisect.pl to use MVM_SPESH_LIMIT

Math:
+ …

libuv:
+ …

Garbage Collection/Memory:
+ …

MVMROOT:
+ …