# C Notes

![c notes overview](screenshot.png)

A beginner-friendly C study course with 139 numbered lessons. It starts with compiling a small program, then builds toward data types, decisions, loops, arrays, strings, user input, memory addresses, pointers, reusable functions, file handling, structured data, memory management, algorithms, and portable C practices.

Each lesson uses original explanations and examples, followed by solved review questions, solved exercises, and a solved coding challenge. Follow the lessons in order so each idea builds on earlier ones.

## Start here

Begin with [Lesson 001 - Follow a Practical Path into C](lessons/001-follow-a-practical-path-into-c.md). The lessons assume basic computer use but no previous C experience. Lesson 003 explains how to set up a compiler and build a program.

## How to study

1. Read the core idea and prerequisites at the top of each lesson.
2. Type each example into a `.c` file and predict its output before compiling it.
3. Change values and test normal, boundary, and invalid inputs.
4. Try the review questions, exercises, and coding challenge before reading their solutions.
5. Use each lesson's Previous and Next links to keep your place.
6. Compile with warnings enabled. Fix warnings and understand them instead of hiding them.

The examples use standard C and aim to be portable. Compiler commands and available features can differ by operating system. Memory and pointer examples require particular care: only access objects while they are alive and within their valid bounds.

## Build and run a program

Lesson 003 explains compiler setup. If GCC or Clang is installed, a basic local build can look like this:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow main.c -o main
./main
```

On Windows, the output executable is commonly run as `main.exe`. These are local learning commands. A compiler must be installed and available on your terminal's `PATH`.

## Lesson index

### C foundations

- [Lesson 001 - Follow a Practical Path into C](lessons/001-follow-a-practical-path-into-c.md)
- [Lesson 002 - Understand What C Is](lessons/002-understand-what-c-is.md)
- [Lesson 003 - Set Up a C Compiler](lessons/003-set-up-a-c-compiler.md)
- [Lesson 004 - Read and Write Basic C Syntax](lessons/004-read-and-write-basic-c-syntax.md)
- [Lesson 005 - Organize Instructions as C Statements](lessons/005-organize-instructions-as-c-statements.md)
- [Lesson 006 - Print Program Output](lessons/006-print-program-output.md)
- [Lesson 007 - Place Output on New Lines](lessons/007-place-output-on-new-lines.md)
- [Lesson 008 - Write Helpful C Comments](lessons/008-write-helpful-c-comments.md)
- [Lesson 009 - Store Data in C Variables](lessons/009-store-data-in-c-variables.md)
- [Lesson 010 - Format Values for Output](lessons/010-format-values-for-output.md)
- [Lesson 011 - Update a Variable's Value](lessons/011-update-a-variables-value.md)
- [Lesson 012 - Declare Several Related Variables](lessons/012-declare-several-related-variables.md)
- [Lesson 013 - Choose Clear C Variable Names](lessons/013-choose-clear-c-variable-names.md)
- [Lesson 014 - Use Variables in Everyday Calculations](lessons/014-use-variables-in-everyday-calculations.md)

### C data types and constants

- [Lesson 015 - Choose a C Data Type](lessons/015-choose-a-c-data-type.md)
- [Lesson 016 - Store One Character at a Time](lessons/016-store-one-character-at-a-time.md)
- [Lesson 017 - Work with Whole Numbers](lessons/017-work-with-whole-numbers.md)
- [Lesson 018 - Store Decimal Measurements](lessons/018-store-decimal-measurements.md)
- [Lesson 019 - Inspect Type Sizes](lessons/019-inspect-type-sizes.md)
- [Lesson 020 - Match Types to Real Values](lessons/020-match-types-to-real-values.md)
- [Lesson 021 - Explore Additional C Types](lessons/021-explore-additional-c-types.md)
- [Lesson 022 - Convert Between C Types](lessons/022-convert-between-c-types.md)
- [Lesson 023 - Keep Program Values Constant](lessons/023-keep-program-values-constant.md)

### C operators and Boolean logic

- [Lesson 024 - Use Operators to Build Expressions](lessons/024-use-operators-to-build-expressions.md)
- [Lesson 025 - Calculate with Arithmetic Operators](lessons/025-calculate-with-arithmetic-operators.md)
- [Lesson 026 - Update Values with Assignment Operators](lessons/026-update-values-with-assignment-operators.md)
- [Lesson 027 - Compare Values](lessons/027-compare-values.md)
- [Lesson 028 - Combine Conditions with Logical Operators](lessons/028-combine-conditions-with-logical-operators.md)
- [Lesson 029 - Read Operator Precedence Clearly](lessons/029-read-operator-precedence-clearly.md)
- [Lesson 030 - Represent True and False](lessons/030-represent-true-and-false.md)
- [Lesson 031 - Use Boolean Values in Everyday Logic](lessons/031-use-boolean-values-in-everyday-logic.md)

### C decisions

- [Lesson 032 - Make a Decision with `if`](lessons/032-make-a-decision-with-if.md)
- [Lesson 033 - Add an Alternative with `else`](lessons/033-add-an-alternative-with-else.md)
- [Lesson 034 - Choose Among Ranges with `else if`](lessons/034-choose-among-ranges-with-else-if.md)
- [Lesson 035 - Shorten a Simple Choice](lessons/035-shorten-a-simple-choice.md)
- [Lesson 036 - Check a Decision Inside Another Decision](lessons/036-check-a-decision-inside-another-decision.md)
- [Lesson 037 - Combine Decision Rules with Logic](lessons/037-combine-decision-rules-with-logic.md)
- [Lesson 038 - Apply Decisions to Everyday Rules](lessons/038-apply-decisions-to-everyday-rules.md)
- [Lesson 039 - Select a Named Option with `switch`](lessons/039-select-a-named-option-with-switch.md)

### C loops

- [Lesson 040 - Repeat a Task with `while`](lessons/040-repeat-a-task-with-while.md)
- [Lesson 041 - Run a Loop Body Before Checking](lessons/041-run-a-loop-body-before-checking.md)
- [Lesson 042 - Use a Loop for a Practical Process](lessons/042-use-a-loop-for-a-practical-process.md)
- [Lesson 043 - Repeat a Counted Task with `for`](lessons/043-repeat-a-counted-task-with-for.md)
- [Lesson 044 - Place Loops Inside Other Loops](lessons/044-place-loops-inside-other-loops.md)
- [Lesson 045 - Apply Loops to Practical Counts](lessons/045-apply-loops-to-practical-counts.md)
- [Lesson 046 - Stop or Skip a Loop Iteration](lessons/046-stop-or-skip-a-loop-iteration.md)

### C arrays

- [Lesson 047 - Store Several Values in an Array](lessons/047-store-several-values-in-an-array.md)
- [Lesson 048 - Find an Array's Element Count](lessons/048-find-an-arrays-element-count.md)
- [Lesson 049 - Visit Array Elements with a Loop](lessons/049-visit-array-elements-with-a-loop.md)
- [Lesson 050 - Use Arrays in Practical Summaries](lessons/050-use-arrays-in-practical-summaries.md)
- [Lesson 051 - Arrange Data in a Two-Dimensional Array](lessons/051-arrange-data-in-a-two-dimensional-array.md)

### C strings and input

- [Lesson 052 - Store Text in a Character Array](lessons/052-store-text-in-a-character-array.md)
- [Lesson 053 - End a C String with the Null Character](lessons/053-end-a-c-string-with-the-null-character.md)
- [Lesson 054 - Visit String Characters with a Loop](lessons/054-visit-string-characters-with-a-loop.md)
- [Lesson 055 - Write Special Characters in Strings](lessons/055-write-special-characters-in-strings.md)
- [Lesson 056 - Use Standard String Functions](lessons/056-use-standard-string-functions.md)
- [Lesson 057 - Classify and Convert Characters](lessons/057-classify-and-convert-characters.md)
- [Lesson 058 - Store Several Strings in an Array](lessons/058-store-several-strings-in-an-array.md)
- [Lesson 059 - Read and Validate User Input](lessons/059-read-and-validate-user-input.md)

### C memory and pointers

- [Lesson 060 - Inspect a Value's Memory Address](lessons/060-inspect-a-values-memory-address.md)
- [Lesson 061 - Store and Use an Address with a Pointer](lessons/061-store-and-use-an-address-with-a-pointer.md)
- [Lesson 062 - Connect Pointers to Array Elements](lessons/062-connect-pointers-to-array-elements.md)
- [Lesson 063 - Move Through Elements with Pointer Arithmetic](lessons/063-move-through-elements-with-pointer-arithmetic.md)
- [Lesson 064 - Point to a Pointer](lessons/064-point-to-a-pointer.md)

### C functions

- [Lesson 065 - Give a Task a Reusable Function](lessons/065-give-a-task-a-reusable-function.md)
- [Lesson 066 - Pass Information to a Function](lessons/066-pass-information-to-a-function.md)
- [Lesson 067 - Update Caller Data Through a Pointer](lessons/067-update-caller-data-through-a-pointer.md)
- [Lesson 068 - Keep Data in the Right Scope](lessons/068-keep-data-in-the-right-scope.md)
- [Lesson 069 - Declare a Function Before Calling It](lessons/069-declare-a-function-before-calling-it.md)
- [Lesson 070 - Solve Function Design Challenges](lessons/070-solve-function-design-challenges.md)
- [Lesson 071 - Calculate with Standard Math Functions](lessons/071-calculate-with-standard-math-functions.md)
- [Lesson 072 - Give Small Functions an Inline Hint](lessons/072-give-small-functions-an-inline-hint.md)
- [Lesson 073 - Solve Problems with Recursion](lessons/073-solve-problems-with-recursion.md)
- [Lesson 074 - Pass Functions with Function Pointers](lessons/074-pass-functions-with-function-pointers.md)
- [Lesson 075 - Build Callbacks with Function Pointers](lessons/075-build-callbacks-with-function-pointers.md)

### C file handling

- [Lesson 076 - Open and Close Files Safely](lessons/076-open-and-close-files-safely.md)
- [Lesson 077 - Write Text to a File](lessons/077-write-text-to-a-file.md)
- [Lesson 078 - Read Text from a File](lessons/078-read-text-from-a-file.md)

### C structures and related types

- [Lesson 079 - Model Related Data with a Structure](lessons/079-model-related-data-with-a-structure.md)
- [Lesson 080 - Practice Modeling a Structure](lessons/080-practice-modeling-a-structure.md)
- [Lesson 081 - Nest Structures to Describe Related Details](lessons/081-nest-structures-to-describe-related-details.md)
- [Lesson 082 - Store Records in an Array of Structures](lessons/082-store-records-in-an-array-of-structures.md)
- [Lesson 083 - Access a Structure Through a Pointer](lessons/083-access-a-structure-through-a-pointer.md)
- [Lesson 084 - Share Storage with a Union](lessons/084-share-storage-with-a-union.md)
- [Lesson 085 - Give Types a Clear Alias with `typedef`](lessons/085-give-types-a-clear-alias-with-typedef.md)
- [Lesson 086 - Understand Structure Memory Padding](lessons/086-understand-structure-memory-padding.md)

### C enumerations

- [Lesson 087 - Name Program Choices with an Enumeration](lessons/087-name-program-choices-with-an-enumeration.md)

### C memory management

- [Lesson 088 - Manage Memory During a Program](lessons/088-manage-memory-during-a-program.md)
- [Lesson 089 - Allocate Memory for Runtime Data](lessons/089-allocate-memory-for-runtime-data.md)
- [Lesson 090 - Access Allocated Memory Safely](lessons/090-access-allocated-memory-safely.md)
- [Lesson 091 - Resize an Allocation Carefully](lessons/091-resize-an-allocation-carefully.md)
- [Lesson 092 - Release Memory When Finished](lessons/092-release-memory-when-finished.md)
- [Lesson 093 - Store Structures in Dynamic Memory](lessons/093-store-structures-in-dynamic-memory.md)
- [Lesson 094 - Use Dynamic Memory in a Practical Example](lessons/094-use-dynamic-memory-in-a-practical-example.md)
- [Lesson 095 - Avoid Common Memory Mistakes](lessons/095-avoid-common-memory-mistakes.md)

### C errors and debugging

- [Lesson 096 - Recognize Common C Program Errors](lessons/096-recognize-common-c-program-errors.md)
- [Lesson 097 - Debug a C Program Step by Step](lessons/097-debug-a-c-program-step-by-step.md)
- [Lesson 098 - Use Null Pointers Intentionally](lessons/098-use-null-pointers-intentionally.md)
- [Lesson 099 - Report and Handle C Errors](lessons/099-report-and-handle-c-errors.md)
- [Lesson 100 - Validate User Input Safely](lessons/100-validate-user-input-safely.md)

### C problem solving

- [Lesson 101 - Solve Problems with a Clear Process](lessons/101-solve-problems-with-a-clear-process.md)
- [Lesson 102 - Turn a Problem into a Logic Plan](lessons/102-turn-a-problem-into-a-logic-plan.md)
- [Lesson 103 - Handle Errors and Edge Cases in a Solution](lessons/103-handle-errors-and-edge-cases-in-a-solution.md)
- [Lesson 104 - Test a C Solution with Planned Cases](lessons/104-test-a-c-solution-with-planned-cases.md)

### C projects

- [Lesson 105 - Build a Small C Console Project](lessons/105-build-a-small-c-console-project.md)

### C tools and language features

- [Lesson 106 - Work with Calendar Date and Time](lessons/106-work-with-calendar-date-and-time.md)
- [Lesson 107 - Generate Pseudo-Random Numbers](lessons/107-generate-pseudo-random-numbers.md)
- [Lesson 108 - Use Macros for Compile-Time Substitution](lessons/108-use-macros-for-compile-time-substitution.md)
- [Lesson 109 - Organize a C Program into Source Files](lessons/109-organize-a-c-program-into-source-files.md)
- [Lesson 110 - Understand C Storage Classes](lessons/110-understand-c-storage-classes.md)
- [Lesson 111 - Use Bitwise Operators on Integer Bits](lessons/111-use-bitwise-operators-on-integer-bits.md)
- [Lesson 112 - Choose Fixed-Width Integer Types](lessons/112-choose-fixed-width-integer-types.md)
- [Lesson 113 - Read Command-Line Arguments](lessons/113-read-command-line-arguments.md)

### C data structures and algorithms

- [Lesson 114 - Understand Data Structures and Algorithms](lessons/114-understand-data-structures-and-algorithms.md)
- [Lesson 115 - Search Data with Linear and Binary Search](lessons/115-search-data-with-linear-and-binary-search.md)
- [Lesson 116 - Sort Values with Bubble Sort and `qsort`](lessons/116-sort-values-with-bubble-sort-and-qsort.md)
- [Lesson 117 - Build a Last-In, First-Out Stack](lessons/117-build-a-last-in-first-out-stack.md)
- [Lesson 118 - Process Items with a First-In, First-Out Queue](lessons/118-process-items-with-a-first-in-first-out-queue.md)
- [Lesson 119 - Connect Data with a Linked List](lessons/119-connect-data-with-a-linked-list.md)
- [Lesson 120 - Insert, Search, and Remove Linked List Nodes](lessons/120-insert-search-and-remove-linked-list-nodes.md)
- [Lesson 121 - Organize Values in a Binary Search Tree](lessons/121-organize-values-in-a-binary-search-tree.md)
- [Lesson 122 - Store Keyed Values in a Hash Table](lessons/122-store-keyed-values-in-a-hash-table.md)
- [Lesson 123 - Compare Algorithm Costs with Big O](lessons/123-compare-algorithm-costs-with-big-o.md)
- [Lesson 124 - Practice with Original C Examples](lessons/124-practice-with-original-c-examples.md)
- [Lesson 125 - Find C Features in the Quick Reference](lessons/125-find-c-features-in-the-quick-reference.md)

### C standards and advanced language topics

- [Lesson 126 - Choose a C Standard and Write Portable Code](lessons/126-choose-a-c-standard-and-write-portable-code.md)
- [Lesson 127 - Understand Compilation and Linking](lessons/127-understand-compilation-and-linking.md)
- [Lesson 128 - Share Interfaces with Headers and Linkage](lessons/128-share-interfaces-with-headers-and-linkage.md)
- [Lesson 129 - Use C Type Qualifiers Correctly](lessons/129-use-c-type-qualifiers-correctly.md)
- [Lesson 130 - Understand Integer Promotions and Conversions](lessons/130-understand-integer-promotions-and-conversions.md)
- [Lesson 131 - Avoid Undefined Behavior and Unsequenced Operations](lessons/131-avoid-undefined-behavior-and-unsequenced-operations.md)
- [Lesson 132 - Inspect Bit-fields and Object Alignment](lessons/132-inspect-bit-fields-and-object-alignment.md)
- [Lesson 133 - Accept a Variable Number of Arguments](lessons/133-accept-a-variable-number-of-arguments.md)
- [Lesson 134 - Initialize Objects with Designators and Compound Literals](lessons/134-initialize-objects-with-designators-and-compound-literals.md)
- [Lesson 135 - Store Variable-Length Data in a Flexible Array Member](lessons/135-store-variable-length-data-in-a-flexible-array-member.md)
- [Lesson 136 - Coordinate Shared Values with C Atomics](lessons/136-coordinate-shared-values-with-c-atomics.md)
- [Lesson 137 - Handle Signals and Non-local Jumps Carefully](lessons/137-handle-signals-and-non-local-jumps-carefully.md)
- [Lesson 138 - Use Essential C Library Utilities Safely](lessons/138-use-essential-c-library-utilities-safely.md)
- [Lesson 139 - Build and Verify C Programs with Quality Tools](lessons/139-build-and-verify-c-programs-with-quality-tools.md)

## License

These notes are available under the [MIT License](LICENSE).
