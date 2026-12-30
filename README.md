# C Notes

A beginner-friendly C study course with 139 numbered chapters. It starts with compiling a small program, then builds toward data types, decisions, loops, arrays, strings, user input, memory addresses, pointers, reusable functions, file handling, structured data, memory management, algorithms, and portable C practices.

Each chapter uses original explanations and examples, followed by solved review questions, solved exercises, and a solved coding challenge. Follow the chapters in order so each idea builds on earlier ones.

## Start here

Begin with [Chapter 001 - Follow a Practical Path into C](notes/001-follow-a-practical-path-into-c.md). The lessons assume basic computer use but no previous C experience. Chapter 003 explains how to set up a compiler and build a program.

## How to study

1. Read the core idea and prerequisites at the top of each chapter.
2. Type each example into a `.c` file and predict its output before compiling it.
3. Change values and test normal, boundary, and invalid inputs.
4. Try the review questions, exercises, and coding challenge before reading their solutions.
5. Use each chapter's Previous and Next links to keep your place.
6. Compile with warnings enabled. Fix warnings and understand them instead of hiding them.

The examples use standard C and aim to be portable. Compiler commands and available features can differ by operating system. Memory and pointer examples require particular care: only access objects while they are alive and within their valid bounds.

## Build and run a program

Chapter 003 explains compiler setup. If GCC or Clang is installed, a basic local build can look like this:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow main.c -o main
./main
```

On Windows, the output executable is commonly run as `main.exe`. These are local learning commands. A compiler must be installed and available on your terminal's `PATH`.

## Chapter index

### C foundations

- [Chapter 001 - Follow a Practical Path into C](notes/001-follow-a-practical-path-into-c.md)
- [Chapter 002 - Understand What C Is](notes/002-understand-what-c-is.md)
- [Chapter 003 - Set Up a C Compiler](notes/003-set-up-a-c-compiler.md)
- [Chapter 004 - Read and Write Basic C Syntax](notes/004-read-and-write-basic-c-syntax.md)
- [Chapter 005 - Organize Instructions as C Statements](notes/005-organize-instructions-as-c-statements.md)
- [Chapter 006 - Print Program Output](notes/006-print-program-output.md)
- [Chapter 007 - Place Output on New Lines](notes/007-place-output-on-new-lines.md)
- [Chapter 008 - Write Helpful C Comments](notes/008-write-helpful-c-comments.md)
- [Chapter 009 - Store Data in C Variables](notes/009-store-data-in-c-variables.md)
- [Chapter 010 - Format Values for Output](notes/010-format-values-for-output.md)
- [Chapter 011 - Update a Variable's Value](notes/011-update-a-variables-value.md)
- [Chapter 012 - Declare Several Related Variables](notes/012-declare-several-related-variables.md)
- [Chapter 013 - Choose Clear C Variable Names](notes/013-choose-clear-c-variable-names.md)
- [Chapter 014 - Use Variables in Everyday Calculations](notes/014-use-variables-in-everyday-calculations.md)

### C data types and constants

- [Chapter 015 - Choose a C Data Type](notes/015-choose-a-c-data-type.md)
- [Chapter 016 - Store One Character at a Time](notes/016-store-one-character-at-a-time.md)
- [Chapter 017 - Work with Whole Numbers](notes/017-work-with-whole-numbers.md)
- [Chapter 018 - Store Decimal Measurements](notes/018-store-decimal-measurements.md)
- [Chapter 019 - Inspect Type Sizes](notes/019-inspect-type-sizes.md)
- [Chapter 020 - Match Types to Real Values](notes/020-match-types-to-real-values.md)
- [Chapter 021 - Explore Additional C Types](notes/021-explore-additional-c-types.md)
- [Chapter 022 - Convert Between C Types](notes/022-convert-between-c-types.md)
- [Chapter 023 - Keep Program Values Constant](notes/023-keep-program-values-constant.md)

### C operators and Boolean logic

- [Chapter 024 - Use Operators to Build Expressions](notes/024-use-operators-to-build-expressions.md)
- [Chapter 025 - Calculate with Arithmetic Operators](notes/025-calculate-with-arithmetic-operators.md)
- [Chapter 026 - Update Values with Assignment Operators](notes/026-update-values-with-assignment-operators.md)
- [Chapter 027 - Compare Values](notes/027-compare-values.md)
- [Chapter 028 - Combine Conditions with Logical Operators](notes/028-combine-conditions-with-logical-operators.md)
- [Chapter 029 - Read Operator Precedence Clearly](notes/029-read-operator-precedence-clearly.md)
- [Chapter 030 - Represent True and False](notes/030-represent-true-and-false.md)
- [Chapter 031 - Use Boolean Values in Everyday Logic](notes/031-use-boolean-values-in-everyday-logic.md)

### C decisions

- [Chapter 032 - Make a Decision with `if`](notes/032-make-a-decision-with-if.md)
- [Chapter 033 - Add an Alternative with `else`](notes/033-add-an-alternative-with-else.md)
- [Chapter 034 - Choose Among Ranges with `else if`](notes/034-choose-among-ranges-with-else-if.md)
- [Chapter 035 - Shorten a Simple Choice](notes/035-shorten-a-simple-choice.md)
- [Chapter 036 - Check a Decision Inside Another Decision](notes/036-check-a-decision-inside-another-decision.md)
- [Chapter 037 - Combine Decision Rules with Logic](notes/037-combine-decision-rules-with-logic.md)
- [Chapter 038 - Apply Decisions to Everyday Rules](notes/038-apply-decisions-to-everyday-rules.md)
- [Chapter 039 - Select a Named Option with `switch`](notes/039-select-a-named-option-with-switch.md)

### C loops

- [Chapter 040 - Repeat a Task with `while`](notes/040-repeat-a-task-with-while.md)
- [Chapter 041 - Run a Loop Body Before Checking](notes/041-run-a-loop-body-before-checking.md)
- [Chapter 042 - Use a Loop for a Practical Process](notes/042-use-a-loop-for-a-practical-process.md)
- [Chapter 043 - Repeat a Counted Task with `for`](notes/043-repeat-a-counted-task-with-for.md)
- [Chapter 044 - Place Loops Inside Other Loops](notes/044-place-loops-inside-other-loops.md)
- [Chapter 045 - Apply Loops to Practical Counts](notes/045-apply-loops-to-practical-counts.md)
- [Chapter 046 - Stop or Skip a Loop Iteration](notes/046-stop-or-skip-a-loop-iteration.md)

### C arrays

- [Chapter 047 - Store Several Values in an Array](notes/047-store-several-values-in-an-array.md)
- [Chapter 048 - Find an Array's Element Count](notes/048-find-an-arrays-element-count.md)
- [Chapter 049 - Visit Array Elements with a Loop](notes/049-visit-array-elements-with-a-loop.md)
- [Chapter 050 - Use Arrays in Practical Summaries](notes/050-use-arrays-in-practical-summaries.md)
- [Chapter 051 - Arrange Data in a Two-Dimensional Array](notes/051-arrange-data-in-a-two-dimensional-array.md)

### C strings and input

- [Chapter 052 - Store Text in a Character Array](notes/052-store-text-in-a-character-array.md)
- [Chapter 053 - End a C String with the Null Character](notes/053-end-a-c-string-with-the-null-character.md)
- [Chapter 054 - Visit String Characters with a Loop](notes/054-visit-string-characters-with-a-loop.md)
- [Chapter 055 - Write Special Characters in Strings](notes/055-write-special-characters-in-strings.md)
- [Chapter 056 - Use Standard String Functions](notes/056-use-standard-string-functions.md)
- [Chapter 057 - Classify and Convert Characters](notes/057-classify-and-convert-characters.md)
- [Chapter 058 - Store Several Strings in an Array](notes/058-store-several-strings-in-an-array.md)
- [Chapter 059 - Read and Validate User Input](notes/059-read-and-validate-user-input.md)

### C memory and pointers

- [Chapter 060 - Inspect a Value's Memory Address](notes/060-inspect-a-values-memory-address.md)
- [Chapter 061 - Store and Use an Address with a Pointer](notes/061-store-and-use-an-address-with-a-pointer.md)
- [Chapter 062 - Connect Pointers to Array Elements](notes/062-connect-pointers-to-array-elements.md)
- [Chapter 063 - Move Through Elements with Pointer Arithmetic](notes/063-move-through-elements-with-pointer-arithmetic.md)
- [Chapter 064 - Point to a Pointer](notes/064-point-to-a-pointer.md)

### C functions

- [Chapter 065 - Give a Task a Reusable Function](notes/065-give-a-task-a-reusable-function.md)
- [Chapter 066 - Pass Information to a Function](notes/066-pass-information-to-a-function.md)
- [Chapter 067 - Update Caller Data Through a Pointer](notes/067-update-caller-data-through-a-pointer.md)
- [Chapter 068 - Keep Data in the Right Scope](notes/068-keep-data-in-the-right-scope.md)
- [Chapter 069 - Declare a Function Before Calling It](notes/069-declare-a-function-before-calling-it.md)
- [Chapter 070 - Solve Function Design Challenges](notes/070-solve-function-design-challenges.md)
- [Chapter 071 - Calculate with Standard Math Functions](notes/071-calculate-with-standard-math-functions.md)
- [Chapter 072 - Give Small Functions an Inline Hint](notes/072-give-small-functions-an-inline-hint.md)
- [Chapter 073 - Solve Problems with Recursion](notes/073-solve-problems-with-recursion.md)
- [Chapter 074 - Pass Functions with Function Pointers](notes/074-pass-functions-with-function-pointers.md)
- [Chapter 075 - Build Callbacks with Function Pointers](notes/075-build-callbacks-with-function-pointers.md)

### C file handling

- [Chapter 076 - Open and Close Files Safely](notes/076-open-and-close-files-safely.md)
- [Chapter 077 - Write Text to a File](notes/077-write-text-to-a-file.md)
- [Chapter 078 - Read Text from a File](notes/078-read-text-from-a-file.md)

### C structures and related types

- [Chapter 079 - Model Related Data with a Structure](notes/079-model-related-data-with-a-structure.md)
- [Chapter 080 - Practice Modeling a Structure](notes/080-practice-modeling-a-structure.md)
- [Chapter 081 - Nest Structures to Describe Related Details](notes/081-nest-structures-to-describe-related-details.md)
- [Chapter 082 - Store Records in an Array of Structures](notes/082-store-records-in-an-array-of-structures.md)
- [Chapter 083 - Access a Structure Through a Pointer](notes/083-access-a-structure-through-a-pointer.md)
- [Chapter 084 - Share Storage with a Union](notes/084-share-storage-with-a-union.md)
- [Chapter 085 - Give Types a Clear Alias with `typedef`](notes/085-give-types-a-clear-alias-with-typedef.md)
- [Chapter 086 - Understand Structure Memory Padding](notes/086-understand-structure-memory-padding.md)

### C enumerations

- [Chapter 087 - Name Program Choices with an Enumeration](notes/087-name-program-choices-with-an-enumeration.md)

### C memory management

- [Chapter 088 - Manage Memory During a Program](notes/088-manage-memory-during-a-program.md)
- [Chapter 089 - Allocate Memory for Runtime Data](notes/089-allocate-memory-for-runtime-data.md)
- [Chapter 090 - Access Allocated Memory Safely](notes/090-access-allocated-memory-safely.md)
- [Chapter 091 - Resize an Allocation Carefully](notes/091-resize-an-allocation-carefully.md)
- [Chapter 092 - Release Memory When Finished](notes/092-release-memory-when-finished.md)
- [Chapter 093 - Store Structures in Dynamic Memory](notes/093-store-structures-in-dynamic-memory.md)
- [Chapter 094 - Use Dynamic Memory in a Practical Example](notes/094-use-dynamic-memory-in-a-practical-example.md)
- [Chapter 095 - Avoid Common Memory Mistakes](notes/095-avoid-common-memory-mistakes.md)

### C errors and debugging

- [Chapter 096 - Recognize Common C Program Errors](notes/096-recognize-common-c-program-errors.md)
- [Chapter 097 - Debug a C Program Step by Step](notes/097-debug-a-c-program-step-by-step.md)
- [Chapter 098 - Use Null Pointers Intentionally](notes/098-use-null-pointers-intentionally.md)
- [Chapter 099 - Report and Handle C Errors](notes/099-report-and-handle-c-errors.md)
- [Chapter 100 - Validate User Input Safely](notes/100-validate-user-input-safely.md)

### C problem solving

- [Chapter 101 - Solve Problems with a Clear Process](notes/101-solve-problems-with-a-clear-process.md)
- [Chapter 102 - Turn a Problem into a Logic Plan](notes/102-turn-a-problem-into-a-logic-plan.md)
- [Chapter 103 - Handle Errors and Edge Cases in a Solution](notes/103-handle-errors-and-edge-cases-in-a-solution.md)
- [Chapter 104 - Test a C Solution with Planned Cases](notes/104-test-a-c-solution-with-planned-cases.md)

### C projects

- [Chapter 105 - Build a Small C Console Project](notes/105-build-a-small-c-console-project.md)

### C tools and language features

- [Chapter 106 - Work with Calendar Date and Time](notes/106-work-with-calendar-date-and-time.md)
- [Chapter 107 - Generate Pseudo-Random Numbers](notes/107-generate-pseudo-random-numbers.md)
- [Chapter 108 - Use Macros for Compile-Time Substitution](notes/108-use-macros-for-compile-time-substitution.md)
- [Chapter 109 - Organize a C Program into Source Files](notes/109-organize-a-c-program-into-source-files.md)
- [Chapter 110 - Understand C Storage Classes](notes/110-understand-c-storage-classes.md)
- [Chapter 111 - Use Bitwise Operators on Integer Bits](notes/111-use-bitwise-operators-on-integer-bits.md)
- [Chapter 112 - Choose Fixed-Width Integer Types](notes/112-choose-fixed-width-integer-types.md)
- [Chapter 113 - Read Command-Line Arguments](notes/113-read-command-line-arguments.md)

### C data structures and algorithms

- [Chapter 114 - Understand Data Structures and Algorithms](notes/114-understand-data-structures-and-algorithms.md)
- [Chapter 115 - Search Data with Linear and Binary Search](notes/115-search-data-with-linear-and-binary-search.md)
- [Chapter 116 - Sort Values with Bubble Sort and `qsort`](notes/116-sort-values-with-bubble-sort-and-qsort.md)
- [Chapter 117 - Build a Last-In, First-Out Stack](notes/117-build-a-last-in-first-out-stack.md)
- [Chapter 118 - Process Items with a First-In, First-Out Queue](notes/118-process-items-with-a-first-in-first-out-queue.md)
- [Chapter 119 - Connect Data with a Linked List](notes/119-connect-data-with-a-linked-list.md)
- [Chapter 120 - Insert, Search, and Remove Linked List Nodes](notes/120-insert-search-and-remove-linked-list-nodes.md)
- [Chapter 121 - Organize Values in a Binary Search Tree](notes/121-organize-values-in-a-binary-search-tree.md)
- [Chapter 122 - Store Keyed Values in a Hash Table](notes/122-store-keyed-values-in-a-hash-table.md)
- [Chapter 123 - Compare Algorithm Costs with Big O](notes/123-compare-algorithm-costs-with-big-o.md)
- [Chapter 124 - Practice with Original C Examples](notes/124-practice-with-original-c-examples.md)
- [Chapter 125 - Find C Features in the Quick Reference](notes/125-find-c-features-in-the-quick-reference.md)

### C standards and advanced language topics

- [Chapter 126 - Choose a C Standard and Write Portable Code](notes/126-choose-a-c-standard-and-write-portable-code.md)
- [Chapter 127 - Understand Compilation and Linking](notes/127-understand-compilation-and-linking.md)
- [Chapter 128 - Share Interfaces with Headers and Linkage](notes/128-share-interfaces-with-headers-and-linkage.md)
- [Chapter 129 - Use C Type Qualifiers Correctly](notes/129-use-c-type-qualifiers-correctly.md)
- [Chapter 130 - Understand Integer Promotions and Conversions](notes/130-understand-integer-promotions-and-conversions.md)
- [Chapter 131 - Avoid Undefined Behavior and Unsequenced Operations](notes/131-avoid-undefined-behavior-and-unsequenced-operations.md)
- [Chapter 132 - Inspect Bit-fields and Object Alignment](notes/132-inspect-bit-fields-and-object-alignment.md)
- [Chapter 133 - Accept a Variable Number of Arguments](notes/133-accept-a-variable-number-of-arguments.md)
- [Chapter 134 - Initialize Objects with Designators and Compound Literals](notes/134-initialize-objects-with-designators-and-compound-literals.md)
- [Chapter 135 - Store Variable-Length Data in a Flexible Array Member](notes/135-store-variable-length-data-in-a-flexible-array-member.md)
- [Chapter 136 - Coordinate Shared Values with C Atomics](notes/136-coordinate-shared-values-with-c-atomics.md)
- [Chapter 137 - Handle Signals and Non-local Jumps Carefully](notes/137-handle-signals-and-non-local-jumps-carefully.md)
- [Chapter 138 - Use Essential C Library Utilities Safely](notes/138-use-essential-c-library-utilities-safely.md)
- [Chapter 139 - Build and Verify C Programs with Quality Tools](notes/139-build-and-verify-c-programs-with-quality-tools.md)

## License

These notes are available under the [MIT License](LICENSE).
