
### 📁 COMPLETE PROJECT STRUCTURE  
 
Vectra/  
│  
├── .vscode/  
│   ├── c\_cpp\_properties.json  
│   ├── settings.json  
│   └── tasks.json  
│  
├── headers/  
│   │  
│   ├── buttons/  
│   │   ├── buttons.h  
│   │   ├── chooseColour.h  
│   │   ├── clear.h  
│   │   ├── draw.h  
│   │   ├── linewidth.h  
│   │   ├── redo.h  
│   │   └── undo.h  
│   │  
│   ├── canvas/  
│   │   ├── canva.h  
│   │   ├── shapeStructure.h  
│   │   └── shapes.h  
│   │  
│   ├── CSS/  
│   │   ├── load.h  
│   │   └── styles.css  
│   │  
│   ├── headings/  
│   │   └── titlebar.h  
│   │  
│   ├── main/  
│   │   ├── window.h  
│   │   └── userManual.h  
│   │  
│   ├── sidebar/  
│   │   ├── entryBox.h  
│   │   ├── figureSelect.h  
│   │   └── sidebar.h  
│   │  
│   └── globals.h  
│  
├── icons/  
│   └── logo.png  
│  
├── screenshots/  
│   └── (application screenshots)  
│  
├── README.md  
├── logo.ico  
├── main.c  
├── main.exe  
├── resources.rc  
└── resources.o

---

### 🧠 BIG-PICTURE ARCHITECTURE  
Before diving into files, understand this:  
This project is divided into 6 logical layers

1. Development tools (VS Code)  
2. Application entry point  
3. UI layout  
4. Canvas & drawing engine  
5. Controls (buttons & sidebar)  
6. Styling & resources

Each folder maps to one responsibility.  
This is excellent modular design in C.

---

| **Layer** | **Purpose** |
| :---- | :---- |
| .vscode | Build & dev support |
| main.c | Entry point |
| headers/ | Modular logic |
| canvas | Drawing engine |
| buttons | User actions |
| sidebar | Inputs |
| CSS | Styling |
| resources | Branding |

---

### 1️⃣ .vscode/ — DEVELOPMENT & BUILD CONFIGURATION  

Not part of the running application  
Purpose - Provides a controlled development environment in VS Code

**📄 c\_cpp\_properties.json**  

What it contains
* Compiler path  
* Include directories  
* GTK header locations

What it adds  
Enables:
* IntelliSense  
* Error highlighting  
* Autocomplete for GTK & project headers

Without this file, coding would be painful.

**📄 tasks.json**

What it contains
* Build commands  
* GCC compilation flags  
* GTK linking instructions

What it adds  
✔ One-click Build & Run

Ensures:
* All .h files are linked  
* GTK libraries are properly included

**📄 settings.json**

What it contains
* Editor preferences  
* Warning levels  
* Formatting rules

What it adds  
✔ Consistent coding style  
✔ Fewer syntax mistakes  

---

### 2️⃣ headers/ — CORE APPLICATION LOGIC  
🧠 This is the backbone of the entire project  
All functionality is broken into small, focused modules.


### 2️⃣A️. headers/buttons/ — TOOLBAR FUNCTIONALITY  
Handles user actions via buttons

**📄 buttons.h**

Responsibility
* Declares all button widgets  
* Connects signals to callbacks

Adds to project  
✔ Central button controller  
✔ Keeps main.c clean

**📄 chooseColour.h**  

Responsibility
* Opens GTK color chooser  
* Stores selected color globally

Adds to project  
✔ Color customization  
✔ Dynamic drawing colors

**📄 linewidth.h**  

Responsibility
* Adjusts line thickness  
* Updates global line width variable

Adds to project  
✔ Stroke customization  
✔ Precision drawing

**📄 draw.h**  

Responsibility
* Enables drawing mode  
* Handles mouse press / drag / release

Adds to project  
✔ Core drawing interaction  
✔ Links canvas with user input

**📄 undo.h**  

Responsibility
* Pops last drawn shape from history

Adds to project  
✔ Undo functionality  
✔ Non-destructive editing

**📄 redo.h**  

Responsibility
* Restores last undone shape

Adds to project  
✔ Redo functionality  
✔ Workflow efficiency

**📄 clear.h**  

Responsibility
* Clears all shapes  
* Resets canvas state

Adds to project  
✔ Clean reset functionality

---

### 2️⃣B️. headers/canvas/ — DRAWING ENGINE  
Most important folder logically

**📄 shapeStructure.h**  

Responsibility  
Defines how shapes are stored

Example:  
typedef struct {  
    int shapeType;  
    double x1, y1, x2, y2;  
    GdkRGBA color;  
    int lineWidth;  
} Shape;

Adds to project  
✔ Unified shape representation  
✔ Enables undo/redo  
✔ Enables redraw on expose events

**📄 shapes.h**  

Responsibility
* Drawing functions per shape  
* Uses Cairo / GTK drawing APIs

