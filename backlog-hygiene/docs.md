---
title: "Getting started: Backlog Hygiene for Jira"
permalink: /backlog-hygiene/docs
---

# Getting started with Backlog Hygiene for Jira

Backlog Hygiene sweeps your Jira backlog and suggests:
- duplicates to merge;
- obsolete work items to close (made moot by work already done);
- stale, low-value items to close.

You review each suggestion and approve or reject it. **Nothing changes in Jira until you approve.**


---

## 1. Who can do what

| Action | Who |
|---|---|
| Open the **Backlog Hygiene** page and read the review queue | Anyone who can open the page in Jira |
| **Run sweep now**, **Resume sweep**, **Approve**, **Reject**, change **Sweep settings** and **Close settings** | **Jira administrators** only |
| See **Label clean-up (preview)**, **Merge**, **Revert** label groups | **Jira administrators** only |

Changes approved in the queue are made by the app (shown as the app user in Jira history). The comment it adds says the change was approved.

## 2. First-time setup (about 2 minutes)

1. In Jira, open **Apps → Backlog Hygiene**.
2. Next to **Sweep settings**, select **Show**.
3. Under **Projects to sweep**, choose the projects to clean up. The app can only see projects it has access to.
4. Check the defaults and change them if you like:
   - **Stale after (days without activity):** 180. Open items with no activity for this long are checked for staleness (30–1095).
   - **Run the sweep automatically every week:** on.
   - **Weekly run day (UTC):** Monday.
   - **Show suggestions from confidence:** 70%. Lower-confidence suggestions are hidden; the page tells you how many.
5. Select **Save sweep settings**.
6. Optional: next to **Close settings**, select **Show** to choose how approved changes close items in each project (see section 5).

## 3. Your first sweep

Select **Run sweep now**. The sweep runs in the background, so you can leave the page. The **Latest sweep** box shows what it's doing:
- **Reading work items**;
- **Summarising items**, with a progress bar;
- **Finding candidates**;
- **Judging candidates**, with a progress bar;
- **Finished**.

**How long it takes:** the first sweep reads and judges everything. Atlassian limits how fast an app can use AI, so expect roughly:

| Open work items | First sweep |
|---|---|
| 300 | under an hour |
| 3,000 | about 2–3 hours |

**Later sweeps are much faster.** They only re-check items that changed since the last sweep. A typical week takes minutes.

**During the free trial**, a sweep covers your **500 most recently active open items**. The page shows **Trial sweep: a sample of your backlog**. After purchase, sweeps cover the whole backlog. On large backlogs this takes more than one sweep, because each sweep judges a limited number of candidates and each site has a monthly AI usage limit (shown on the page). Later sweeps pick up where earlier ones stopped.

**If a sweep stops** (for example after a platform interruption), the page shows a warning with a **Resume sweep** button. Resuming continues where it stopped and keeps the work already done. A sweep with no progress for 20 minutes counts as stopped. The daily check also resumes stopped sweeps automatically, up to three times.

## 4. Reviewing the queue

The **Review queue** lists the suggestions from the latest finished sweep, highest confidence first. Each row shows:
- **Suggestion:** what to do, and the items involved, with links.
  - **Merge duplicate (close the second, keep the first):** both items describe the same problem or request. The first item is kept; the second is closed.
  - **Close as obsolete:** the item was made moot by work already done. The row names the item that superseded it, if any.
  - **Close as stale:** old, no recent activity, little value left.
- **Why:** the reason, and for merges any details from the duplicate that will be carried over.
- **Confidence.**
- **Decision:** **Approve** and **Reject**, or the outcome: **To review**, **Applied**, **Rejected**, **Failed**.

**What Approve does:**

| Suggestion | Changes in Jira |
|---|---|
| Merge duplicate | Links the closed item as **duplicates** the kept item. Adds a comment on the kept item with the reason and the details carried over, and a comment on the closed item. Closes the duplicate (see section 5). |
| Close as obsolete / stale | Links it to the item that superseded it (if any), adds a comment with the reason, and closes it. |

**What Reject does:** hides the suggestion permanently. It won't be suggested again in later sweeps.

If an approval shows **Failed**, the reason is shown in the row. Some steps may already have happened (for example the link); check the item and approve again or finish it by hand.

## 5. Close settings: fitting your workflows

Workflows differ between projects, so each project has its own close settings (under **Close settings → Show**):

