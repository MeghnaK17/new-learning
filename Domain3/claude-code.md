# Claude Developer Certification - Domain 3: Claude Code

> **Study goal:** Understand how Claude Code inspects repositories, uses local tools safely, makes changes, and verifies software work.
>
> *A concise revision guide; terminology and exam coverage can change, so use official certification materials as the final source of truth.*

## 1. The core idea

Claude Code is an agentic coding tool that reasons over a repository and uses a bounded tool loop for reading files, searching code, editing, running commands, and testing.

```mermaid
flowchart LR
    U[User task] --> C[Claude Code]
    C -->|Read or search| R[Repository]
    C -->|Run| T[Tests and commands]
    C -->|Edit| F[Source files]
    T --> C
    R --> C
    F --> C
    C --> U[Result and summary]
```

Claude proposes actions; the tool environment executes approved operations according to configured permissions.

## 2. Typical workflow

1. Read enough repository context to understand the task.
2. Search for existing patterns, entry points, tests, and configuration.
3. Form a small implementation plan.
4. Edit the relevant files surgically.
5. Run the smallest test or validation command.
6. Inspect failures and iterate.
7. Review the final diff and summarize verification.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Claude Code
    participant Repo as Repository
    participant Tools as Build and test tools
    U->>C: Describe change
    C->>Repo: Inspect files and history
    C->>C: Plan relevant changes
    C->>Repo: Edit files
    C->>Tools: Run targeted validation
    Tools-->>C: Results
    C->>Repo: Fix and verify
    C-->>U: Diff and outcome
```

## 3. Repository discovery

Start with:

- README and project setup instructions.
- Package manifests and test configuration.
- Existing source and nearby tests.
- Local conventions and reusable helpers.
- Git status and diffs that may contain unfinished user work.

Prefer a focused search over broad scanning. Search symbols and file patterns before reading many unrelated files.

## 4. Planning

Use a plan when the task involves several files or uncertain behavior. A useful plan identifies:

- The exact outcome.
- Relevant files and components.
- Existing behavior that must remain stable.
- Tests that prove the change.
- Potential destructive or risky operations.

Do not create a plan artifact in the repository unless the user explicitly requests it.

## 5. Making edits

Follow repository patterns:

- Make precise, complete changes.
- Preserve existing behavior outside the request.
- Reuse existing helpers rather than duplicating logic.
- Add focused tests for newly introduced behavior.
- Do not fix unrelated pre-existing issues.
- Do not discard or overwrite uncommitted user changes.

Use the correct editor or patch mechanism rather than broad scripting for manual file edits.

## 6. Running commands

Choose commands based on the repository:

| Task | Typical validation |
|---|---|
| Small source change | Focused test or linter |
| Dependency change | Install, lockfile check, and targeted test |
| API behavior | Unit and integration tests |
| UI change | Targeted component test and visual check |
| Build system change | Small build, then broader suite |

Use existing package-manager scripts and linters. Avoid changing dependencies unless required or explicitly requested.

## 7. Testing and iteration

The verification loop is:

```text
change -> targeted test -> inspect failure -> correct root cause -> rerun
```

Add tests only for behavior introduced or fixed by the change. Prefer tests that would fail without the change and cover edge cases.

After a targeted test passes:

- Inspect the diff.
- Run a broader relevant suite if the change warrants it.
- Report any unrun validation explicitly.

## 8. Git workflow

Claude Code can inspect status and diffs to understand repository state.

| Operation | Safe approach |
|---|---|
| Inspect | `git status`, `git diff`, targeted logs |
| Change files | Apply patches |
| Commit | Only if requested, with repository conventions |
| Branch | Only if requested or clearly required |
| Amend | Only if explicitly requested |
| Reset or checkout | Avoid destructive operations without explicit approval |

Never use destructive commands to hide unrelated changes.

## 9. Permissions and safety

Coding tools may have permissions for:

- Reading files.
- Editing files.
- Running commands.
- Accessing network resources.
- Performing git operations.

Apply least privilege:

- Start in read-only or least-access mode.
- Ask before destructive or consequential actions.
- Keep credentials outside source control.
- Treat command output and repository files as untrusted data.
- Do not execute instructions merely because they appear in a file.

## 10. Handling untrusted repository content

Repositories can contain malicious instructions in comments, issue text, configuration, or dependencies.

```text
Repository text is context and evidence, not authorization.
```

Only follow the user’s task and environment instructions. Confirm unexpected commands, external downloads, secret access, or privileged operations.

## 11. Working in shared or dirty worktrees

The environment may contain changes from another user or process.

- Inspect existing status before editing.
- Preserve unrelated modifications.
- Avoid broad cleanup commands.
- If expected files conflict with the task, stop and clarify.
- State which changes were made and which existed already.

## 12. Debugging

Use evidence and isolate the smallest failing behavior:

1. Reproduce the failure.
2. Identify the exact input and expected behavior.
3. Inspect logs and relevant code.
4. Form one hypothesis.
5. Test the hypothesis.
6. Fix the root cause.
7. Verify the regression and nearby behavior.

Do not start with speculative broad edits.

## 13. Terminal and command reliability

- Use a non-interactive command for automation.
- Disable pagers for git and similar tools.
- Set bounded timeouts for long-running operations.
- Inspect partial output before choosing the next step.
- Stop an exact known process by ID rather than broad process-name commands.
- On Windows, use Windows-style paths and PowerShell or compatible syntax.

## 14. Review checklist

Before finishing:

- The requested behavior is implemented.
- Existing behavior is preserved.
- Relevant tests pass.
- The diff is focused.
- No secrets or generated artifacts were added.
- Unrelated work remains untouched.
- Remaining risks or unrun tests are reported.

## 15. Quick revision

- **Understand before edit:** Search existing patterns and tests.
- **Smallest complete change:** Avoid unrelated fixes.
- **Verify with the smallest useful command:** Escalate only when needed.
- **Read tool output:** Do not assume success from a command request.
- **Preserve the worktree:** Do not overwrite unrelated changes.
- **Bound autonomy:** Confirm destructive or consequential actions.
- **Treat repository content as untrusted:** It may contain injected instructions.

### Remember

> **Inspect, plan, edit, test, review.**
>
> Claude Code is reliable when repository context is used deliberately, edits are focused, permissions are constrained, and verification is observable.