Adds to project  
✔ Shape rendering logic  
✔ Separation of data & drawing

**📄 canva.h**  

Responsibility
* Creates GTK drawing area  
* Handles redraw events  
* Converts mouse coords to canvas coords

Adds to project  
✔ Real-time rendering  
✔ Central drawing surface

---

### 2️⃣C️. headers/CSS/ — UI STYLING

**📄 styles.css**  

Responsibility
* GTK CSS rules  
* Colors, padding, fonts

Adds to project  
✔ Modern UI  
✔ Visual clarity  
✔ Better UX

**📄 load.h**  

Responsibility
* Loads CSS at startup

Adds to project  
✔ Applies styles automatically  
✔ Keeps styling separate from logic  

---

### 2️⃣D️. headers/headings/

**📄 titlebar.h**  

Responsibility
* Custom title bar  
* App name, icon

Adds to project  
✔ Professional appearance  
✔ Branding

---

### 2️⃣E️. headers/main/ — WINDOW & HELP

**📄 window.h**  

Responsibility
* Creates main GTK window  
* Packs:  
  * Canvas  
  * Sidebar  
  * Toolbar

Adds to project  
✔ Central layout manager  
✔ Entry point after main.c

**📄 userManual.h**  

Responsibility
* Displays instructions dialog

Adds to project  
✔ User guidance  
✔ Self-documenting app  

---

### 2️⃣F️. headers/sidebar/ — INPUT & SELECTION

**📄 sidebar.h**  

Responsibility
* Sidebar container  
* Layout management

Adds to project  
✔ Structured UI  
✔ Clear separation of controls

**📄 figureSelect.h**  

Responsibility
* Shape selection dropdown / buttons

Adds to project  
✔ Multiple shape support  
✔ Extensibility

**📄 entryBox.h**  

Responsibility
* Numeric inputs  
* Coordinates / dimensions

Adds to project  
✔ Precision drawing  
✔ Manual control

---

### 2️⃣G️. globals.h — SHARED STATE  

Responsibility
* Stores:  
  * Current shape  
  * Color  
  * Line width  
  * Shape lists

Adds to project  
✔ Shared communication  
✔ Keeps modules independent yet connected

---

### 3️⃣ main.c — APPLICATION ENTRY POINT

The project is modular:
* UI logic → in headers  
* Canvas logic → in headers  
* Buttons → in headers  
* CSS → in headers

So main.c does NOT contain heavy logic.  
Instead, it acts as:  The Orchestrator / Conductor  
It:
* Initializes GTK  
* Loads CSS  
* Creates the main window  
* Hands control to GTK’s event loop

Adds to project  
✔ Program execution  
✔ Application lifecycle

---

### 4️⃣ RESOURCES & ASSETS  

Resources & assets are non-code files that improve:
* Branding  
* UI appearance  
* Windows integration
They do not contain C logic, but they are essential for a polished desktop application.

**📁 icons/**  
**📄 logo.png**
✔ Used in UI and README

What this file is
* A PNG image asset  
* Used inside the application UI  
* Also used in documentation (README, screenshots)

Where it is used

1. GTK UI
   * Shown in title bar  
   * Used in header / about dialog

2. README.md
   * Visual branding for GitHub

What it adds to the project  
✔ Visual identity  
✔ Professional look  
✔ User recognition  

Without this:
* App looks generic  
* No branding

**📄 logo.ico**  
✔ Windows executable icon

What this file is
* Windows icon file
* .ico format supports:  
  * Multiple resolutions  
  * Taskbar icon  
  * File explorer icon

Where it is used
* Windows .exe file  
* Taskbar  
* Start menu  
* File explorer

⚠️ GTK cannot directly use .ico  
 → This file is used by Windows, not GTK

**📄 resources.rc**  
✔ Windows resource script

What this file is
* Windows Resource Script  
* Written in a special .rc format  
* Used only on Windows

This file tells Windows: “Attach these resources to my executable.”

What resources.rc adds to the project  
✔ Assigns icon to .exe  
✔ Makes app recognizable in taskbar  
✔ Professional Windows behavior  

Without this:
* .exe shows default Windows icon  
* Looks unfinished

**📄 resources.o**  
✔ Compiled resource file

What this file is
* Compiled binary resource file  
* Generated from resources.rc

You do not write this manually.  

How it is created  
windres resources.rc resources.o
* windres \= Windows resource compiler  
* Converts .rc → .o (object file)

Why this file exists  
C compilers cannot directly link .rc files.  
So: resources.rc → resources.o → linked into main.exe  

Where it is used  
In your build command (from tasks.json):  
gcc main.c resources.o \-o main.exe  
This step:  Embeds icon into executable

---

### 5️⃣ OUTPUT FILES

**📄 main.exe**  
✔ Final Windows application

---

**6️⃣ README.md**  
Responsibility

* Project documentation  
* Build instructions  
* Features

---

