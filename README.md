# kidictation-
this is a compleate login app
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🎨 Ultimate Text & Document Reader for Kids</title>
    <!-- Include PDF and Word Processing Libraries -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
    
    <style>
        body {
            font-family: 'Comic Sans MS', 'Arial', sans-serif;
            background-color: #f0f8ff;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .container {
            max-width: 750px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        .header {
            background-color: #FF6B9D;
            color: white;
            padding: 20px;
            text-align: center;
        }
        .header h1 { margin: 0; font-size: 28px; }
        .header p { margin: 5px 0 0; font-size: 14px; }
        
        .main-content { padding: 25px; text-align: left; }
        
        /* Input Mode Switcher Styling */
        .mode-switcher {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }
        .mode-btn {
            flex: 1;
            font-size: 15px;
            padding: 10px;
            background-color: #e0e0e0;
            color: #555;
            border-radius: 10px;
            border: 2px solid #ccc;
        }
        .mode-btn.active {
            color: white;
            font-weight: bold;
        }
        #textModeBtn.active { background-color: #2E7D32; border-color: #1B5E20; }
        #fileModeBtn.active { background-color: #0288D1; border-color: #01579B; }

        .section-box {
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 20px;
            display: none; /* Hidden by default, toggled by JS */
        }
        .section-box.active { display: block; }
        
        .text-input-theme { background-color: #E8F5E9; border: 2px solid #A5D6A7; }
        .text-input-theme h2 { color: #2E7D32; margin-top: 0; font-size: 18px; }
        
        .file-input-theme { background-color: #E1F5FE; border: 2px solid #81D4FA; text-align: center; }
        .file-input-theme h2 { color: #0288D1; margin-top: 0; font-size: 18px; text-align: left; }
        
        textarea {
            width: 100%;
            height: 90px;
            font-size: 16px;
            padding: 10px;
            border-radius: 8px;
            border: 2px solid #2E7D32;
            box-sizing: border-box;
            resize: vertical;
            font-family: Arial, sans-serif;
        }

        /* File Drop Box */
        .file-drop-zone {
            border: 3px dashed #0288D1;
            padding: 25px;
            border-radius: 10px;
            background-color: #ffffff;
            cursor: pointer;
            transition: background-color 0.2s;
        }
        .file-drop-zone:hover { background-color: #f1faff; }
        .file-drop-zone p { margin: 5px 0; font-size: 16px; color: #333; font-weight: bold; }
        #fileInput { display: none; }
        #fileNameDisplay { color: #0288D1; font-weight: bold; margin-top: 10px; font-size: 14px; }
        
        /* Shared Control Panels */
        .control-section { background-color: #FFF9C4; border: 2px solid #FFF59D; display: block; }
        .control-section h2 { color: #F57F17; margin-top: 0; font-size: 18px; }
        
        .display-section {
            background-color: #E1BEE7;
            border: 2px solid #CE93D8;
            text-align: center;
            display: block;
        }
        .display-section h2 { color: #6A1B9A; margin-top: 0; font-size: 18px; text-align: left; }

        .btn-row { display: flex; gap: 10px; margin-bottom: 15px; flex-wrap: wrap; }
        button {
            font-size: 16px;
            font-weight: bold;
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            color: white;
            transition: transform 0.1s;
        }
        button:active { transform: scale(0.98); }
        #playBtn { background-color: #4CAF50; }
        #audioBtn { background-color: #2196F3; }
        #resetBtn { background-color: #FF6B6B; }
        
        .slider-box {
            font-weight: bold;
            color: #F57F17;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        input[type="range"] { flex-grow: 1; accent-color: #F57F17; }
        
        .progress-container {
            background-color: #ddd;
            border-radius: 10px;
            height: 20px;
            width: 100%;
            overflow: hidden;
            position: relative;
            margin-top: 5px;
        }
        .progress-bar {
            background-color: #F57F17;
            height: 100%;
            width: 0%;
            transition: width 0.2s;
        }
        .progress-text {
            position: absolute;
            width: 100%;
            text-align: center;
            top: 0;
            left: 0;
            font-size: 12px;
            line-height: 20px;
            color: black;
            font-weight: bold;
        }

        #displayArea {
            height: 180px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 56px;
            font-weight: bold;
            color: #6A1B9A;
            word-break: break-word;
            padding: 10px;
        }
        .status-msg {
            text-align: center;
            color: #FF6B9D;
            font-style: italic;
            font-weight: bold;
            margin-top: 10px;
        }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h1>📚 Ultimate Reader for Kids 📚</h1>
        <p>Type your own words OR upload a full document book! 🌈</p>
    </div>
    
    <div class="main-content">
        <!-- Choose Mode Buttons -->
        <div class="mode-switcher">
            <button id="textModeBtn" class="mode-btn active" onclick="switchMode('text')">✏️ Type Text Mode</button>
            <button id="fileModeBtn" class="mode-btn" onclick="switchMode('file')">📁 Upload Document Mode</button>
        </div>

        <!-- Mode A: Text Input Section -->
        <div id="textSection" class="section-box text-input-theme active">
            <h2>✏️ Enter Your Text Here</h2>
            <textarea id="textInput">Apple 🍎 Ball 🎾 Cat 🐱 Dog 🐶 Elephant 🐘</textarea>
        </div>
        
        <!-- Mode B: Document Upload Section -->
        <div id="fileSection" class="section-box file-input-theme">
            <h2>📁 Upload Your Book / Homework</h2>
            <div class="file-drop-zone" onclick="document.getElementById('fileInput').click()">
                <p>📄 Click to pick a document file</p>
                <p style="font-size: 13px; color: #666;">Supports: PDF (.pdf) or Word (.docx)</p>
                <div id="fileNameDisplay">No file selected yet</div>
            </div>
            <input type="file" id="fileInput" accept=".pdf,.docx" onchange="handleFileSelect(this)">
        </div>
        
        <!-- Shared Controls Section -->
        <div class="section-box control-section">
            <h2>🎮 Controls</h2>
            <div class="btn-row">
                <button id="playBtn" onclick="togglePlay()">▶ PLAY</button>
                <button id="audioBtn" onclick="toggleAudio()">🔊 AUDIO: ON</button>
                <button id="resetBtn" onclick="resetReader()">⟲ RESET</button>
            </div>
            
            <div class="slider-box">
                <span>⏱️ Gap:</span>
                <input type="range" id="gapSlider" min="1000" max="4000" value="1500" oninput="updateGapDisplay(this.value)">
                <span id="gapVal">1500ms</span>
            </div>
            
            <div>
                <strong>📊 Progress:</strong>
                <div class="progress-container">
                    <div class="progress-bar" id="progressBar"></div>
                    <div class="progress-text" id="progressText">0/0</div>
                </div>
            </div>
        </div>
        
        <!-- Display Section -->
        <div class="section-box display-section">
            <h2>🌟 Now Reading</h2>
            <div id="displayArea">Ready to read... 📖</div>
        </div>
        
        <div class="status-msg" id="statusLabel">✨ Click PLAY to start reading typed words! ✨</div>
    </div>
</div>

<script>
    // Setup PDF.js worker path
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js';

    let currentMode = "text"; // Can be 'text' or 'file'
    let fileWordsList = [];
    let words = [];
    let currentIndex = 0;
    let isPlaying = false;
    let audioEnabled = true;
    let timerId = null;
    let lastProcessedText = "";
    const synth = window.speechSynthesis;

    function updateGapDisplay(value) {
        document.getElementById("gapVal").innerText = value + "ms";
    }

    // Controls flipping between tabs
    function switchMode(mode) {
        if (isPlaying) resetReader();
        
        currentMode = mode;
        document.getElementById("textModeBtn").classList.remove("active");
        document.getElementById("fileModeBtn").classList.remove("active");
        document.getElementById("textSection").classList.remove("active");
        document.getElementById("fileSection").classList.remove("active");

        if (mode === 'text') {
            document.getElementById("textModeBtn").classList.add("active");
            document.getElementById("textSection").classList.add("active");
            document.getElementById("statusLabel").innerText = "✨ Click PLAY to start reading typed words! ✨";
        } else {
            document.getElementById("fileModeBtn").classList.add("active");
            document.getElementById("fileSection").classList.add("active");
            if (fileWordsList.length > 0) {
                document.getElementById("statusLabel").innerText = "🎉 File ready! Click PLAY to begin.";
            } else {
                document.getElementById("statusLabel").innerText = "✨ Please upload a document file to start! ✨";
            }
        }
        resetReaderStates();
    }

    // Handling Document Processing
    function handleFileSelect(input) {
        const file = input.files[0];
        if (!file) return;

        document.getElementById("fileNameDisplay").innerText = "⏳ Loading: " + file.name;
        document.getElementById("statusLabel").innerText = "⚙️ Extracting text, please wait...";
        fileWordsList = [];
        
        const fileExtension = file.name.split('.').pop().toLowerCase();

        if (fileExtension === 'pdf') {
            processPDF(file);
        } else if (fileExtension === 'docx') {
            processWord(file);
        } else {
            alert("❌ Unsupported file format. Choose a .pdf or .docx!");
            resetReader();
        }
    }

    function processPDF(file) {
        const fileReader = new FileReader();
        fileReader.onload = function() {
            const typedarray = new Uint8Array(this.result);
            pdfjsLib.getDocument(typedarray).promise.then(function(pdf) {
                let countPromises = [];
                for (let i = 1; i <= pdf.numPages; i++) {
                    countPromises.push(pdf.getPage(i).then(p => p.getTextContent().then(tc => tc.items.map(item => item.str).join(" "))));
                }
                Promise.all(countPromises).then(pageTexts => finalizeFileText(pageTexts.join(" "), file.name));
            }).catch(() => { alert("Error reading PDF."); resetReader(); });
        };
        fileReader.readAsArrayBuffer(file);
    }

    function processWord(file) {
        const fileReader = new FileReader();
        fileReader.onload = function(e) {
            mammoth.extractRawText({arrayBuffer: e.target.result})
                .then(res => finalizeFileText(res.value, file.name))
                .catch(() => { alert("Error reading Word file."); resetReader(); });
        };
        fileReader.readAsArrayBuffer(file);
    }

    function finalizeFileText(text, filename) {
        let cleanText = text.trim();
        fileWordsList = cleanText.split(/\s+/).filter(w => w.length > 0);
        
        if (fileWordsList.length === 0) {
            document.getElementById("fileNameDisplay").innerText = "⚠️ Empty File";
            document.getElementById("statusLabel").innerText = "❌ No words found in this document.";
            return;
        }

        document.getElementById("fileNameDisplay").innerText = "✅ Loaded: " + filename;
        document.getElementById("statusLabel").innerText = "🎉 File uploaded! Click PLAY to begin reading it.";
        resetReaderStates();
    }

    function toggleAudio() {
        audioEnabled = !audioEnabled;
        const audioBtn = document.getElementById("audioBtn");
        audioBtn.innerText = audioEnabled ? "🔊 AUDIO: ON" : "🔇 AUDIO: OFF";
        audioBtn.style.backgroundColor = audioEnabled ? "#2196F3" : "#999999";
        if (!audioEnabled) synth.cancel();
    }

    function togglePlay() {
        const playBtn = document.getElementById("playBtn");
        
        // Setup data sets based on which tab is open
        if (currentMode === "text") {
            const currentInput = document.getElementById("textInput").value.trim();
            if (lastProcessedText !== currentInput) {
                lastProcessedText = currentInput;
                words = currentInput.split(/\s+/).filter(w => w.length > 0);
                currentIndex = 0;
            }
        } else {
            words = fileWordsList;
        }

        if (words.length === 0) {
            if(currentMode === "text") alert("⚠️ Please type some words into the box first!");
            else alert("⚠️ Please drop or select a document file first!");
            return;
        }

        isPlaying = !isPlaying;

        if (isPlaying) {
            playBtn.innerText = "⏸ PAUSE";
            playBtn.style.backgroundColor = "#FF9800";
            document.getElementById("statusLabel").innerText = "▶️ Reading words smoothly... ▶️";
            readNextWord();
        } else {
            playBtn.innerText = "▶ PLAY";
            playBtn.style.backgroundColor = "#4CAF50";
            document.getElementById("statusLabel").innerText = "⏸️ App paused. Click PLAY to resume! ⏸️";
            clearTimeout(timerId);
            synth.cancel();
        }
    }

    function readNextWord() {
        if (!isPlaying) return;
        
        if (currentIndex >= words.length) {
            document.getElementById("displayArea").innerText = "🎉 Finished! Great Job! 🎉";
            document.getElementById("displayArea").parentElement.style.backgroundColor = "#4CAF50";
            document.getElementById("displayArea").style.color = "white";
            document.getElementById("statusLabel").innerText = "✨ Hurray! You finished reading the text! 🌟 ✨";
            
            document.getElementById("playBtn").innerText = "▶ PLAY";
            document.getElementById("playBtn").style.backgroundColor = "#4CAF50";
            isPlaying = false;
            if (currentMode === "text") lastProcessedText = ""; // Allow instant re-plays
            return;
        }

        let word = words[currentIndex];
        const displayArea = document.getElementById("displayArea");
        displayArea.innerText = word;
        displayArea.style.color = "white";
        displayArea.parentElement.style.backgroundColor = "#9C27B0";

        currentIndex++;
        updateProgress();

        // Clean out characters that confuse speech synthesizers
        let cleanWord = word.replace(/[^\x00-\x7F]/g, "").replace(/[^\w\s'-]/gi, ''); 
        
        if (audioEnabled && cleanWord.trim().length > 0) {
            synth.cancel(); 
            let utterance = new SpeechSynthesisUtterance(cleanWord);
            utterance.rate = 0.85; 
            synth.speak(utterance);
        }

        let gap = document.getElementById("gapSlider").value;
        timerId = setTimeout(readNextWord, gap);
    }

    function updateProgress() {
        const total = words.length;
        const pct = total > 0 ? (currentIndex / total) * 100 : 0;
        document.getElementById("progressBar").style.width = pct + "%";
        document.getElementById("progressText").innerText = currentIndex + "/" + total;
    }

    function resetReaderStates() {
        currentIndex = 0;
        updateProgress();
        const displayArea = document.getElementById("displayArea");
        displayArea.innerText = "Ready to read... 📖";
        displayArea.style.color = "#6A1B9A";
        displayArea.parentElement.style.backgroundColor = "#E1BEE7";
    }

    function resetReader() {
        isPlaying = false;
        clearTimeout(timerId);
        synth.cancel();
        lastProcessedText = "";
        
        if (currentMode === "file") {
            fileWordsList = [];
            document.getElementById("fileInput").value = "";
            document.getElementById("fileNameDisplay").innerText = "No file selected yet";
        }
        
        document.getElementById("playBtn").innerText = "▶ PLAY";
        document.getElementById("playBtn").style.backgroundColor = "#4CAF50";
        resetReaderStates();
        
        if (currentMode === "text") {
            document.getElementById("statusLabel").innerText = "✨ Click PLAY to start reading typed words! ✨";
        } else {
            document.getElementById("statusLabel").innerText = "✨ Please upload a document file to start! ✨";
        }
    }
</script>

</body>
</html>
