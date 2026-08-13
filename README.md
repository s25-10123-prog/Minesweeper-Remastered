# Minesweeper-Remastered
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minesweeper Remastered</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Courier+Prime:ital,wght@0,400;0,700;1,400&family=VT323&display=swap');

        body {
            font-family: 'Courier Prime', monospace;
            background-color: #008080; /* Classic Win95 Teal Background */
            user-select: none;
        }

        .digital-font {
            font-family: 'VT323', monospace;
        }

        /* Classic Windows 3D Panel Effects */
        .win-panel-outset {
            background-color: #c0c0c0;
            border-top: 3px solid #ffffff;
            border-left: 3px solid #ffffff;
            border-right: 3px solid #000000;
            border-bottom: 3px solid #000000;
            box-shadow: inset 1px 1px 0px #dfdfdf, inset -1px -1px 0px #808080;
        }

        .win-panel-inset {
            background-color: #c0c0c0;
            border-top: 3px solid #808080;
            border-left: 3px solid #808080;
            border-right: 3px solid #ffffff;
            border-bottom: 3px solid #ffffff;
            box-shadow: inset 1px 1px 0px #000000, inset -1px -1px 0px #dfdfdf;
        }

        .win-button {
            background-color: #c0c0c0;
            border-top: 2px solid #ffffff;
            border-left: 2px solid #ffffff;
            border-right: 2px solid #000000;
            border-bottom: 2px solid #000000;
            box-shadow: inset 1px 1px 0px #dfdfdf, inset -1px -1px 0px #808080;
        }

        .win-button:active, .win-button.active {
            border-top: 2px solid #000000;
            border-left: 2px solid #000000;
            border-right: 2px solid #ffffff;
            border-bottom: 2px solid #ffffff;
            box-shadow: inset 1px 1px 0px #808080, inset -1px -1px 0px #dfdfdf;
            padding-top: 2px;
            padding-left: 2px;
        }

        /* Classic Sweeper Cells */
        .cell-hidden {
            background-color: #c0c0c0;
            border-top: 2px solid #ffffff;
            border-left: 2px solid #ffffff;
            border-right: 2px solid #7a7a7a;
            border-bottom: 2px solid #7a7a7a;
        }

        .cell-revealed {
            background-color: #e0e0e0;
            border: 1px solid #7a7a7a;
        }

        .title-bar {
            background: linear-gradient(90deg, #000080, #1084d0);
            color: white;
        }

        /* Enhanced Hint Boxes */
        .hint-box {
            background: #000040;
            border: 2px solid #000080;
            box-shadow: inset 1px 1px 2px #000000;
            transition: all 0.2s ease;
        }

        .hint-box:hover {
            background: #000070;
            border-color: #ffff00;
        }

        .hint-completed {
            background: #1e3a1e !important;
            border-color: #2e602e !important;
            opacity: 0.85;
        }

        /* Row/Col Highlighting on Hover */
        .row-hover {
            background-color: #dbeafe !important;
        }
        .col-hover {
            background-color: #dbeafe !important;
        }
    </style>
</head>
<body class="min-h-screen flex items-center justify-center p-2 sm:p-4">

    <!-- MAIN WINDOW CONTAINER -->
    <div class="win-panel-outset w-full max-w-2xl p-1">
        
        <!-- WINDOW TITLE BAR -->
        <div class="title-bar px-2 py-1 flex justify-between items-center font-bold text-sm mb-2">
            <div class="flex items-center gap-2">
                <i class="fa-solid fa-calculator text-yellow-300"></i>
                <span>MINESWEEPER REMASTERED v3.1.exe</span>
            </div>
            <div class="flex gap-1">
                <button class="w-4 h-4 bg-slate-300 text-black text-xs font-black leading-none border border-black flex items-center justify-center">_</button>
                <button class="w-4 h-4 bg-slate-300 text-black text-xs font-black leading-none border border-black flex items-center justify-center">X</button>
            </div>
        </div>

        <!-- APP CONTENT AREA -->
        <div class="p-2 sm:p-3">

            <!-- 1. START MENU SCREEN -->
            <div id="start-menu-screen" class="flex flex-col items-center py-6 px-4">
                <div class="text-center mb-6">
                    <h1 class="text-2xl sm:text-3xl font-black text-black tracking-wider mb-1">MINESWEEPER REMASTERED</h1>
                    <p class="text-xs text-blue-900 font-bold bg-yellow-200 px-2 py-1 inline-block border border-black">
                        100% 논리추론 + 필기 노트 + 직관적 힌트
                    </p>
                </div>

                <!-- Window Sub-panel -->
                <div class="win-panel-inset p-4 w-full mb-6 bg-slate-200">
                    <p class="text-xs text-slate-800 font-semibold mb-3 text-center">
                        [ 난이도 선택 ]
                    </p>
                    <div class="grid grid-cols-3 gap-2">
                        <button id="start-btn-easy" onclick="selectDifficulty('easy')" class="win-button active py-2 text-xs font-bold text-black">
                            쉬움<br>(4x4)
                        </button>
                        <button id="start-btn-medium" onclick="selectDifficulty('medium')" class="win-button py-2 text-xs font-bold text-black">
                            보통<br>(5x5)
                        </button>
                        <button id="start-btn-hard" onclick="selectDifficulty('hard')" class="win-button py-2 text-xs font-bold text-black">
                            어려움<br>(6x6)
                        </button>
                    </div>
                </div>

                <!-- Action Buttons -->
                <div class="flex flex-col w-full gap-3">
                    <button onclick="startGameFromMenu()" class="win-button py-3 text-sm font-bold text-blue-900 flex items-center justify-center gap-2 bg-yellow-100">
                        <i class="fa-solid fa-play"></i> 게임 시작하기
                    </button>
                    <button onclick="openRulesModal()" class="win-button py-2 text-xs font-bold text-slate-800 flex items-center justify-center gap-2">
                        <i class="fa-solid fa-book"></i> 필기 기능 및 추론 규칙
                    </button>
                </div>

                <div class="mt-6 text-[10px] text-slate-600">
                    &copy; 1995 Minesweeper Remastered Corp. All rights reserved.
                </div>
            </div>

            <!-- 2. IN-GAME SCREEN -->
            <div id="game-screen" class="hidden flex-col items-center">
                
                <!-- TOP SCOREBOARD PANEL -->
                <div class="win-panel-inset w-full p-2 mb-3 flex items-center justify-between bg-black/5">
                    <!-- Left: Safe Cell Remaining -->
                    <div class="flex flex-col items-center">
                        <span class="text-[10px] font-bold text-slate-700">남은 안전칸</span>
                        <div class="bg-black text-red-600 px-2 py-1 digital-font text-2xl font-bold tracking-widest border border-slate-600 min-w-[60px] text-center" id="display-target">
                            00
                        </div>
                    </div>

                    <!-- Center: Face/Reset Button -->
                    <button onclick="initBoard()" class="win-button w-10 h-10 flex items-center justify-center text-xl" id="btn-face">
                        🙂
                    </button>

                    <!-- Right: Digital Timer -->
                    <div class="flex flex-col items-center">
                        <span class="text-[10px] font-bold text-slate-700">경과 시간</span>
                        <div class="bg-black text-red-600 px-2 py-1 digital-font text-2xl font-bold tracking-widest border border-slate-600 min-w-[60px] text-center" id="display-timer">
                            000
                        </div>
                    </div>
                </div>

                <!-- LIVES & CONTROLS TOOLBAR -->
                <div class="w-full flex justify-between items-center mb-3 text-xs px-1 font-bold gap-2">
                    <div class="flex items-center gap-1">
                        <span>LIFE:</span>
                        <span id="lives-display" class="text-red-600 text-sm">❤️❤️❤️</span>
                    </div>

                    <!-- NOTE MODE TOGGLE BUTTON -->
                    <button id="btn-note-toggle" onclick="toggleNoteMode()" class="win-button px-3 py-1 text-xs font-bold flex items-center gap-1 bg-amber-100 text-slate-900">
                        <i class="fa-solid fa-pen"></i> <span id="note-mode-text">노트 모드 [OFF]</span>
                    </button>

                    <button onclick="exitToMenu()" class="win-button px-2 py-1 text-[11px] font-bold">
                        <i class="fa-solid fa-house"></i> 메뉴로
                    </button>
                </div>

                <!-- HINT LEGEND & EXPLANATION BANNER -->
                <div class="w-full win-panel-inset bg-slate-200 p-2 mb-3 text-[11px] flex flex-wrap items-center justify-around gap-2 font-bold text-slate-800 border-b border-slate-400">
                    <span class="text-blue-900 flex items-center gap-1">
                        <span class="bg-yellow-300 text-black px-1 border border-black font-extrabold digital-font text-sm">SUM</span>
                        안전한 숫자들의 합
                    </span>
                    <span class="text-emerald-800 flex items-center gap-1">
                        <span class="bg-emerald-700 text-white px-1 text-[10px] rounded"># N</span>
                        안전칸 수
                    </span>
                    <span class="text-red-800 flex items-center gap-1">
                        <span class="bg-red-700 text-white px-1 text-[10px] rounded">B N</span>
                        폭탄 수
                    </span>
                </div>

                <!-- BOARD GRID WRAPPER -->
                <div class="win-panel-inset p-2 sm:p-3 bg-slate-300 flex justify-center items-center overflow-x-auto w-full">
                    <div id="grid-board" class="grid gap-1.5"></div>
                </div>

                <div class="mt-3 text-[11px] text-slate-800 text-center font-bold bg-yellow-100 p-1.5 border border-black w-full">
                    💡 힌트 칸에 마우스를 올리면 해당 행/열이 하이라이트됩니다. (우클릭: 필기 메모)
                </div>
            </div>

        </div>
    </div>

    <!-- NOTE INPUT MODAL DIALOG -->
    <div id="note-modal" class="fixed inset-0 bg-black/50 hidden flex items-center justify-center p-4 z-50">
        <div class="win-panel-outset w-full max-w-xs p-1">
            <div class="title-bar px-2 py-1 flex justify-between items-center font-bold text-sm mb-2">
                <span>[ 셀 필기 메모 작성 ]</span>
                <button onclick="closeNoteModal()" class="w-4 h-4 bg-slate-300 text-black text-xs font-black leading-none border border-black">X</button>
            </div>
            <div class="p-3 bg-slate-100 win-panel-inset text-xs leading-relaxed text-slate-800">
                <p class="mb-2 font-bold text-center">추측되는 숫자나 상태를 기록하세요:</p>
                <div class="grid grid-cols-5 gap-1.5 mb-3">
                    <button onclick="applyCellNote('💣')" class="win-button py-2 font-bold text-red-600">💣</button>
                    <button onclick="applyCellNote('1')" class="win-button py-2 font-bold">1</button>
                    <button onclick="applyCellNote('2')" class="win-button py-2 font-bold">2</button>
                    <button onclick="applyCellNote('3')" class="win-button py-2 font-bold">3</button>
                    <button onclick="applyCellNote('4')" class="win-button py-2 font-bold">4</button>
                    <button onclick="applyCellNote('5')" class="win-button py-2 font-bold">5</button>
                    <button onclick="applyCellNote('6')" class="win-button py-2 font-bold">6</button>
                    <button onclick="applyCellNote('7')" class="win-button py-2 font-bold">7</button>
                    <button onclick="applyCellNote('8')" class="win-button py-2 font-bold">8</button>
                    <button onclick="applyCellNote('9')" class="win-button py-2 font-bold">9</button>
                </div>
                <div class="flex gap-2">
                    <button onclick="applyCellNote('?')" class="win-button w-1/2 py-1 font-bold bg-amber-100">?</button>
                    <button onclick="applyCellNote('')" class="win-button w-1/2 py-1 font-bold text-slate-600">지우기</button>
                </div>
            </div>
        </div>
    </div>

    <!-- RULES MODAL -->
    <div id="rules-modal" class="fixed inset-0 bg-black/50 hidden flex items-center justify-center p-4 z-50">
        <div class="win-panel-outset w-full max-w-md p-1">
            <div class="title-bar px-2 py-1 flex justify-between items-center font-bold text-sm mb-2">
                <span>[ 필기 기능 & 추론 수칙 ]</span>
                <button onclick="closeRulesModal()" class="w-4 h-4 bg-slate-300 text-black text-xs font-black leading-none border border-black">X</button>
            </div>
            <div class="p-3 bg-slate-100 win-panel-inset text-xs leading-relaxed text-slate-800 space-y-2">
                <p><strong>✏️ 셀 필기 기능 사용방법:</strong><br>
                - 셀을 <strong>우클릭</strong>하면 메모 레이어가 열려 추측되는 수(1~9)나 💣(폭탄)을 메모해둘 수 있습니다.<br>
                - 상단의 <strong>[노트 모드]</strong>를 ON하면 클릭만으로 빠르게 노트 모달을 띄울 수 있습니다.</p>
                <hr class="border-slate-300">
                <p><strong>1. B0 (폭탄 0개) 발견 시:</strong><br>해당 줄의 모든 칸은 안전합니다. 클릭해서 전부 열어주세요!</p>
                <p><strong>2. #0 (숫자 0개) 발견 시:</strong><br>해당 줄의 모든 칸은 폭탄입니다. 노트에 💣를 적어두세요.</p>
                <p><strong>3. 교차 지점 계산:</strong><br>가로 세로 힌트가 겹치는 칸을 추론하여 필기해두면 복잡한 문제도 쉽게 풀 수 있습니다.</p>
            </div>
            <div class="p-2 flex justify-end">
                <button onclick="closeRulesModal()" class="win-button px-4 py-1 text-xs font-bold">확인</button>
            </div>
        </div>
    </div>

    <!-- RESULT MODAL -->
    <div id="result-modal" class="fixed inset-0 bg-black/50 hidden flex items-center justify-center p-4 z-50">
        <div class="win-panel-outset w-full max-w-xs p-1">
            <div class="title-bar px-2 py-1 font-bold text-sm mb-2" id="result-title-bar">
                메시지
            </div>
            <div class="p-4 text-center">
                <div id="result-icon" class="text-4xl mb-2"></div>
                <h2 id="result-title" class="text-lg font-bold mb-1"></h2>
                <p id="result-desc" class="text-xs text-slate-700 mb-4"></p>
                <div class="flex gap-2 justify-center">
                    <button onclick="closeResultModal(); initBoard();" class="win-button px-4 py-1.5 text-xs font-bold">다시하기</button>
                    <button onclick="closeResultModal(); exitToMenu();" class="win-button px-4 py-1.5 text-xs font-bold">메뉴로</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Game State Variables
        let selectedDifficulty = 'easy';
        let size = 4;
        let board = [];
        let lives = 3;
        let safeCellsRemaining = 0;
        let timerInterval = null;
        let secondsElapsed = 0;
        let isGameOver = false;
        let isNoteMode = false;
        let targetCellCoords = null; // {r, c} for active note modal

        const difficultySettings = {
            easy: { size: 4, mineRatio: 0.25 },
            medium: { size: 5, mineRatio: 0.3 },
            hard: { size: 6, mineRatio: 0.35 }
        };

        // Web Audio API Sound Effects
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        
        function playSound(type) {
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.connect(gain);
            gain.connect(audioCtx.destination);

            const now = audioCtx.currentTime;

            if (type === 'reveal') {
                osc.type = 'square';
                osc.frequency.setValueAtTime(300, now);
                osc.frequency.setValueAtTime(600, now + 0.05);
                gain.gain.setValueAtTime(0.1, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.08);
                osc.start(now);
                osc.stop(now + 0.08);
            } else if (type === 'mine') {
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(120, now);
                osc.frequency.linearRampToValueAtTime(30, now + 0.2);
                gain.gain.setValueAtTime(0.2, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.2);
                osc.start(now);
                osc.stop(now + 0.2);
            } else if (type === 'flag') {
                osc.type = 'triangle';
                osc.frequency.setValueAtTime(500, now);
                gain.gain.setValueAtTime(0.08, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.05);
                osc.start(now);
                osc.stop(now + 0.05);
            } else if (type === 'win') {
                osc.type = 'square';
                osc.frequency.setValueAtTime(261, now);
                osc.frequency.setValueAtTime(329, now + 0.1);
                osc.frequency.setValueAtTime(392, now + 0.2);
                osc.frequency.setValueAtTime(523, now + 0.3);
                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.01, now + 0.5);
                osc.start(now);
                osc.stop(now + 0.5);
            }
        }

        function toggleNoteMode() {
            isNoteMode = !isNoteMode;
            const btn = document.getElementById('btn-note-toggle');
            const txt = document.getElementById('note-mode-text');
            if (isNoteMode) {
                btn.classList.add('active', 'bg-amber-300');
                txt.textContent = '노트 모드 [ON]';
            } else {
                btn.classList.remove('active', 'bg-amber-300');
                txt.textContent = '노트 모드 [OFF]';
            }
        }

        function selectDifficulty(diff) {
            selectedDifficulty = diff;
            ['easy', 'medium', 'hard'].forEach(d => {
                const btn = document.getElementById(`start-btn-${d}`);
                if (d === diff) {
                    btn.classList.add('active');
                } else {
                    btn.classList.remove('active');
                }
            });
        }

        function openRulesModal() {
            document.getElementById('rules-modal').classList.remove('hidden');
        }

        function closeRulesModal() {
            document.getElementById('rules-modal').classList.add('hidden');
        }

        function openNoteModal(r, c) {
            targetCellCoords = { r, c };
            document.getElementById('note-modal').classList.remove('hidden');
        }

        function closeNoteModal() {
            document.getElementById('note-modal').classList.add('hidden');
            targetCellCoords = null;
        }

        function applyCellNote(noteVal) {
            if (targetCellCoords) {
                const { r, c } = targetCellCoords;
                board[r][c].note = noteVal;
                playSound('flag');
                renderGrid();
            }
            closeNoteModal();
        }

        function startGameFromMenu() {
            document.getElementById('start-menu-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('hidden');
            document.getElementById('game-screen').classList.add('flex');
            initBoard();
        }

        function exitToMenu() {
            clearInterval(timerInterval);
            document.getElementById('game-screen').classList.add('hidden');
            document.getElementById('game-screen').classList.remove('flex');
            document.getElementById('start-menu-screen').classList.remove('hidden');
        }

        function startTimer() {
            clearInterval(timerInterval);
            secondsElapsed = 0;
            updateTimerDisplay();
            timerInterval = setInterval(() => {
                secondsElapsed++;
                if (secondsElapsed > 999) secondsElapsed = 999;
                updateTimerDisplay();
            }, 1000);
        }

        function updateTimerDisplay() {
            document.getElementById('display-timer').textContent = secondsElapsed.toString().padStart(3, '0');
        }

        function initBoard() {
            isGameOver = false;
            lives = 3;
            document.getElementById('btn-face').textContent = '🙂';
            updateLivesDisplay();
            
            size = difficultySettings[selectedDifficulty].size;
            const setting = difficultySettings[selectedDifficulty];
            const totalCells = size * size;
            const mineCount = Math.floor(totalCells * setting.mineRatio);
            safeCellsRemaining = totalCells - mineCount;

            document.getElementById('display-target').textContent = safeCellsRemaining.toString().padStart(2, '0');

            startTimer();

            // Initialize Grid Data with 'note' field
            board = Array(size).fill(null).map(() => Array(size).fill(null));
            
            // Place Mines (X)
            let minesPlaced = 0;
            while (minesPlaced < mineCount) {
                const r = Math.floor(Math.random() * size);
                const c = Math.floor(Math.random() * size);
                if (board[r][c] === null) {
                    board[r][c] = { value: 'X', revealed: false, note: '' };
                    minesPlaced++;
                }
            }

            // Fill Safe Numbers (1 ~ 9)
            for (let r = 0; r < size; r++) {
                for (let c = 0; c < size; c++) {
                    if (board[r][c] === null) {
                        const val = Math.floor(Math.random() * 9) + 1;
                        board[r][c] = { value: val, revealed: false, note: '' };
                    }
                }
            }

            renderGrid();
        }

        function updateLivesDisplay() {
            let str = '';
            for (let i = 0; i < 3; i++) {
                str += (i < lives) ? '❤️' : '🖤';
            }
            document.getElementById('lives-display').textContent = str;
        }

        // Calculate Row & Column Dynamic Info
        function getRowInfo(r) {
            let sum = 0;
            let safeCount = 0;
            let mineCount = 0;
            let revealedSafeCount = 0;

            for (let c = 0; c < size; c++) {
                if (board[r][c].value === 'X') {
                    mineCount++;
                } else {
                    sum += board[r][c].value;
                    safeCount++;
                    if (board[r][c].revealed) revealedSafeCount++;
                }
            }
            const isCompleted = (revealedSafeCount === safeCount);
            return { sum, safeCount, mineCount, isCompleted };
        }

        function getColInfo(c) {
            let sum = 0;
            let safeCount = 0;
            let mineCount = 0;
            let revealedSafeCount = 0;

            for (let r = 0; r < size; r++) {
                if (board[r][c].value === 'X') {
                    mineCount++;
                } else {
                    sum += board[r][c].value;
                    safeCount++;
                    if (board[r][c].revealed) revealedSafeCount++;
                }
            }
            const isCompleted = (revealedSafeCount === safeCount);
            return { sum, safeCount, mineCount, isCompleted };
        }

        // Hover Effect Functions for Rows/Cols
        function highlightRow(r, enable) {
            for (let c = 0; c < size; c++) {
                const cellEl = document.getElementById(`cell-${r}-${c}`);
                if (cellEl) {
                    if (enable) cellEl.classList.add('row-hover');
                    else cellEl.classList.remove('row-hover');
                }
            }
        }

        function highlightCol(c, enable) {
            for (let r = 0; r < size; r++) {
                const cellEl = document.getElementById(`cell-${r}-${c}`);
                if (cellEl) {
                    if (enable) cellEl.classList.add('col-hover');
                    else cellEl.classList.remove('col-hover');
                }
            }
        }

        function renderGrid() {
            const gridBoard = document.getElementById('grid-board');
            gridBoard.style.gridTemplateColumns = `repeat(${size + 1}, minmax(0, 1fr))`;
            gridBoard.innerHTML = '';

            // Render Number Cells & Row Hints
            for (let r = 0; r < size; r++) {
                for (let c = 0; c < size; c++) {
                    const cell = board[r][c];
                    const btn = document.createElement('button');
                    btn.id = `cell-${r}-${c}`;
                    
                    let cellClasses = "w-11 h-11 sm:w-14 sm:h-14 font-bold text-base sm:text-lg flex items-center justify-center relative transition-colors ";

                    if (cell.revealed) {
                        cellClasses += "cell-revealed ";
                        if (cell.value === 'X') {
                            btn.innerHTML = `<span class="text-red-600 font-black text-lg">💣</span>`;
                            cellClasses += "bg-red-200";
                        } else {
                            btn.textContent = cell.value;
                            cellClasses += "text-blue-900";
                        }
                    } else {
                        cellClasses += "cell-hidden cursor-pointer hover:bg-slate-100";
                        // Display Note if present
                        if (cell.note) {
                            const noteSpan = document.createElement('span');
                            if (cell.note === '💣') {
                                noteSpan.className = "text-sm text-red-600 font-bold";
                            } else {
                                noteSpan.className = "text-xs text-purple-900 font-black bg-yellow-200 px-1 border border-amber-400 rounded-sm shadow-sm";
                            }
                            noteSpan.textContent = cell.note;
                            btn.appendChild(noteSpan);
                        }
                    }

                    btn.className = cellClasses;

                    btn.addEventListener('click', () => {
                        if (isNoteMode) {
                            openNoteModal(r, c);
                        } else {
                            handleCellClick(r, c);
                        }
                    });

                    btn.addEventListener('contextmenu', (e) => {
                        e.preventDefault();
                        openNoteModal(r, c);
                    });

                    gridBoard.appendChild(btn);
                }

                // Enhanced Row Hint Box (Right Edge)
                const info = getRowInfo(r);
                const rowHint = document.createElement('div');
                
                let rowHintClasses = "w-11 h-11 sm:w-14 sm:h-14 hint-box rounded-sm text-white p-0.5 flex flex-col items-center justify-between cursor-help ";
                if (info.isCompleted) rowHintClasses += "hint-completed ";

                rowHint.className = rowHintClasses;
                rowHint.innerHTML = `
                    <div class="w-full flex justify-between items-center px-1 text-[9px] text-slate-300 font-bold border-b border-blue-800/80">
                        <span>행${r+1}</span>
                        ${info.isCompleted ? '<span class="text-emerald-400">✔</span>' : ''}
                    </div>
                    <span class="text-yellow-300 text-lg sm:text-xl digital-font font-bold leading-none tracking-wider">${info.sum}</span>
                    <div class="flex gap-1 text-[9px] sm:text-[10px] font-bold leading-none mb-0.5">
                        <span class="bg-emerald-800 text-emerald-200 px-1 rounded">#${info.safeCount}</span>
                        <span class="bg-red-800 text-red-200 px-1 rounded">B${info.mineCount}</span>
                    </div>
                `;

                // Hover Effects for Row
                rowHint.addEventListener('mouseenter', () => highlightRow(r, true));
                rowHint.addEventListener('mouseleave', () => highlightRow(r, false));

                gridBoard.appendChild(rowHint);
            }

            // Enhanced Col Hint Box (Bottom Row)
            for (let c = 0; c < size; c++) {
                const info = getColInfo(c);
                const colHint = document.createElement('div');
                
                let colHintClasses = "w-11 h-11 sm:w-14 sm:h-14 hint-box rounded-sm text-white p-0.5 flex flex-col items-center justify-between cursor-help ";
                if (info.isCompleted) colHintClasses += "hint-completed ";

                colHint.className = colHintClasses;
                colHint.innerHTML = `
                    <div class="w-full flex justify-between items-center px-1 text-[9px] text-slate-300 font-bold border-b border-blue-800/80">
                        <span>열${c+1}</span>
                        ${info.isCompleted ? '<span class="text-emerald-400">✔</span>' : ''}
                    </div>
                    <span class="text-yellow-300 text-lg sm:text-xl digital-font font-bold leading-none tracking-wider">${info.sum}</span>
                    <div class="flex gap-1 text-[9px] sm:text-[10px] font-bold leading-none mb-0.5">
                        <span class="bg-emerald-800 text-emerald-200 px-1 rounded">#${info.safeCount}</span>
                        <span class="bg-red-800 text-red-200 px-1 rounded">B${info.mineCount}</span>
                    </div>
                `;

                // Hover Effects for Column
                colHint.addEventListener('mouseenter', () => highlightCol(c, true));
                colHint.addEventListener('mouseleave', () => highlightCol(c, false));

                gridBoard.appendChild(colHint);
            }

            // Corner Blank Cell
            const corner = document.createElement('div');
            corner.className = "w-11 h-11 sm:w-14 sm:h-14 win-panel-outset flex flex-col items-center justify-center text-slate-600 text-[10px] font-bold";
            corner.innerHTML = `<i class="fa-solid fa-calculator text-base mb-0.5"></i><span>HINT</span>`;
            gridBoard.appendChild(corner);
        }

        function handleCellClick(r, c) {
            if (isGameOver) return;
            const cell = board[r][c];

            if (cell.revealed) return;

            cell.revealed = true;

            if (cell.value === 'X') {
                playSound('mine');
                lives--;
                updateLivesDisplay();
                document.getElementById('btn-face').textContent = '😮';

                if (lives <= 0) {
                    endGame(false);
                    return;
                }
            } else {
                playSound('reveal');
                safeCellsRemaining--;
                document.getElementById('display-target').textContent = safeCellsRemaining.toString().padStart(2, '0');

                if (safeCellsRemaining <= 0) {
                    endGame(true);
                    return;
                }
            }

            renderGrid();
        }

        function endGame(isWin) {
            isGameOver = true;
            clearInterval(timerInterval);

            // Reveal All
            for (let r = 0; r < size; r++) {
                for (let c = 0; c < size; c++) {
                    board[r][c].revealed = true;
                }
            }
            renderGrid();

            if (isWin) {
                document.getElementById('btn-face').textContent = '😎';
            } else {
                document.getElementById('btn-face').textContent = '😵';
            }

            setTimeout(() => {
                showResultModal(isWin);
            }, 300);
        }

        function showResultModal(isWin) {
            const modal = document.getElementById('result-modal');
            const icon = document.getElementById('result-icon');
            const title = document.getElementById('result-title');
            const desc = document.getElementById('result-desc');

            if (isWin) {
                playSound('win');
                icon.innerHTML = `🏆`;
                title.textContent = "SUCCESS!";
                desc.textContent = `축하합니다! ${secondsElapsed}초만에 완벽하게 필기하며 풀어냈습니다.`;
            } else {
                icon.innerHTML = `💣`;
                title.textContent = "GAME OVER";
                desc.textContent = "하트를 모두 잃었습니다. 메모를 활용하여 차근차근 다시 풀어보세요!";
            }

            modal.classList.remove('hidden');
        }

        function closeResultModal() {
            document.getElementById('result-modal').classList.add('hidden');
        }
    </script>
</body>
</html>

