# Tutorial: your first Kettle sitting

**You will:** install Kettle's core program from source, open it in your browser (the **web sitting**), register a practice folder, set up its review queue, review one file, and finish the batch.

**You need:** Python 3.11+, a supported agent command-line tool already installed and signed in (the default is `claude`).

Words to know: the **Desk** is the set of files Kettle keeps for a project in `.kettle/`; the **Kettle agent** (or curator) is the AI agent that prepares your queue; **founding** is the first-time setup of a Desk.

This is a **lesson**, not a complete feature map. For what a release must pass see [release gates](../reference/release-gates.md). For architecture see [explanation](../explanation/architecture.md).

---

## 1. Make a new practice folder

The agent reads and may edit files here, so use nothing private or irreplaceable. The folder must be under your home directory.

```sh
mkdir ~/kettle-practice && {
  printf '# Practice notes\n\nSome of these notes are unfinished.\n' > ~/kettle-practice/notes.md
  printf '# To do\n\n- Decide which notes to keep.\n' > ~/kettle-practice/todo.md
}
```

If `mkdir` says the folder already exists, nothing is written. Pick a new name and use it in place of `kettle-practice` below.

---

## 2. Get the core

```sh
git clone https://github.com/charlesberret/kettle-core.git
cd kettle-core
python3 -m venv .venv
.venv/bin/pip install -e .
.venv/bin/kettle doctor
```

`doctor` checks that the installation is healthy. The one thing it may change is to remove a leftover record of a Kettle server that is no longer running. If it reports a problem, fix that before going on. One exception: at this stage it looks for the default agent, `claude`. If that is the only problem and you use another supported agent, finish the setup window in step 3, then run `doctor` again. Keep using `.venv/bin/kettle` from the `kettle-core` folder for the rest of this tutorial.

---

## 3. Start the local server

```sh
.venv/bin/kettle --web
```

Open the address Kettle prints, normally [http://127.0.0.1:4242](http://127.0.0.1:4242). Leave this process running. The first time, a setup window asks which agent to use: choose the one you signed in to and select **save & continue**.

---

## 4. Register the folder

**Add Project** opens by itself when you have no projects yet; otherwise choose **+ Project** in the project menu. Enter:

- a name;
- the folder path, `~/kettle-practice`;
- a sentence or two answering "What's the state of this project and how could a second reader help?" For example: *These are practice notes. Point out anything stale or unfinished.*

Select **Start Interview**.

(From a second terminal in the `kettle-core` folder, the same registration is `.venv/bin/kettle add ~/kettle-practice --note "These are practice notes. Point out anything stale or unfinished."`)

---

## 5. Found the Desk

1. Answer the agent's questions in the chat pane.
2. When you have said enough, select **Auto: let the Kettle agent decide**. The agent drafts a Desk proposal.
3. Read the proposal. Edit it, or ask for changes in chat.
4. Select **Approve**. Kettle now writes the project's charter (its review rules) and the first queue entries. Wait for this to finish. If the proposal is still showing afterwards, revise it and approve again.

---

## 6. Review one entry

1. Open an entry in the queue and read its **brief**, then the file.
2. Edit the file if it needs it, and save.
3. Optionally leave a **Comment** for the agent.
4. Select **Approve** when you have decided. This records your decision; it does not publish, push or send anything, and with default settings it does not close the batch.

If a file does not belong in the review, choose **Not this** instead.

---

## 7. Finish the batch

Select **Finish batch** (commands and design notes call this a **sweep**), then confirm **Finish batch** in the dialog. You may instead stop once you have found the button. When you do finish, Kettle applies the decisions you marked, reviews what changed, saves a record of the round, and lines up the next files. Entries you did not approve are not treated as cleared. Do not edit while it runs.

---

## 8. Optional: the same Desk from the terminal

In a second terminal, from the `kettle-core` folder:

```sh
.venv/bin/kettle projects           # shows each project's id
.venv/bin/kettle queue <project>    # replace <project> with that id
.venv/bin/kettle chat <project>     # talk with the agent
```

---

To clean up:

1. Save your edits, wait for the agent to finish all its work, then wait a few seconds for the last chat messages to save.
2. Select **Settings** (the gear icon), then **Projects**, find the practice project, and check that its folder path is the practice folder.
3. Select **✕** beside it, then **remove?** within four seconds. This only takes the project off Kettle's list. The folder and its `.kettle/` records stay on disk.
4. Close the browser tab.
5. If you started the server for this tutorial and nothing else is using it, press Ctrl-C in its terminal.

---

## You finished when…

- [ ] `doctor` reported a usable install
- [ ] The web sitting loaded in your browser
- [ ] You registered the folder and approved a Desk proposal
- [ ] You approved at least one entry
- [ ] You found **Finish batch** (pressed or not) and can say how it differs from **Approve**

**Next:** [how-to: stranger-path QA](../how-to/stranger-path-qa.md) for a full checklist; [how-to: check release readiness](../how-to/check-release-readiness.md) if you are contributing; [explanation: architecture](../explanation/architecture.md) if you want the family map.
