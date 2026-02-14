<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Kitty Block Puzzle 🐾</title>
    <style>
        :root {
            --bg-color: #ffe4e1;
            --panel-color: #ffb6c1;
            --accent-pink: #ff69b4;
            --text-color: #d02090;
        }

        body {
            background-color: var(--bg-color);
            font-family: 'Comic Sans MS', cursive, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            color: var(--text-color);
            margin: 0;
            overflow: hidden;
        }

        h1 { margin: 10px 0; }

        #game-container {
            position: relative;
            background: white;
            padding: 15px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(255, 105, 180, 0.3);
            border: 5px solid var(--panel-color);
        }

        canvas {
            background-color: #fff0f5;
            cursor: grab;
            display: block;
        }

        #kitty-popup {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) scale(0);
            background: white;
            border: 4px solid var(--accent-pink);
            border-radius: 50%;
            padding: 20px;
            text-align: center;
            transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            pointer-events: none;
            z-index: 10;
        }

        #kitty-popup.active { transform: translate(-50%, -50%) scale(1); }
        
        .kitty-emoji { font-size: 50px; }
        .kitty-text { font-weight: bold; color: var(--accent-pink); }

        #score-board {
            font-size: 24px;
            margin-bottom: 10px;
            background: var(--panel-color);
            padding: 5px 20px;
            border-radius: 15px;
            color: white;
        }
    </style>
</head>
<body>

    <h1>🐾 Kitty Puzzle 🐾</h1>
    <div id="score-board">Score: <span id="score">0</span></div>

    <div id="game-container">
        <canvas id="gameCanvas" width="400" height="400"></canvas>
        <div id="kitty-popup">
            <div class="kitty-emoji">🐱✨</div>
            <div class="kitty-text">GREAT!</div>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreEl = document.getElementById('score');
        const kitty = document.getElementById('kitty-popup');

        const GRID_SIZE = 8;
        const CELL_SIZE = 50;
        let score = 0;

        // Initialize empty board
        let board = Array(GRID_SIZE).fill().map(() => Array(GRID_SIZE).fill(0));

        function drawBoard() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (let r = 0; r < GRID_SIZE; r++) {
                for (let c = 0; c < GRID_SIZE; c++) {
                    ctx.fillStyle = board[r][c] ? '#ff69b4' : '#fff0f5';
                    ctx.strokeStyle = '#ffb6c1';
                    ctx.lineWidth = 2;
                    ctx.fillRect(c * CELL_SIZE, r * CELL_SIZE, CELL_SIZE, CELL_SIZE);
                    ctx.strokeRect(c * CELL_SIZE, r * CELL_SIZE, CELL_SIZE, CELL_SIZE);
                    
                    // Add "jewel" shine to filled blocks
                    if(board[r][c]) {
                        ctx.fillStyle = 'rgba(255,255,255,0.3)';
                        ctx.fillRect(c * CELL_SIZE + 5, r * CELL_SIZE + 5, 10, 10);
                    }
                }
            }
        }

        function checkLines() {
            let linesCleared = 0;
            let rowsToClear = [];
            let colsToClear = [];

            // Check rows
            for (let r = 0; r < GRID_SIZE; r++) {
                if (board[r].every(cell => cell === 1)) rowsToClear.push(r);
            }

            // Check columns
            for (let c = 0; c < GRID_SIZE; c++) {
                let full = true;
                for (let r = 0; r < GRID_SIZE; r++) {
                    if (board[r][c] === 0) full = false;
                }
                if (full) colsToClear.push(c);
            }

            // Clear them
            rowsToClear.forEach(r => {
                board[r] = Array(GRID_SIZE).fill(0);
                linesCleared++;
            });
            colsToClear.forEach(c => {
                for (let r = 0; r < GRID_SIZE; r++) board[r][c] = 0;
                linesCleared++;
            });

            if (linesCleared > 0) {
                showKitty();
                score += linesCleared * 100;
                scoreEl.innerText = score;
            }
        }

        function showKitty() {
            kitty.classList.add('active');
            setTimeout(() => kitty.classList.remove('active'), 1200);
        }

        // Basic Click-to-Place Logic (Simplified for Demo)
        canvas.addEventListener('mousedown', (e) => {
            const rect = canvas.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            const col = Math.floor(x / CELL_SIZE);
            const row = Math.floor(y / CELL_SIZE);

            if (board[row][col] === 0) {
                board[row][col] = 1; // Simplified: placing one block at a time
                drawBoard();
                checkLines();
                drawBoard();
            }
        });

        drawBoard();
    </script>
</body>
</html>