- **Close to status:** the Done status to move items to. **Automatic (first Done status)** uses the first transition into a Done-category status.
- **Resolution: Duplicates (merge)**, **Resolution: Obsolete / superseded**, **Resolution: Stale, low value:** the resolution to set for each kind of close. Defaults: Duplicate, Won't Do, Won't Do. You can also choose **Don't set a resolution**.
- **If the workflow cannot set the resolution, add a label…:** many workflows have no resolution screen on their Done transition, so a resolution can't be set when closing. With this on, the app adds a label instead: `hygiene-duplicate`, `hygiene-obsolete` or `hygiene-stale`.

Select **Save** for each project you change.

**Finding everything the app closed** (JQL):

```
labels in (hygiene-duplicate, hygiene-obsolete, hygiene-stale)
```

or, where the resolution could be set:

```
resolution in (Duplicate, "Won't Do") AND comment ~ "Backlog Hygiene"
```

## 6. Label clean-up (preview)

Labels drift: `payments` and `payment`, `iOS` and `ios`, `front-end` and `frontend`. Filters and boards that use one spelling miss the work items that carry another. Each sweep also lists the labels used in the swept projects and groups the ones that are the same label written differently.

**What counts as the same label.** Only spelling variants: a different case (`iOS`, `ios`), a different separator or none (`front-end`, `front_end`, `frontend`) and a plural (`payment`, `payments`). Labels that differ by a number (`sprint-12`, `sprint-13`) or by a prefix (`team-a-api`, `team-b-api`) are never grouped. No AI is used for labels.

**Reviewing a group.** Open the **Label clean-up (preview)** section on the Backlog Hygiene page (Jira administrators only). Each group shows its labels with how many work items carry each one. The label to keep is in bold; pick another from the list if you prefer it. Then:
- **Merge**: on every work item in the swept projects that carries one of the other labels, open or closed, the app adds the label you kept and removes the others. It uses Jira's bulk edit with notifications off, so watchers aren't emailed.
- **Looks right**: records that the group is correct without changing anything in Jira. You can still merge it later.
- **Reject**: the group is wrong. The same group isn't suggested again in later sweeps; a group with a different set of labels can be.

**Undo.** **Revert** is shown on a merged group for 7 days. It puts the original labels back on the work items the merge changed. After 7 days, or after **Delete app data**, a merge can no longer be reverted.

**Limits.** A single merge changes at most 5,000 work items. A bigger group stops before changing anything and says so.

**Turning it on or off.** Under **Sweep settings**, tick or clear **Suggest label clean-ups (preview): find labels that mean the same thing**, then **Save sweep settings**. It is on for sites that installed the app after label clean-up was released (25 December 2026). On sites that installed it earlier it starts off, so nothing new appears until an administrator turns it on.

## 7. Weekly sweeps

With **Run the sweep automatically every week** on, the app checks once a day and runs a sweep on your **Weekly run day (UTC)**. If a sweep already ran in the last 6 days, or one is still running, it waits. Turn it off to sweep only when you select **Run sweep now**.

## 8. FAQ

**Does it use our Rovo credits?**
No. The app uses AI through Atlassian's Forge platform, and the vendor pays for that usage.

**Where does our data go?**
To Atlassian's platform only: the app runs on Atlassian Forge ("Runs on Atlassian"), has no servers of its own, and sends none of your work item content to us. Its AI analysis uses Atlassian's Forge LLMs service, which Atlassian runs on Amazon Bedrock. See the [privacy policy](privacy) for what it reads and stores, where, and for how long.

**Can it change items without asking?**
No. Every change needs a Jira administrator to select **Approve**.

**Why don't I see some suggestions?**
Suggestions below **Show suggestions from confidence** are hidden; the page says how many. Rejected suggestions are hidden permanently. The queue shows only the latest finished sweep.

**It suggested something wrong. What should I do?**
Select **Reject**. That suggestion won't come back.

**Which items does it look at?**
Open items in the selected projects, plus done items updated in the last 12 months (used to recognise items made obsolete by finished work). It doesn't read attachments or user profiles.

**Can I undo an approval?**
Not with one click. Reopen the item in Jira, and remove the link and the `hygiene-*` label if they were added. The app's comment records what it did.

## 9. Support

Email support@coregent.com.au: include your Jira site URL and, if relevant, the time of the sweep or the item keys.
