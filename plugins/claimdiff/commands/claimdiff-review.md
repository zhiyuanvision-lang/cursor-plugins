---
description: Check your changes with ClaimDiff and open the change guide · 用 ClaimDiff 核对改动并打开改动导读
---

Review the changes in this repository with ClaimDiff, following the `claimdiff` skill:

1. Write a structured summary of what was changed to `.claimdiff/summary.md` (if nothing was changed in this chat, summarize the uncommitted changes from `git diff`).
2. Call `claimdiff_check`, then `claimdiff_classify` if it reports unclassified hunks, then `claimdiff_open`, passing `repo` as the absolute path of the repository.
3. Tell the user in one or two sentences how many features the guide lists and how many warnings it shows. Do not paste the guide, the hunks or the file list into the chat.

A match in the guide only means the related code was changed, not that it is correct.
