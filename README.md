<!DOCTYPE html>
<html>
<head>
    <title>Electrical Calculator</title>
</head>
<body>
    <h1>Electrical Calculator</h1>

    <label>Voltage (V):</label>
    <input type="number" id="voltage"><br><br>

    <label>Current (A):</label>
    <input type="number" id="current"><br><br>

    <button onclick="calculatePower()">Calculate Power</button>

    <h2 id="result"></h2>

    <script>
        function calculatePower() {
            let V = document.getElementById("voltage").value;
            let I = document.getElementById("current").value;
            let P = V * I;
            document.getElementById("result").innerHTML =
                "Power = " + P + " Watts";
        }
    </script>
</body>
</html># Malvern-
