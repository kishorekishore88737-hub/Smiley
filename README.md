# Ex07 Smiley Drawing using HTML5 Canvas
## Date:4/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
index.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canvas Studio - Drawing App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="brand">
            <span class="logo">✏️</span>
            <div>
                <h1>Canvas Studio</h1>
                <p>Bring your imagination to life</p>
            </div>
        </div>
        <span class="status">● Ready to draw</span>
    </header>

    <main class="container">

        <section class="toolbar">

            <div class="tool-section">
                <h3>Drawing Tools</h3>
                <div class="tools">
                    <button class="tool active" data-tool="freehand">
                        ✍️ <span>Pen</span>
                    </button>
                    <button class="tool" data-tool="line">
                        ╱ <span>Line</span>
                    </button>
                    <button class="tool" data-tool="rectangle">
                        ▭ <span>Rectangle</span>
                    </button>
                    <button class="tool" data-tool="circle">
                        ◯ <span>Circle</span>
                    </button>
                    <button class="tool" data-tool="eraser">
                        🧽 <span>Eraser</span>
                    </button>
                </div>
            </div>

            <div class="tool-section">
                <h3>Drawing Color</h3>
                <div class="color-row">
                    <input type="color" id="colorPicker" value="#6750e8">
                    <span id="colorValue">#6750E8</span>
                </div>
                <div class="presets">
                    <button data-color="#6750e8" style="background:#6750e8"></button>
                    <button data-color="#ff5252" style="background:#ff5252"></button>
                    <button data-color="#2196f3" style="background:#2196f3"></button>
                    <button data-color="#00a86b" style="background:#00a86b"></button>
                    <button data-color="#ff9800" style="background:#ff9800"></button>
                    <button data-color="#111111" style="background:#111111"></button>
                </div>
            </div>

            <div class="tool-section">
                <h3>Brush Size</h3>
                <div class="size-row">
                    <input type="range" id="brushSize"
                           min="1" max="30" value="5">
                    <span id="sizeValue">5 px</span>
                </div>
            </div>

            <div class="tool-section actions">
                <h3>Canvas Actions</h3>
                <button id="undoBtn" class="action-btn">↶ Undo</button>
                <button id="clearBtn" class="action-btn danger">
                    🗑 Clear Canvas
                </button>
                <button id="downloadBtn" class="action-btn primary">
                    ⬇ Download PNG
                </button>
            </div>

        </section>

        <section class="workspace">
            <div class="canvas-heading">
                <div>
                    <h2>Drawing Workspace</h2>
                    <p>Start creating something amazing!</p>
                </div>
                <span class="canvas-label">800 × 500 Canvas</span>
            </div>

            <div class="canvas-container">
                <canvas id="drawingCanvas"></canvas>
            </div>

            <p class="hint">
                💡 Select a tool, choose your color and start drawing.
            </p>
        </section>

    </main>

    <footer>
        <p> using HTML, CSS & JavaScript</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>

script.js

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f5fb;
    color: #25243a;
    min-height: 100vh;
}

.header {
    background: #ffffff;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo {
    font-size: 35px;
}

.brand h1 {
    font-size: 23px;
    color: #6750e8;
}

.brand p {
    color: #888;
    font-size: 12px;
    margin-top: 4px;
}

.status {
    color: #16a36a;
    font-size: 13px;
}

.container {
    max-width: 1250px;
    margin: 35px auto;
    padding: 0 20px;
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 25px;
}

.toolbar, .workspace {
    background: white;
    padding: 22px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.04);
}

.tool-section {
    margin-bottom: 27px;
}

.tool-section h3 {
    font-size: 14px;
    margin-bottom: 15px;
}

.tools {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 9px;
}

.tool {
    background: #f5f4fc;
    border: 1px solid #eceaf7;
    border-radius: 9px;
    padding: 12px 5px;
    cursor: pointer;
    color: #555;
    font-size: 17px;
    transition: 0.2s;
}

.tool span {
    display: block;
    font-size: 11px;
    margin-top: 6px;
}

.tool:hover, .tool.active {
    background: #6750e8;
    color: white;
    border-color: #6750e8;
}

.color-row, .size-row {
    display: flex;
    align-items: center;
    gap: 12px;
}

#colorPicker {
    width: 45px;
    height: 38px;
    border: none;
    background: none;
    cursor: pointer;
}

#colorValue, #sizeValue {
    font-size: 12px;
    color: #777;
}

.presets {
    display: flex;
    gap: 10px;
    margin-top: 14px;
}

.presets button {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid white;
    outline: 1px solid #ddd;
    cursor: pointer;
}

.presets button:hover {
    transform: scale(1.15);
}

#brushSize {
    width: 100%;
    accent-color: #6750e8;
    cursor: pointer;
}

.action-btn {
    display: block;
    width: 100%;
    padding: 11px;
    margin-bottom: 10px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    background: #f1f0f9;
    color: #555;
}

.action-btn:hover {
    opacity: 0.85;
}

.danger {
    background: #fff0f0;
    color: #e54848;
}

.primary {
    background: #6750e8;
    color: white;
}

