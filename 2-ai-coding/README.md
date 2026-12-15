# 2. AI Coding

## Purpose

This section records how AI assistance was used during programming, how generated code was reviewed, and how an observed issue was investigated.

## Required evidence

For the final submission, include:

1. A short description of the coding task.
2. The prompt given to the AI tool.
3. The relevant AI-generated code or a small, self-contained example.
4. The bug or unexpected behaviour identified.
5. The corrected code or change.
6. How the fix was tested and the observed result.

## Debugging example to complete

During development work, a Python `SyntaxError` was encountered in the Streamlit mini-project. The reported message was:

`SyntaxError: expected 'except' or 'finally' block`

The error location was reported near `st.divider()` in `app.py`. This indicates that Python was parsing a `try` block that did not have a syntactically valid matching `except` or `finally` clause.

**Do not treat this note as proof of the exact fix.** Add the actual corrected code or describe the specific indentation/block change made, then record the successful re-run as evidence.

Use `bug-fix-record.md` to complete the record.
