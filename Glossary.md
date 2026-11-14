# Glossary

This glossary defines terms shared by Wingman's core, server, CLI, and web interface.

- **Sandbox:** The isolated execution environment associated with a conversation.
- **Sandbox name:** The stable, human-readable identity assigned to a conversation’s sandbox, distinct from the ID of its current container.
- **Coder:** A specialist agent that implements, debugs and tests code inside a conversation sandbox.
- **Sandbox session:** A shell session within a sandbox. Its working directory and shell environment can carry over between commands while the session remains active.
- **Command execution:** One command or script submitted to a sandbox session for execution under Wingman's approval policy.
- **Uncertain outcome:** A state in which Wingman cannot establish whether an operation completed. An operation with an uncertain outcome must not be automatically retried.
