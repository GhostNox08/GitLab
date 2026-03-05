> [Learning](../README.md)>[IDE](./README.md)>Using Markdown and PlantUML in VSCode


# ![logo](../logo/codeLogo.png) Using Markdown and PlantUML in VSCode 


This tutorial explains how to set up VSCode for using Markdown and PlantUML to create diagrams in documents.

## Prerequisites

You must have Visual Studio Code IDE installed in your development box.

> **NOTE:** The Visual Studio Code is already installed in the workstations of the MackLEAPS facilities.


- [Install Visual Studio Code in a Debian box.](./InstallVSCode-Debian.md)
- [Install Visual Studio Code in a Windows box.](./InstallVSCodeInWindows.md)



---

## 1. Installing Extensions in VSCode

1. Open **VSCode** (type `code` on terminal).
2. Go to the **Extensions** section (blocks icon or shortcut `Ctrl + Shift + X`).
3. Install the following extensions:
   - **Markdown Preview Enhanced**: Allows advanced viewing and exporting of Markdown files.

   ![markdown extension](images/vscode-extensions-markdown-img01.png)

## 2. Download plantuml jar file

1. Download the [plantuml.jar file](https://github.com/plantuml/plantuml/releases/download/v1.2026.0/plantuml-1.2026.0.jar)
2. Save it on <user home dir>/apps

## 3. Configure MPE extension

1. Open the settings form from the Markdown Preview Enhanced extension a search for "Markdown-preview-enhanced: Plantuml Jar Path". We must inform the path to the plantuml.jar file. e.g. */home/<username>/apps/plantuml-1.2026.0.jar*

---

Create a file for test, name it **test.md** with the following content:

```bash
# Markdown and PlantUML Test File

This is a markdown rendering test.

## UML Diagram

```plantuml
@startuml
 class Student
 class Professor

 Professor -- Student: teaches >
@enduml
```


**"Attention: Use three backticks (```) before the `plantuml` block and after `@enduml`."**

4. To view the diagram:
   - Click the **Preview** icon of the **Markdown Preview Enhanced** extension.
   - A new window will open displaying the document content, including the UML diagram.

![Markdown preview](images/vscode-extensions-markdown-img02.png)

5. To export the document:
   - In the preview window, you can export the content to a static **HTML** page or a **PDF** file.

