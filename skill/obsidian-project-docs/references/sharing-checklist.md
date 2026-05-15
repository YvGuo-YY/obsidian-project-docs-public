# Sharing Checklist

Use this checklist before publishing the workflow to other people.

## Remove Personal Coupling

- Replace absolute local paths with placeholders
- Replace personal cloud-storage paths with generic vault paths
- Remove personal repo names, usernames, and machine-specific conventions
- Remove any local-only automation assumptions that others may not have

## Keep the Public Part Stable

- Publish the skill folder itself
- Publish [configuration-template.md](configuration-template.md)
- Publish [project-template-structure.md](project-template-structure.md)
- Keep plugin requirements explicit
- Keep optional features clearly marked as optional

## Keep the Private Part Separate

- Personal `AGENTS.md` rules can stay local
- Personal Bark or notification rules should stay local
- Personal Git remotes and backup strategy should stay local
- Personal homepage links can stay local unless they are generic enough to share

## Recommended Split

Public:

- skill logic
- configuration template
- project tier structure
- shareable template conventions

Private:

- current vault root
- homepage location
- exact project area naming
- personal Git remote and backup policy
- private notification or automation rules

## Final Review

- Search for absolute paths
- Search for usernames
- Search for private hostnames
- Search for secrets, tokens, or raw sensitive logs
- Make sure the user-facing guidance still works if someone uses a different vault structure
