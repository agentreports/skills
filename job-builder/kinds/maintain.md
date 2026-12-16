# Maintain jobs

Checks something and keeps it in shape: a site audit, broken links, stale docs, dependency updates.

## Questions
- What does it check, and where?
- What does "healthy" look like? Ask for the rules, such as "every page loads in under 3 seconds".
- What may it fix on its own, and what should it only report?
- How should it rank problems: by how many people they affect, by how easy they are to fix?

## Report sections that usually fit
1. **Summary:** healthy or not, in a line.
2. **Checks:** a repeating `checklist_item` block with one item per check and a tally bar, or a `progress_meter` for a score against a goal.
3. **Fixed:** `links_and_files` for what it changed, such as pull requests.
4. **Needs you:** `decision` blocks for fixes it shouldn't make alone.
