# UNDO: restore code in Claude Code

Claude Code saves a checkpoint before each of your prompts.

1. In Claude Code type /rewind, or press Esc twice when the input is empty.
2. A list of your messages appears. Pick the one after which things broke.
3. Choose an action:
   • restore code and conversation;
   • restore conversation only (code stays);
   • restore code only (conversation stays).
4. Check your site or app after the rewind.

Important:
• Rewind only restores edits Claude made with its file-editing tools.
• Terminal command changes and your manual edits aren't tracked.
• Sent emails, database writes and git pushes are not undone.
• For reliable history, commit to git.

Docs: https://code.claude.com/docs/en/checkpointing
More tips: https://t.me/neuromentorrr
Not official Anthropic/OpenAI material.
