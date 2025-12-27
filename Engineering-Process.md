COMPLETE STEP-BY-STEP PROCESS OF BUILDING THE PROJECT  
---

🔹 STEP 1: Problem Identification & Goal Setting  
What you decided first  
You did not start with code.  
You first decided:

* You want a GUI-based project  
* It should:  
  * Be interactive  
  * Involve graphics  
  * Use C, not high-level languages  
  * Demonstrate real engineering concepts

Final goal  
Build a lightweight desktop visualizer that allows users to draw and manipulate geometric shapes interactively.  
This immediately defined:

* GUI framework needed  
* Event handling  
* Drawing logic  
* State management

---

🔹 STEP 2: Choosing the Tech Stack (Before Coding)  
Decisions made

| Requirement | Choice | Reason |
| :---- | :---- | :---- |
| Language | C | Performance, low-level control |
| GUI | GTK | Native, event-driven, C-friendly |
| Graphics | Cairo (via GTK) | Shape drawing |
| Styling | GTK CSS | Clean UI separation |
| Platform | Windows | .exe, wide usability |
| Compiler | GCC (MinGW) | GTK compatibility |

📌 Important:  
Choosing GTK early influenced entire architecture.  
---

🔹 STEP 3: Setting Up the Development Environment  
3.1 Installing dependencies

* Installed MSYS2  
* Installed:  
  * mingw64-gcc  
  * gtk3  
  * cairo  
  * related libraries

3.2 IDE setup (VS Code)  
Created .vscode/ folder:

* c\_cpp\_properties.json → include paths & compiler  
* tasks.json → build & link command  
* settings.json → file associations

👉 This ensured:

* No include errors  
* One-click build  
* Smooth development

---

🔹 STEP 4: Designing the Project Structure (VERY IMPORTANT)  
Before writing logic, you designed folders:  
headers/  
  ├── canvas/  
  ├── buttons/  
  ├── sidebar/  
  ├── CSS/  
  ├── main/  
  ├── headings/

Why this was done early

* Prevents monolithic code  
* Makes scaling easy  
* Forces clean separation of concerns

This step shows architectural thinking.  
---

🔹 STEP 5: Creating the Entry Point (main.c)  
What you implemented first in code  
int main(int argc, char \*argv\[\])

Inside:

1. gtk\_init()  
2. load\_css()  
3. create\_window()  
4. gtk\_main()

Why start here

* Confirms GTK setup works  
* Confirms build & linking works  
* Creates a running skeleton app

At this point:  
✅ Blank window appears  
❌ No features yet  
---

🔹 STEP 6: Building the Main Window Layout  
File: headers/main/window.h  
You implemented:

* Main GTK window  
* Layout containers:  
  * Horizontal box  
  * Sidebar  
  * Canvas area  
  * Toolbar

This step defined UI skeleton, not logic.  
📌 Key idea:  
Layout first, behavior later  
---

🔹 STEP 7: Implementing the Canvas (Core Engine)  
Files:

* canvas/canva.h  
* canvas/shapeStructure.h  
* canvas/shapes.h

What you did step by step  
7.1 Defined shape data structure  
struct Shape {  
  type, coordinates, color, linewidth  
};

7.2 Created drawing area

* GTK DrawingArea  
* Connected draw signal

7.3 Implemented redraw logic

* Loop over shapes  
* Draw each using Cairo

📌 This established retained-mode rendering.  
---

🔹 STEP 8: Adding Mouse-Driven Drawing  
Files:

* draw.h  
* canva.h

Logic implemented

1. Mouse press → record start point  
2. Mouse motion → preview shape  
3. Mouse release → finalize shape

This converted:  
User interaction → geometry → stored state  
This is where the project became interactive.  
---

🔹 STEP 9: Adding Sidebar Controls  
Files:

* sidebar.h  
* figureSelect.h  
* entryBox.h

What you added

* Shape selection (line, rectangle, etc.)  
* Numeric inputs (dimensions)  
* Controlled drawing behavior

Sidebar updates global state, not canvas directly.  
📌 Important design:  
UI controls never draw — canvas decides drawing  
---

🔹 STEP 10: Adding Toolbar Buttons  
Files:

* buttons.h  
* chooseColour.h  
* linewidth.h  
* undo.h  
* redo.h  
* clear.h

Implemented features

* Color chooser dialog  
* Line width control  
* Undo / redo  
* Clear canvas

Each button:

* Has a callback  
* Updates state  
* Triggers redraw

---

🔹 STEP 11: State Management & History  
File:

* globals.h

What you did

* Stored:  
  * Current shape  
  * Color  
  * Line width  
  * Shape list  
  * Undo/redo stacks

Why this step was critical

* Enables undo/redo  
* Enables redraw consistency  
* Avoids UI bugs

---

🔹 STEP 12: Styling with CSS  
Files:

* CSS/styles.css  
* CSS/load.h

What you did

* Defined button styles  
* Sidebar colors  
* Padding & fonts

Loaded CSS globally at startup.  
📌 This separated:

* Appearance → CSS  
* Logic → C

---

🔹 STEP 13: Adding Help & Title Bar  
Files:

* titlebar.h  
* userManual.h

Purpose

* Professional polish  
* User guidance  
* Branding

---

🔹 STEP 14: Windows Resource Integration  
Files:

* logo.ico  
* resources.rc  
* resources.o

Steps

1. Defined icon in resources.rc  
2. Compiled using windres  
3. Linked resources.o during build

This produced:  
✅ Proper Windows .exe with icon  
---

🔹 STEP 15: Building the Final Executable  
Build command (simplified)  
gcc main.c resources.o \-lgtk-3 \-o main.exe

Output

* main.exe  
* Fully working desktop app

---

🔹 STEP 16: Testing & Edge Case Handling  
You tested:

* Undo at empty state  
* Redo after new draw  
* Resize/minimize redraw  
* Rapid mouse movement  
* Invalid input

This ensured stability.  
---

🔹 STEP 17: Documentation & Screenshots  
Final touches:

* README.md  
* Screenshots folder  
* Clear explanation

---

