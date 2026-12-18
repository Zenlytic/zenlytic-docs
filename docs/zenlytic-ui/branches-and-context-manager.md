---
description: >-
  Each chat works on a branch of your data model. Zoë proposes changes there,
  and your team reviews and deploys them from the Context Manager.
---

# Branches and the Context Manager

Every chat works on a branch of your workspace's data model. Use branches to let Zoë change measures, descriptions, instructions, and skills without touching what everyone else sees, then review the changes and deploy them to production when they're ready.

Only people who can edit the data model see branches and the Context Manager. Everyone else's chats run on production.

For Zoë to make changes, **Context Editing** must be on in your workspace's chat settings. It is on by default.

## How branches work

* **Production** is the live branch. Dashboards and Explore always use it, and new chats start on it.
* **Development branches** hold changes that aren't live yet. A chat on a development branch answers questions with that branch's data model, so you can test a change before anyone else sees it.

The branch a chat is on appears in the bar under the chat box, labeled **production branch** or **development branch**.

![Branch bar under the chat box on a development branch](../.gitbook/assets/zoe-git-chat-branch-bar.png)

## Choose a branch for a chat

New chats start on production. To start on another branch:

1. Open a new chat.
2. Select the branch name under the chat box and pick a branch.
3. Send your first message.

After the first message, the chat stays on its branch. To move a chat to another branch, ask Zoë, for example: "Switch this chat to the `add-gross-margin` branch."

If a chat's branch is deleted, the chat moves back to production on its next message.

## Let Zoë change the data model

Ask Zoë to add or change measures, descriptions, instructions, or skills. Zoë saves every change to a development branch:

* If the chat is on a development branch, including one you created, Zoë makes its changes there. It stays on that branch unless you ask it to switch.
* If the chat is on production, Zoë first moves it to a development branch, either an existing one or a new one. It never changes production directly.

To keep changes on your own branch, pick it under the chat box before your first message, or ask Zoë to switch to it. A chat on production may not end up on your branch unless you name it. Commit any edits you made by hand first, so Zoë works from them.

Zoë validates each change before saving it. A change that fails validation isn't saved.

## What uses the branch

Queries in a chat use the chat's branch as it was last saved. Everything else uses production:

* Dashboards
* Explore
* Proactive Agents

On a development branch, a warning icon in the bar under the chat box shows that saves run on production. When you save an artifact or Proactive Agent from that chat, Zenlytic warns that it may depend on changes that exist only on the branch. It still saves, but it runs on production. Deploy the branch first if what you save needs its changes. Saving a static artifact doesn't warn, because its numbers are a snapshot.

## Open the Context Manager

The Context Manager shows the files on the chat's branch. Open it in either of two ways:

* **Beside a chat:** select **Context** under the chat box, or select **Context Manager** in the left navigation.
* **As a full page:** in the panel beside the chat, select **Open Context Manager page**.

![Context Manager beside a chat on production](../.gitbook/assets/zoe-git-context-panel.png)

In the Context Manager you can:

* Browse the file tree, or find a file with **Search this branch**.
* Open a file's **History** to see the changes made to it.
* Add a file to the chat, so Zoë works with it. See [Add a file to the chat](#add-a-file-to-the-chat).
* On the full page, open the branches list to see all branches, create one, or delete one. You can't delete production.
* Edit files on a development branch, and commit your changes.

## Add a file to the chat

With the Context Manager open beside a chat, hover over a file in the file tree and select **Add to chat** (the sparkle icon). Zoë then works with that file in the chat, so you don't have to type its path.

![Add to chat button on a file in the file tree](../.gitbook/assets/zoe-git-add-to-chat.png)

Use it when you want Zoë to read or change a specific view, model or skill file. Zoë works from the file as saved on the chat's branch, so commit any edits you made by hand first.

## Review and deploy changes

On a development branch, the Context Manager shows **Compare Changes** and **Deploy Changes**.

![Context Manager on a development branch with Compare Changes and Deploy Changes](../.gitbook/assets/zoe-git-full-page-dev-branch.png)

1. Select **Compare Changes** to review each changed file against production.
2. Select **Deploy Changes**, review the changes, and select **Commit Changes**.
3. Describe what you changed, then select **Deploy**.

Zenlytic validates the branch and then merges it into production as a single change. If production changed since the branch was created, those newer changes are merged into the branch first. **Deploy Changes** is disabled while checks run or while conflicts or validation errors remain. If you can't deploy, it doesn't appear.

After a deploy, the chat stays on its branch, which now matches production. Keep working on it for your next change.

## Permissions

| Role | Edit and commit on development branches | Deploy to production |
| ---- | --------------------------------------- | -------------------- |
| Org Admin, Admin, Develop | ✓ | ✓ |
| Develop without Deploy | ✓ | |
| Explore, View, Restricted | | |

To edit production directly, the workspace must allow direct edits on the production branch, and you must be able to deploy. Turn that setting off to require every change to go through a development branch.

For the full list of permissions, see [User Roles](user_roles.md).

## Limits

* **No approval step.** Anyone who can deploy can deploy any branch. Use the Develop without Deploy role to keep deploys with a smaller group.
* **Hand edits aren't validated when you save them.** Changes you make yourself in the Context Manager are validated when you deploy, not when you commit. Zoë validates its own changes before saving them.
* **A deploy includes newer production changes.** Because newer production changes are merged in at deploy time, what you deploy can differ from what you compared. Select **Compare Changes** again right before deploying if production changed recently.

## FAQ

**Zoë made a change. Why don't I see it on my dashboard?**\
The change is on a development branch. Someone with deploy permission needs to review it and select **Deploy Changes**.

**Why can't I see the Context Manager?**\
Your role can't edit the data model. Develop without Deploy, Develop, Admin and Organization Admin can.

**Will Zoë use a branch I created?**\
Yes, if the chat is on that branch. From production it may use a different one, so name your branch when you ask.

**How do I move a chat to another branch?**\
Ask Zoë to switch, or start a new chat and pick the branch before your first message.

**How do I get Zoë to look at a specific file?**\
Hover over the file in the Context Manager's file tree and select **Add to chat**. You can also name the file's path in your message.

**Can I preview a dashboard or Explore on a development branch?**\
No. Both always use production. Test the change in a chat on that branch, then deploy.
