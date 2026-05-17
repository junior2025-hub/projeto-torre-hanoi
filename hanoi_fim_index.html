<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Torre de Hanoi - UTFPR</title>
    <style>
        :root {
            --primary: #ffcc00; /* Cor padrão UTFPR */
            --bg: #f4f4f9;
            --tower-color: #5d4037;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg);
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            padding: 20px;
        }

        header {
            text-align: center;
            border-bottom: 2px solid var(--primary);
            margin-bottom: 20px;
            padding-bottom: 10px;
        }

        .stats {
            display: flex;
            gap: 20px;
            margin-bottom: 20px;
            font-weight: bold;
        }

        .game-container {
            display: flex;
            justify-content: space-around;
            align-items: flex-end;
            width: 800px;
            height: 300px;
            background: #fff;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        .tower {
            width: 200px;
            height: 100%;
            position: relative;
            display: flex;
            flex-direction: column-reverse;
            align-items: center;
            border-bottom: 10px solid var(--tower-color);
            cursor: pointer;
        }

        /* O pino da torre */
        .tower::after {
            content: '';
            position: absolute;
            bottom: 0;
            width: 10px;
            height: 100%;
            background-color: var(--tower-color);
            z-index: 1;
            border-radius: 5px 5px 0 0;
        }

        .disk {
            height: 25px;
            border-radius: 12px;
            z-index: 2;
            margin-bottom: 2px;
            cursor: grab;
            display: flex;
            justify-content: center;
            align-items: center;
            color: white;
            font-size: 12px;
            font-weight: bold;
            transition: transform 0.2s;
        }

        .disk:active { cursor: grabbing; }

        .controls { margin-top: 30px; }

        #message {
            margin-top: 20px;
            font-size: 1.2rem;
            font-weight: bold;
            height: 30px;
        }

        .error { color: #d32f2f; }
        .success { color: #388e3c; }

        footer {
            margin-top: 40px;
            font-size: 0.9rem;
            text-align: center;
            color: #555;
        }
    </style>
</head>
<body>

    <header>
        <h2>Torre de Hanoi</h2>
        <p><strong>Universidade Tecnológica Federal do Paraná (UTFPR) - Campus Londrina</strong></p>
    </header>

    <div class="stats">
        <div>Discos: <input type="number" id="diskCount" value="3" min="3" max="8" style="width: 40px;"></div>
        <div>Mínimo de Movimentos: <span id="minMoves">7</span></div>
        <div>Seus Movimentos: <span id="playerMoves">0</span></div>
    </div>

    <div id="message"></div>

    <div class="game-container">
        <div class="tower" id="tower1" ondrop="drop(event)" ondragover="allowDrop(event)"></div>
        <div class="tower" id="tower2" ondrop="drop(event)" ondragover="allowDrop(event)"></div>
        <div class="tower" id="tower3" ondrop="drop(event)" ondragover="allowDrop(event)"></div>
    </div>

    <div class="controls">
        <button onclick="initGame()">Reiniciar Jogo</button>
    </div>

    <footer>
        <p>Disciplina: Matemática Discreta</p>
        <p>Professor: Alireza Mohebi Ashtiani</p>
        <p>Discente: Claudemilson de Souza Junior</p>
    </footer>

    <script>
        let moves = 0;
        let minRequiredMoves = 0;
        let gameOver = false;

        const colors = ['#e91e63', '#9c27b0', '#673ab7', '#3f51b5', '#2196f3', '#03a9f4', '#00bcd4', '#009688'];

        function initGame() {
            const n = parseInt(document.getElementById('diskCount').value);
            moves = 0;
            gameOver = false;
            minRequiredMoves = Math.pow(2, n) - 1;
            
            document.getElementById('playerMoves').innerText = moves;
            document.getElementById('minMoves').innerText = minRequiredMoves;
            document.getElementById('message').innerText = "";
            document.getElementById('message').className = "";

            // Limpar torres
            document.querySelectorAll('.tower').forEach(t => t.innerHTML = "");

            // Criar discos na primeira torre
            const tower1 = document.getElementById('tower1');
            for (let i = n; i > 0; i--) {
                const disk = document.createElement('div');
                disk.id = 'disk' + i;
                disk.className = 'disk';
                disk.draggable = true;
                disk.ondragstart = drag;
                
                // Estética proporcional
                const width = 40 + (i * 20);
                disk.style.width = width + 'px';
                disk.style.backgroundColor = colors[i-1];
                disk.innerText = i;
                
                // Guardar o valor do tamanho para lógica de comparação
                disk.dataset.size = i;
                
                tower1.appendChild(disk);
            }
        }

        function allowDrop(ev) {
            if (gameOver) return;
            ev.preventDefault();
        }

        function drag(ev) {
            if (gameOver) return;
            // Só permite arrastar se for o disco do topo
            const parent = ev.target.parentNode;
            if (parent.lastElementChild !== ev.target) {
                ev.preventDefault();
                return;
            }
            ev.dataTransfer.setData("text", ev.target.id);
        }

        function drop(ev) {
            ev.preventDefault();
            if (gameOver) return;

            const data = ev.dataTransfer.getData("text");
            const draggedDisk = document.getElementById(data);
            const targetTower = ev.target.closest('.tower');
            
            const topDisk = targetTower.lastElementChild;

            // Lógica de Validação
            if (!topDisk || parseInt(draggedDisk.dataset.size) < parseInt(topDisk.dataset.size)) {
                // Movimento Válido
                targetTower.appendChild(draggedDisk);
                moves++;
                document.getElementById('playerMoves').innerText = moves;
                checkGameState();
            } else {
                // Movimento Inválido - Retorna automaticamente (comportamento padrão do DOM ao não anexar)
                // O contador não incrementa
            }
        }

        function checkGameState() {
            const tower2 = document.getElementById('tower2');
            const tower3 = document.getElementById('tower3');
            const n = parseInt(document.getElementById('diskCount').value);
            const msgElement = document.getElementById('message');

            // Vitória: Verifica se a Torre 2 OU a Torre 3 contém todos os discos
            if (tower2.childElementCount === n || tower3.childElementCount === n) {
                msgElement.innerText = `Sucesso! Você resolveu com ${moves} movimentos.`;
                msgElement.className = "success";
                gameOver = true;
                return;
            }

            // Game Over por atingir o mínimo sem resolver
            if (moves >= minRequiredMoves && tower2.childElementCount !== n && tower3.childElementCount !== n) {
                msgElement.innerText = "Game Over! Você atingiu o número mínimo de movimentos sem completar a solução.";
                msgElement.className = "error";
                // Nota: O jogo permite continuar se desejar, mas avisa conforme o requisito.
            }
        }
        // Inicializa ao carregar
        window.onload = initGame;
        document.getElementById('diskCount').addEventListener('change', initGame);
    </script>
</body>
</html>


