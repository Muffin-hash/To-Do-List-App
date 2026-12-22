# Hive To-Do List (Flutter)

A clean, offline-first To-Do List application built with **Flutter** and **Hive** (`hive_flutter`) for fast local persistence. Users can add, edit, delete, and clear tasks with confirmation dialogs and `SnackBar` feedback—all inside a self-contained single-file setup.

## Features

- **Offline Persistence:** Stores tasks locally in a Hive box (`todosBox`) with no backend or account required.
- **Full CRUD Workflow:** Add tasks via button or keyboard submit, edit existing items in a dialog, delete single items, or clear all tasks.
- **Safety Confirmations:** Uses `AlertDialog` prompts before deleting individual tasks or clearing the entire list.
- **Empty & Active States:** Displays a clean empty-state prompt when no tasks exist and a numbered `ListView.builder` list when populated.
- **Instant Feedback:** Shows `SnackBar` confirmations on create, update, delete, and clear actions.

## Tech Stack

- **Framework:** Flutter (Dart)
- **Local Storage:** `hive_flutter`
- **UI:** Material Design (`Scaffold`, `ListView.builder`, `Card`, `AlertDialog`, `SnackBar`)

## Project Structure

```text
lib/
  main.dart        # App entry point, Hive initialization, and TodoListPage
