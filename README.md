<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Chudnovsky π Calculator</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/bignumber.js/9.0.0/bignumber.min.js"></script>
  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      background: #f0f4f8;
      padding: 2em;
      max-width: 600px;
      margin: auto;
    }
    h1 {
      color: #2c3e50;
    }
    button {
      padding: 0.5em 1em;
      font-size: 1em;
      background-color: #3498db;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background-color: #2980b9;
    }
    #result {
      margin-top: 1.5em;
      font-size: 1.2em;
      color: #34495e;
      word-break: break-word;
    }
  </style>
</head>
<body>
  <h1>Calculate π using Chudnovsky Algorithm</h1>
  <p>This calculator uses 3 terms of the Chudnovsky series to approximate π to about 22 decimal places.</p>
  <button onclick="calculatePi()">Compute π</button>
  <div id="result"></div>

  <script>
    function factorial(n) {
      let result = new BigNumber(1);
      for (let i = 2; i <= n; i++) {
        result = result.multipliedBy(i);
      }
      return result;
    }

    function calculatePi() {
      const terms = 3;
      let sum = new BigNumber(0);

      for (let k = 0; k < terms; k++) {
        const fact6k = factorial(6 * k);
        const fact3k = factorial(3 * k);
        const factK = factorial(k);

        const numerator = fact6k.multipliedBy(new BigNumber(13591409 + 545140134 * k));
        const exponent = new BigNumber(640320).pow(3 * k + 1.5);
        const denominator = fact3k.multipliedBy(factK.pow(3)).multipliedBy(exponent);

        let term = numerator.dividedBy(denominator);
        if (k % 2 !== 0) term = term.negated();

        sum = sum.plus(term);
      }

      const pi = new BigNumber(1).dividedBy(sum.multipliedBy(12));
      document.getElementById("result").innerText = "π ≈ " + pi.toPrecision(23);
    }
  </script>
</body>
</html>
