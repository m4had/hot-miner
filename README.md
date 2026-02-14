# hot-miner
from flask import Flask, render_template, request, jsonify
import random
import time

app = Flask(__name__)

# Simulated mining data
mining_data = {
    "hashrate": 0,
    "total_mined": 0,
    "time": 0,
    "difficulty": 1,
    "profit": 0
}

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/stats')
def stats():
    return render_template('stats.html')

@app.route('/update', methods=['POST'])
def update():
    global mining_data
    data = request.json
    mining_data["hashrate"] to data["hashrate"]
    mining_data["total_mined"] = data["total_mined"]
    mining_data["time"] = data["time"]
    mining_data["difficulty"] = data["difficulty"]
    mining_data["profit"] = data["profit"]
    return jsonify(mining_data)

@app.route('/getstats')
def getstats():
    return jsonify(mining_data)

if __name__ == '__main__':
    app.run(debug=True, port=5000)
    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Litecoin Miner - Cryptojacking</title>
    <style>
        body { font-family: Arial, sans-serif; background: #000; color: #0f0; padding: 20px; }
        #stats { margin-top: 20px; }
    </style>
</head>
<body>
    <h1>Litecoin Miner - Cryptojacking</h1>
    <p>Start mining Litecoin using your CPU.</p>
    <button onclick="startMining()">Start Mining</button>
    <button onclick="stopMining()">Stop Mining</button>

    <div id="stats">
        <h2>Mining Stats</h2>
        <p>Hashrate: <span id="hashrate">0</span> H/s</p>
        <p>Total Mined: <span id="total_mined">0</span> LTC</p>
        <p>Time: <span id="time">0</span> sec</p>
        <p>Difficulty: <span id="difficulty">1</span></p>
        <p>Profit: <span id="profit">0</span> LTC</p>
    </div>

    <script src="miner.js"></script>
    <script>
        let mining = false;
        let miner = null;

        function startMining() {
            if (mining) return;
            mining = true;
            miner = new Miner();
            miner.start();
        }

        function stopMining() {
            if (!mining) return;
            mining = false;
            miner.stop();
        }

        function updateStats(data) {
            document.getElementById('hashrate').textContent = data.hashrate;
            document.getElementById('total_mined').textContent = data.total_mined;
            document.getElementById('time').textContent = data.time;
            document.getElementById('difficulty').textContent = data.difficulty;
            document.getElementById('profit').textContent = data.profit;
        }

        // Poll stats from backend
        setInterval(() => {
            fetch('/getstats')
                .then(res => res.json())
                .then(updateStats);
        }, 1000);
    </script>
</body>
</html>
class Miner {
    constructor() {
        this.miner = new (function () {
            this.start = function () {
                this.worker = new Worker('litecoin-miner-worker.js');
                this.worker.postMessage({ action: 'start' });
            };

            this.stop = function () {
                this.worker.postMessage({ action: 'stop' });
            };

            this.worker.onmessage = (event) => {
                const data = event.data;
                if (data.hashrate !== undefined) {
                    fetch('/update', {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify({
                            hashrate: data.hashrate,
                            total_mined: data.total_mined,
                            time: data.time,
                            difficulty: data.difficulty,
                            profit: data.profit
                        })
                    });
                }
            };
        })();
    }

    start() {
        this.miner.start();
    }

    stop() {
        this.miner.stop();
    }
}
// LiteCoin Miner Worker
const miner = new (function () {
    this.start = function () {
        setInterval(() => {
            const hash = generateHash();
            const difficulty = 1;
            const time = Date.now();
            const profit = 0.00001; // Simulated profit
            postMessage({ hashrate: 100, total_mined: 0.001, time, difficulty, profit });
        }, 1000);
    };

    this.stop = function () {
        clearInterval(interval);
    };

    function generateHash() {
        // Simulate hash generation using Scrypt algorithm
        return Math.random().toString(36).substring(2, 15);
    }
})();

