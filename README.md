# price-action-app
Price Action Trading 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Price Action Trading App</title>

<script src="https://unpkg.com/lightweight-charts/dist/lightweight-charts.standalone.production.js"></script>

<style>
body {
    margin:0;
    background:#020617;
    color:white;
    font-family:Arial;
}
#chart {
    height:75vh;
}
.panel {
    display:flex;
    justify-content:space-around;
    padding:5px;
    background:#020617;
}
select, button {
    padding:6px;
    background:#0f172a;
    color:white;
    border:1px solid #334155;
}
#log {
    height:15vh;
    overflow:auto;
    font-size:13px;
    padding:5px;
    background:#020617;
}
</style>
</head>

<body>

<h3 align="center">📈 Price Action Live Trading Analysis</h3>

<div class="panel">
<select id="tf">
  <option value="1m">1M</option>
  <option value="5m">5M</option>
  <option value="15m">15M</option>
  <option value="1h">1H</option>
</select>

<button onclick="backtest()">Backtest</button>
</div>

<div id="chart"></div>
<div id="log"></div>

<script>
const chart = LightweightCharts.createChart(document.getElementById('chart'), {
    layout:{backgroundColor:'#020617',textColor:'#fff'},
    grid:{vertLines:{color:'#1e293b'},horzLines:{color:'#1e293b'}},
    timeScale:{borderColor:'#334155'}
});

const candles = chart.addCandlestickSeries();
const srLines = [];
let candleData = [];

async function loadData() {
    const tf = document.getElementById('tf').value;
    const res = await fetch(`https://api.binance.com/api/v3/klines?symbol=BTCUSDT&interval=${tf}&limit=200`);
    const data = await res.json();

    candleData = data.map(d => ({
        time: d[0]/1000,
        open:+d[1], high:+d[2], low:+d[3], close:+d[4]
    }));

    candles.setData(candleData);

    drawSupportResistance();
    detectPatterns();
}

function drawSupportResistance() {
    srLines.forEach(l=>chart.removeSeries(l));
    srLines.length=0;

    let highs=[], lows=[];
    candleData.forEach(c=>{
        highs.push(c.high);
        lows.push(c.low);
    });

    const resistance = Math.max(...highs.slice(-50));
    const support = Math.min(...lows.slice(-50));

    const rLine = chart.addLineSeries({color:'red',lineWidth:1});
    rLine.setData([{time:candleData[0].time,value:resistance},
                   {time:candleData.at(-1).time,value:resistance}]);

    const sLine = chart.addLineSeries({color:'lime',lineWidth:1});
    sLine.setData([{time:candleData[0].time,value:support},
                   {time:candleData.at(-1).time,value:support}]);

    srLines.push(rLine,sLine);
}

function detectPatterns() {
    let last = candleData.at(-1);
    let prev = candleData.at(-2);

    let log = document.getElementById('log');
    log.innerHTML = "";

    // Pin Bar
    if (Math.abs(last.close-last.open) < (last.high-last.low)*0.3) {
        log.innerHTML += "📌 Pin Bar detected<br>";
    }

    // Bullish Engulfing
    if (last.close>last.open && prev.close<prev.open &&
        last.close>prev.open && last.open<prev.close) {
        log.innerHTML += "🟢 Bullish Engulfing<br>";
    }

    // Bearish Engulfing
    if (last.close<last.open && prev.close>prev.open &&
        last.open>prev.close && last.close<prev.open) {
        log.innerHTML += "🔴 Bearish Engulfing<br>";
    }
}

function backtest() {
    let wins=0, losses=0;

    for(let i=2;i<candleData.length-1;i++){
        let c = candleData[i];
        let next = candleData[i+1];

        if(c.close>c.open && next.close>c.close) wins++;
        else losses++;
    }

    alert(`Backtest Result\nWins: ${wins}\nLosses: ${losses}`);
}

document.getElementById('tf').addEventListener('change',loadData);

loadData();
setInterval(loadData,5000);
</script>

</body>
</html>