.workspace {
    min-width: 0;
}

.canvas-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.canvas-heading h2 {
    font-size: 20px;
}

.canvas-heading p {
    font-size: 12px;
    color: #999;
    margin-top: 6px;
}

.canvas-label {
    background: #f2f0ff;
    color: #6750e8;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 11px;
}

.canvas-container {
    width: 100%;
    border: 2px dashed #d8d4ef;
    border-radius: 10px;
    overflow: hidden;
    background: white;
}

canvas {
    display: block;
    width: 100%;
    height: 500px;
    cursor: crosshair;
    touch-action: none;
}

.hint {
    text-align: center;
    color: #999;
    font-size: 12px;
    margin-top: 17px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #999;
    font-size: 12px;
}

@media (max-width: 800px) {
    .container {
        grid-template-columns: 1fr;
    }

    .toolbar {
        order: 2;
    }

    .workspace {
        order: 1;
    }
}

@media (max-width: 500px) {
    .header {
        padding: 15px;
    }

    .status {
        display: none;
    }

    .canvas-heading {
        align-items: flex-start;
        gap: 10px;
    }

    canvas {
        height: 350px;
    }
}

style.css

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f4f5fb;
    color: #25243a;
    min-height: 100vh;
}

.header {
    background: #ffffff;
    padding: 20px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0 2px 12px rgba(0,0,0,0.05);
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo {
    font-size: 35px;
}

.brand h1 {
    font-size: 23px;
    color: #6750e8;
}

.brand p {
    color: #888;
    font-size: 12px;
    margin-top: 4px;
}

.status {
    color: #16a36a;
    font-size: 13px;
}

.container {
    max-width: 1250px;
    margin: 35px auto;
    padding: 0 20px;
    display: grid;
    grid-template-columns: 250px 1fr;
    gap: 25px;
}

.toolbar, .workspace {
    background: white;
    padding: 22px;
    border-radius: 15px;
    box-shadow: 0 5px 25px rgba(0,0,0,0.04);
}

.tool-section {
    margin-bottom: 27px;
}

.tool-section h3 {
    font-size: 14px;
    margin-bottom: 15px;
}

.tools {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 9px;
}

.tool {
    background: #f5f4fc;
    border: 1px solid #eceaf7;
    border-radius: 9px;
    padding: 12px 5px;
    cursor: pointer;
    color: #555;
    font-size: 17px;
    transition: 0.2s;
}

.tool span {
    display: block;
    font-size: 11px;
    margin-top: 6px;
}

.tool:hover, .tool.active {
    background: #6750e8;
    color: white;
    border-color: #6750e8;
}

.color-row, .size-row {
    display: flex;
    align-items: center;
    gap: 12px;
}

#colorPicker {
    width: 45px;
    height: 38px;
    border: none;
    background: none;
    cursor: pointer;
}

#colorValue, #sizeValue {
    font-size: 12px;
    color: #777;
}

.presets {
    display: flex;
    gap: 10px;
    margin-top: 14px;
}

.presets button {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    border: 2px solid white;
    outline: 1px solid #ddd;
    cursor: pointer;
}

.presets button:hover {
    transform: scale(1.15);
}

#brushSize {
    width: 100%;
    accent-color: #6750e8;
    cursor: pointer;
}

.action-btn {
    display: block;
    width: 100%;
    padding: 11px;
    margin-bottom: 10px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    background: #f1f0f9;
    color: #555;
}

.action-btn:hover {
    opacity: 0.85;
}

.danger {
    background: #fff0f0;
    color: #e54848;
}

.primary {
    background: #6750e8;
    color: white;
}

.workspace {
    min-width: 0;
}

.canvas-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
}

.canvas-heading h2 {
    font-size: 20px;
}

.canvas-heading p {
    font-size: 12px;
    color: #999;
    margin-top: 6px;
}

.canvas-label {
    background: #f2f0ff;
    color: #6750e8;
    padding: 8px 12px;
    border-radius: 20px;
    font-size: 11px;
}

.canvas-container {
    width: 100%;
    border: 2px dashed #d8d4ef;
    border-radius: 10px;
    overflow: hidden;
    background: white;
}

canvas {
    display: block;
    width: 100%;
    height: 500px;
    cursor: crosshair;
    touch-action: none;
}

.hint {
    text-align: center;
    color: #999;
    font-size: 12px;
    margin-top: 17px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #999;
    font-size: 12px;
}

@media (max-width: 800px) {
    .container {
        grid-template-columns: 1fr;
    }

    .toolbar {
        order: 2;
    }

    .workspace {
        order: 1;
    }
}

@media (max-width: 500px) {
    .header {
        padding: 15px;
    }

    .status {
        display: none;
    }

    .canvas-heading {
        align-items: flex-start;
        gap: 10px;
    }

    canvas {
        height: 350px;
    }
}

```
## OUTPUT

<img width="1517" height="872" alt="Screenshot 2026-12-04 104801" src="https://github.com/user-attachments/assets/fe0c424c-1b09-446b-85e0-8f84d43176a6" />


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
