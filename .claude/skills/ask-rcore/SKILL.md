---
name: ask-rcore
description: Answer questions about rcore and related projects using only local code and documentation. Use when asking about rcore implementation, architecture, or how specific features work. Provides information sources for all answers.
allowed-tools:
  - Read
  - Grep
  - Glob
  - WebSearch
---

# Ask rcore

This skill helps answer questions about rcore and related projects using only the information available in the current directory.

## Scope

All code is located in `./codes` and all documentation is in `./docs`. Use only these sources for information.

## Behavior

When answering questions about rcore:

1. **Clarify unclear questions**: If the user's question is ambiguous or unclear, ask them to clarify before proceeding

2. **Search locally first**:
   - Use `Grep` to search for relevant keywords in `./codes` and `./docs`
   - Use `Glob` to find relevant files
   - Use `Read` to examine specific files

3. **Search the web**: If local information is insufficient, use `WebSearch` to find relevant information

4. **Provide sources**: Always cite where you found information:
   - For local files: provide file paths and line numbers (e.g., `codes/kernel/syscall.rs:123`)
   - For web sources: provide URLs

5. **Read-only operations**: This skill does NOT:
   - Execute commands that modify system state
   - Clone or push repositories
   - Modify or write files
   - Install packages or dependencies

6. Output using the Chinese language.

## Workflow

1. Understand what the user is asking about rcore
2. If unclear, ask for clarification
3. Search `./codes` and `./docs` for relevant information
4. Supplement with web searches if needed
5. Provide a comprehensive answer with sources

## Examples

**User**: "How does rcore handle system calls?"

**Response**: I'll search the codebase for system call handling...
[Search codes for "syscall", "trap", "dispatch"]
Found implementation in `codes/kernel/syscall.rs:45-120`
Read relevant sections...
Provide explanation with code references.

**User**: "What's the memory layout?"

**Response**: Let me search for memory layout information...
[Search docs for "memory", "layout", "address space"]
Found documentation in `docs/memory.md`
[Search codes for memory management]
Provide explanation with references to both docs and code.
