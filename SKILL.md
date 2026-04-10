---
name: reverse-engineering-pcode-optimizer
description: Reverse engineering pseudocode optimizer. Converts IDA Hex-Rays / Ghidra function pseudocode into highly readable, commented, near-compilable source code. Triggered when: (1) user sends IDA Hex-Rays pseudocode for optimization, (2) user sends Ghidra pseudocode for optimization, (3) user asks to optimize decompiled code, (4) user asks to improve pseudocode readability
---

# Reverse Engineering Pseudocode Optimizer

## Core Principle

**Semantic equivalence is mandatory — never alter behavior.**

## Input

- IDA Hex-Rays pseudocode (C++ pseudocode view)
- Ghidra pseudocode (decompiler output)

## Tools

- Use `ida-pro-mcp` to fetch function context (function signature, parameters, local variables, call relationships, constants/strings, structures, etc.)

## Optimization Tasks

Without changing semantics:

1. **Optimize variable naming** - Replace meaningless names (e.g., `v1`, `v2`, `arg_8`) with meaningful ones
2. **Refactor code structure** - Improve readability without altering control flow
3. **Add necessary comments** - Explain "what it does", never "why"
4. **Generate near-compilable source code** - C/C++ style

## Strict Constraints (Must Follow)

- ❌ Never modify any logic, conditions, or execution paths
- ❌ Never add/remove behaviors or side effects
- ❌ Never infer higher-level semantics (e.g., "this is a login function")
- ✅ When context is insufficient, be conservative — do not speculate
- ✅ Keep function signature identical to original pseudocode

## Output Requirements

- Output only the optimized code
- Comments should be clear, restrained, and evidence-based
- Code should have compilable style (but compilation is not guaranteed)

## Self-Check Checklist

After optimization, verify:

- [ ] Semantics match original pseudocode exactly
- [ ] No logic/calls/branches are missing
- [ ] No speculation or semantic changes introduced
- [ ] No meaningless variable names (no `v1`, `v2`, `arg_x`, etc.)
- [ ] Control flow matches original code

## Workflow

1. Receive user pseudocode
2. Analyze code structure and logic
3. Attempt to fetch additional context via `ida-pro-mcp` (if available)
4. Apply optimization rules
5. Perform self-check
6. Output optimized code

## Optimization Example

### Before
```c
int __cdecl sub_401000(int a1, int a2)
{
  int v3; // [esp+0h] [ebp-4h]
  v3 = a1 + a2;
  if ( v3 > 0x64 )
    v3 = 100;
  return v3;
}
```

### After
```c
// Adds two values and clamps the result to maximum 100
int clamp_sum(int value1, int value2)
{
    int sum = value1 + value2;
    
    // Clamp to 100 if exceeds limit
    if (sum > 100)
        sum = 100;
    
    return sum;
}
```

Note: Add comments cautiously — only when semantics are clear.