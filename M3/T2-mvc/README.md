[All modules](../../README.md)  /  [M3](../README.md)  /  [Plain text](STEPS.txt)  /  [PDF pages](REFER_PDF.txt)

# M3 T2 · Build an MVC Hello World app

**Curriculum 2** · Native Development

Show a Hello World button. One click should change its text to Clicked!

[Open the numbered files](code/) · [Jump to the file list](#code-and-inputs)

## How the question may be asked

- Create an SAPUI5 MVC Hello World application.
- Place a button in an XML view and change its text on press using a controller.

## Build the application shell

1. In **Curriculum 2 → SAP HANA Editor → Content**, right-click **gbi-student-XXX → New → Package**. Use **MVCHelloWorld** or a fresh assigned practice name.
2. Right-click MVCHelloWorld → **Create Application → Empty application (with XSAccess and XSApp)**. Keep the generated .xsapp and .xsaccess files.
3. Keep **index.html** directly inside MVCHelloWorld. Right-click MVCHelloWorld → **New → Package**. Name the new package **content** in lowercase.
4. Right-click content → **New → File** twice. Create **Main.view.xml** and **Main.controller.js** with a capital M.

## Fill three files

1. File 01 goes into index.html. It loads SAPUI5, registers content and places the view at uiArea. Use the complete file in a fresh app. If you use **Insert Snippet → Empty UI5 frame**, keep just one bootstrap, use sap.m and retain your server’s working core script path.
2. File 02 goes into content/Main.view.xml. The view declares the button. The press property names the event handler.
3. File 03 goes into content/Main.controller.js. The controller gets the button that fired the event and calls setText on it.
4. Save each file. Click **index.html** and then the green **Run** button. Press **Hello World** once. Refresh to reset the page.

## If something fails

| Symptom | Check |
|---|---|
| Blank page | Compare the script src to the generated frame and match uiArea to placeAt. |
| View fails to load | Use content.Main, the lowercase content package and exact Main filenames. |
| Button does nothing | Match the XML press value to changeText in the controller. |
| Dashboard opens | Run the index in your MVCHelloWorld app. |

## Code and inputs

Copy the contents of each file into the indicated place. Replace **XXX** with your assigned suffix. The .txt ending is for reading on GitHub.

| Open a file | Where it goes |
|---|---|
| [01-index.html.txt](code/01-index.html.txt) | Editor → index.html |
| [02-Main.view.xml.txt](code/02-Main.view.xml.txt) | Editor → content/Main.view.xml |
| [03-Main.controller.js.txt](code/03-Main.controller.js.txt) | Editor → content/Main.controller.js |

## Check your result

**Show the examiner**

Show the button before and after the click. Point out the view, its controllerName and the matching JavaScript method.

**If it goes wrong**

Run the application from SAP. Opening the HTML file directly from a laptop cannot resolve the lab’s SAPUI5 library path.

**How to explain it**

The view presents controls and the controller handles events. A model supplies data when needed. This button example needs no separate model.

## Follow the source pages

- [MVC exercise · 1–9](../../References/C2/10_Native_Development_Chapter_03_SAPUI5_Exercise_%232_en.pdf) — Create scaffold pp. 1–3, XML pp. 3–4, controller pp. 5–6, index p. 7, run pp. 8–9.

---

Next in syllabus order → [M3 T3 · Build customer and product dimensions and a sales cube](../../M3/T3-calculation-views/)
