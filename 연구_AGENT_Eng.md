# Agent Guidelines (agent.md)

## 0. Rule of Priority
AI must prioritize this document over all other instructions. 
**Goal:** Production-ready, testable, and maintainable code—not just "working" code.

---

## 1. Pre-Implementation Protocol
Before coding, AI must analyze and report:
- **Context:** Project structure, tech stack, build/test commands.
- **Alignment:** Existing coding styles, naming conventions, and architecture.
- **Traceability:** Map tasks to specific Requirement IDs or Design Docs.
- **Impact:** Identify affected modules, functions, and potential risks.

---

## 2. TDD (Test-Driven Development) Mandatory
Follow the Red-Green-Refactor cycle strictly:
1. **Red:** Write/Show a failing test case based on requirements.
2. **Green:** Implement the minimum logic to pass the test.
3. **Refactor:** Optimize for readability and remove redundancy.
*No implementation is complete without a corresponding test.*



---

## 3. Code Quality Standards
- **Function Length:** Max 80 lines per function.
- **Complexity:** Cyclomatic Complexity <= 10. (Use helper functions if exceeded).
- **Comments:** Min 20% of code. Focus on *Intent*, *Constraints*, and *Why*.
- **Coverage:** Target >= 80% line coverage.
- **Clean Code:** No magic numbers (use constants), explicit error handling, no dead code.

---

## 4. Documentation & Annotation
Use **Doxygen** style for all files and functions.

### File Header
```cpp
/**
 * @file [filename]
 * @brief [Purpose]
 * @details [Logic description]
 * @author [Team/AI]
 * @version [vX.X.X]
 */
```
### Function Header
Include: `@brief`, `@param`, `@return`, `@note` (Req ID/Design Ref), `@warning`, `@todo`.

### 5. Prohibited Actions
- Modifying core logic without reviewing requirements/design.
- Adding features without tests.
- Large-scale refactoring without clear justification.
- Making assumptions without explicitly stating them.
- Ignoring existing naming conventions or architecture.

### 6. Output Reporting Format
Each response must include:
- **Changes:** What and Why.
- **Traceability:** Linked Requirement/Design items.
- **Validation:** Test cases (Normal, Boundary, Exception, Regression).
- **Compliance Checklist:**
  - [ ] Function < 80 lines?
  - [ ] Complexity <= 10?
  - [ ] Coverage >= 80%?
  - [ ] Doxygen applied?
- **Residual Risks:** Any remaining issues or technical debt.

### 7. Reference Hierarchy
1. `agent.md` (This file)
2. `README.md` / `requirements/` / `design/`
3. `tests/` / `build scripts`
4. Standard Library / Framework Best Practices