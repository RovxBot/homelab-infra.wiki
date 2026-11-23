# cooked-k8s wiki rewrite — delivery notes

**Prepared:** 23 November 2026  
**Source snapshot:** `RovxBot/homelab-infra` main at `7771bbfc12e3691fbe7c4a770a9029ad0ed4e85e`.

## Contents

The ZIP contains exactly 23 ready-to-review Markdown files, preserving the filenames supplied by the repository owner, including `_Sidebar.md` and `_Footer.md`.

The structure follows the previously agreed Microsoft Learn-inspired writing standard: clear lead, component/architecture distinctions, short meaningful tables, copyable read-only diagnostics, safety warnings where required, and authoritative source links.

## Source limitation

The separate GitHub Wiki Git repository could not be retrieved through the available network or GitHub integration. These files are **complete replacement drafts** based on previously developed page drafts, current `homelab-infra` configuration, selected verified live Kubernetes state and the installed template kit. They are **not** line-by-line edits of the currently published wiki. Review a local diff before replacing any page, because unpublished notes or procedures may exist on the original pages.

No files were published, edited or pushed to the GitHub Wiki.

## Current-state cautions to preserve when publishing

1. `docs/decisions/0001-lan-nodeport-access.md` has an outdated Home Assistant NodePort description. Current `apps/home-assistant/service.yaml` is `ClusterIP:8123`.
2. The Kubescape vulnerability schedule and correction in PR #2201 exist, but the next unattended full cohort acceptance was not evidenced at the snapshot; current-image coverage must not be represented as complete.
3. The observed Gitea cold backup Job was failed during the prior review. Live backup health should be investigated independently. The wiki deliberately documents backup design rather than a stale transient result.
4. No standalone Kyverno page was requested. Kyverno is referenced only to explain the security model and namespace ownership boundaries.
5. Private Talos machine inventories and credentials were not included. Exact per-node hardware capacity must be checked from the private inventory and live nodes before publishing a numerical capacity table.

## Suggested review process

1. Clone the wiki repository into a separate workspace: `git clone https://github.com/RovxBot/homelab-infra.wiki.git`.
2. Copy the 23 Markdown files into the checkout, after saving the originals in a branch or another protected copy.
3. Review `git diff --check` and `git diff --stat`, followed by the complete changes to any pages with existing specialised procedures.
4. Preview GitHub Wiki rendering of diagrams, tables, admonitions, sidebar and footer.
5. Confirm links and accepted production claims; publish the documentation change only after review.

This bundle intentionally contains no CI, live Secret or Terraform state changes.
