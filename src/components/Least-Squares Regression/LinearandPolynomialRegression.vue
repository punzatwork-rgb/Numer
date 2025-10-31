<template>
 <div class="regression-page">
  <h1>Linear & Polynomial Regression</h1>
  <div id="regression-container">
   <h3>Data Points</h3>
   <table class="input-table">
    <thead>
     <tr>
      <th>X</th>
      <th>Y(fx)</th>
      <th>Delete</th>
     </tr>
    </thead>
    <tbody>
     <tr v-for="(point, i) in points" :key="i">
      <td><input type="number" v-model.number="point.x" step="any" /></td>
      <td><input type="number" v-model.number="point.y" step="any" /></td>
      <td><button @click="removePoint(i)" class="delete-btn">×</button></td>
     </tr>
    </tbody>
   </table>
   <button @click="addPoint" class="add-btn">+ Add Point</button>

   <div class="input-section">
    <label>Decimal places:</label>
    <input type="number" v-model.number="decimal" min="0" max="10" />

    <label>Target x:</label>
    <input type="number" v-model.number="targetX" step="any" />
   </div>

   <div class="input-section">
    <label>Method:</label>
    <select v-model="method">
     <option value="linear">Linear Regression</option>
     <option value="polynomial">Polynomial Regression</option>
    </select>

    <div v-if="method === 'polynomial'" class="poly-degree">
     <label>Degree:</label>
     <input type="number" v-model.number="degree" min="2" max="6" />
    </div>
   </div>

   <div class="method-description">
    <p v-if="method === 'linear'">Linear regression: Fit a line y = a<sub>0</sub> + a<sub>1</sub>x</p>
    <p v-else>Polynomial regression: Fit y = a<sub>0</sub> + a<sub>1</sub>x + a<sub>2</sub>x² + ...</p>
   </div>

   <div class="button-row">
    <button @click="calculate" :disabled="points.length < minPoints" class="calculate-btn">
     Calculate
    </button>
    <button @click="reset" class="reset-btn">Reset</button>
   </div>

   <div v-if="result !== null || errorMessage" class="result-container">
    <h3>Final Result:</h3>
    <p v-if="errorMessage" class="result-value error-message">
     <b>Error:</b> {{ errorMessage }}
    </p>
    <div v-else>
     <p class="result-value">
      f({{ targetX }}) = <b class="final-result">{{ result }}</b>
     </p>
    </div>
   </div>

   <div v-if="result !== null && !errorMessage" class="steps-container">
    <h3>Calculation Details:</h3>

    <div class="summation-section">
     <h4>Summations:</h4>
     <div class="summation-display">
      <span v-for="(sum, label) in summations" :key="label" class="sum-item">
       {{ label }} = {{ sum }}
      </span>
     </div>
    </div>

    <div class="equation-section">
     <h4>Normal Equations:</h4>
     <div class="equation-scroll">
      <div class="matrix-display">
       <span class="bracket left-bracket">[</span>
       <div class="matrix-content">
        <div v-for="(row, r) in normalEquations.A" :key="'A' + r" class="matrix-row">
         <span v-for="(val, c) in row" :key="'A' + r + c">{{ val }}</span>
        </div>
       </div>
       <span class="bracket right-bracket">]</span>

       <span class="bracket left-brace">{</span>
       <div class="matrix-content coefficient-vector">
        <div v-for="(coeff, i) in normalEquations.coeffs" :key="'C' + i" class="matrix-row">
         <span>{{ coeff }}</span>
        </div>
       </div>
       <span class="bracket right-brace">}</span>

       <span class="equals">=</span>

       <span class="bracket left-brace">{</span>
       <div class="matrix-content result-vector">
        <div v-for="(val, i) in normalEquations.B" :key="'B' + i" class="matrix-row">
         <span>{{ val }}</span>
        </div>
       </div>
       <span class="bracket right-brace">}</span>
      </div>
     </div>
    </div>

    <div class="equation-result">
     <h4>Regression Equation:</h4>
     <p class="equation-text">{{ equation }}</p>
    </div>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "LinearPolynomialRegression",
 data() {
  return {
   points: [
    { x: 0, y: 1 },
    { x: 1, y: 0 },
    { x: 2, y: 1 },
   ],
   decimal: 6,
   targetX: 0.5,
   method: "linear",
   degree: 2,
   result: null,
   coeffs: [],
   equation: "",
   normalEquations: { A: [], B: [], coeffs: [] },
   summations: {},
   errorMessage: "",
  };
 },
 computed: {
  minPoints() {
   return this.method === "linear" ? 2 : this.degree + 1;
  },
 },
 methods: {
  addPoint() {
   const lastX = this.points.length ? this.points[this.points.length - 1].x : 0;
   this.points.push({ x: lastX + 1, y: 0 });
   this.points.sort((a, b) => a.x - b.x);
  },
  removePoint(i) {
   this.points.splice(i, 1);
  },
  reset() {
   this.points = [
    { x: 0, y: 1 },
    { x: 1, y: 0 },
    { x: 2, y: 1 },
   ];
   this.result = null;
   this.coeffs = [];
   this.equation = "";
   this.normalEquations = { A: [], B: [], coeffs: [] };
   this.summations = {};
   this.errorMessage = "";
  },

  calculateLinear() {
   const n = this.points.length;
   const sumX = this.points.reduce((s, p) => s + p.x, 0);
   const sumY = this.points.reduce((s, p) => s + p.y, 0);
   const sumXY = this.points.reduce((s, p) => s + p.x * p.y, 0);
   const sumX2 = this.points.reduce((s, p) => s + p.x * p.x, 0);

   this.summations = {
    n: n.toFixed(0),
    "Σx": sumX.toFixed(this.decimal),
    "Σy": sumY.toFixed(this.decimal),
    "Σx²": sumX2.toFixed(this.decimal),
    "Σxy": sumXY.toFixed(this.decimal),
   };

   this.normalEquations.A = [
    [n.toFixed(this.decimal), sumX.toFixed(this.decimal)],
    [sumX.toFixed(this.decimal), sumX2.toFixed(this.decimal)],
   ];
   this.normalEquations.B = [sumY.toFixed(this.decimal), sumXY.toFixed(this.decimal)];
   this.normalEquations.coeffs = ["a₀", "a₁"];

   const denominator = n * sumX2 - sumX * sumX;

   if (Math.abs(denominator) < 1e-10) {
    this.errorMessage = "The determinant is zero. Cannot solve for a unique linear equation.";
    return NaN;
   }

   const b = (n * sumXY - sumX * sumY) / denominator;
   const a = sumY / n - b * (sumX / n);

   const yPred = a + b * this.targetX;
   this.coeffs = [a, b];
   this.equation = `y = ${a.toFixed(this.decimal)} + ${b.toFixed(this.decimal)}x`;
   return yPred;
  },

  calculatePolynomial() {
   const m = this.degree + 1;
   const A = Array.from({ length: m }, () => Array(m).fill(0));
   const B = Array(m).fill(0);

   const tempSums = {};

   for (let row = 0; row < m; row++) {
    for (let col = 0; col < m; col++) {
     const power = row + col;
     if (!tempSums[`x${power}`]) {
      tempSums[`x${power}`] = this.points.reduce((s, p) => s + Math.pow(p.x, power), 0);
     }
     A[row][col] = tempSums[`x${power}`];
    }

    const powerY = row;
    B[row] = this.points.reduce((s, p) => s + p.y * Math.pow(p.x, powerY), 0);
    tempSums[`yx${powerY}`] = B[row];
   }

   const displaySums = {};
   for (let i = 0; i <= 2 * this.degree; i++) {
    const key = i === 0 ? "n" : `Σx^${i}`;
    if (tempSums[`x${i}`] !== undefined) {
     displaySums[key] = i === 0 ? tempSums["x0"].toFixed(0) : tempSums[`x${i}`].toFixed(this.decimal);
    }
   }
   for (let i = 0; i <= this.degree; i++) {
    const key = i === 0 ? "Σy" : `Σyx^${i}`;
    if (tempSums[`yx${i}`] !== undefined) {
     displaySums[key] = tempSums[`yx${i}`].toFixed(this.decimal);
    }
   }
   this.summations = displaySums;

   this.normalEquations.A = A.map((row) => row.map((val) => val.toFixed(this.decimal)));
   this.normalEquations.B = B.map((val) => val.toFixed(this.decimal));
   this.normalEquations.coeffs = Array.from({ length: m }, (_, i) => "a" + i);

   const coeffs = this.solveLinear(A, B);
   this.coeffs = coeffs;

   if (coeffs.some((c) => isNaN(c))) {
    this.errorMessage = "Failed to solve the system. Matrix may be singular.";
    return NaN;
   }

   let equationString = coeffs
    .map((c, i) => {
     const termValue = Math.abs(c);
     if (termValue < 1e-10) return "";

     const termStr = termValue.toFixed(this.decimal);
     let xTerm = "";
     if (i === 1) xTerm = "x";
     else if (i > 1) xTerm = `x^${i}`;

     const valStr = i > 0 && termStr === "1.000000" && xTerm !== "" ? "" : termStr;
     let sign = c >= 0 ? " + " : " - ";
     if (i === 0) sign = "";

     return `${sign}${valStr}${xTerm}`;
    })
    .filter((term) => term !== "")
    .join("");

   if (equationString.startsWith(" + ")) {
    equationString = equationString.substring(3);
   } else if (equationString.startsWith(" - ")) {
    equationString = "-" + equationString.substring(3);
   }

   this.equation = "y = " + (equationString || "0");

   const yPred = coeffs.reduce((s, c, i) => s + c * Math.pow(this.targetX, i), 0);
   return yPred;
  },

  solveLinear(A, B) {
   const n = A.length;
   A = A.map((row) => row.slice());
   B = B.slice();

   for (let i = 0; i < n; i++) {
    let maxRow = i;
    for (let k = i + 1; k < n; k++) {
     if (Math.abs(A[k][i]) > Math.abs(A[maxRow][i])) maxRow = k;
    }
    [A[i], A[maxRow]] = [A[maxRow], A[i]];
    [B[i], B[maxRow]] = [B[maxRow], B[i]];

    if (Math.abs(A[i][i]) < 1e-12) {
     return Array(n).fill(NaN);
    }

    for (let k = i + 1; k < n; k++) {
     const c = A[k][i] / A[i][i];
     for (let j = i; j < n; j++) A[k][j] -= c * A[i][j];
     B[k] -= c * B[i];
    }
   }

   const x = Array(n).fill(0);
   for (let i = n - 1; i >= 0; i--) {
    let sum = B[i];
    for (let j = i + 1; j < n; j++) sum -= A[i][j] * x[j];
    x[i] = sum / A[i][i];
   }
   return x;
  },

  calculate() {
   this.errorMessage = "";
   this.result = null;
   this.equation = "";
   this.summations = {};
   this.normalEquations = { A: [], B: [], coeffs: [] };

   if (this.points.length < this.minPoints) {
    this.errorMessage = `Need at least ${this.minPoints} points for this method.`;
    return;
   }

   let result;
   if (this.method === "linear") {
    result = this.calculateLinear();
   } else {
    result = this.calculatePolynomial();
   }

   if (!isNaN(result)) {
    this.result = result.toFixed(this.decimal);
   }
  },
 },
 mounted() {
  this.points.sort((a, b) => a.x - b.x);
 },
};
</script>

<style scoped>
.regression-page {
 font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', sans-serif;
 padding: 30px;
 background-color: #1a1a1a;
 min-height: 100vh;
 box-sizing: border-box;
 color: #ffffff;
}

h1 {
 text-align: center;
 color: #bb86fc;
 font-size: 2.2rem;
 margin-bottom: 15px;
 font-weight: bold;
 text-decoration: none;
}

#regression-container {
 max-width: 900px;
 margin: 0 auto;
 padding: 25px;
 border-radius: 10px;
 background-color: #2c2c2c;
 box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
}

h3 {
 color: #bb86fc;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

.input-table {
 width: 100%;
 border-collapse: collapse;
 margin-bottom: 15px;
}

.input-table th,
.input-table td {
 border: 1px solid #4a4a4a;
 padding: 8px;
 text-align: center;
}

.input-table th {
 background-color: #6200ee;
 color: #ffffff;
 font-weight: 600;
}

.input-table input {
 width: 100%;
 padding: 6px;
 border: 1px solid #6200ee;
 border-radius: 4px;
 background-color: #3f3f3f;
 color: #ffffff;
 text-align: center;
}

.delete-btn {
 background-color: #cf6679;
 color: white;
 border: none;
 border-radius: 4px;
 padding: 4px 10px;
 cursor: pointer;
 font-size: 1.2rem;
}

.delete-btn:hover {
 background-color: #ff5252;
}

.add-btn {
 padding: 10px 16px;
 background-color: #4caf50;
 color: white;
 border: none;
 border-radius: 6px;
 cursor: pointer;
 font-weight: 600;
 margin-bottom: 20px;
}

.add-btn:hover {
 background-color: #66bb6a;
}

.input-section {
 display: flex;
 gap: 15px;
 flex-wrap: wrap;
 align-items: center;
 margin: 15px 0;
}

label {
 font-weight: 600;
 color: #bb86fc;
 font-size: 0.95rem;
}

input[type="number"],
select {
 padding: 8px 12px;
 border: 1px solid #6200ee;
 border-radius: 6px;
 background-color: #3f3f3f;
 color: #ffffff;
 font-size: 0.95rem;
}

.poly-degree {
 display: flex;
 gap: 10px;
 align-items: center;
}

.method-description {
 padding: 10px 15px;
 background-color: #3f3f3f;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
 margin: 10px 0;
}

.method-description p {
 margin: 0;
 color: #b7adad;
 font-size: 0.9rem;
}

.button-row {
 display: grid;
 grid-template-columns: 1fr 1fr;
 gap: 15px;
 margin-top: 20px;
}

.calculate-btn {
 padding: 14px;
 color: white;
 border: none;
 border-radius: 6px;
 cursor: pointer;
 font-size: 1rem;
 font-weight: 600;
 transition: all 0.2s;
 background-color: #6200ee;
}

.calculate-btn:hover:not(:disabled) {
 background-color: #bb86fc;
 color: #1a1a1a;
 transform: translateY(-2px);
 box-shadow: 0 4px 12px rgba(187, 134, 252, 0.4);
}

.calculate-btn:disabled {
 background-color: #555;
 cursor: not-allowed;
}

.reset-btn {
 padding: 14px;
 color: white;
 border: 1px solid #a0a0a0;
 border-radius: 6px;
 cursor: pointer;
 font-size: 1rem;
 font-weight: 600;
 transition: all 0.2s;
 background-color: #4a4a4a;
}

.reset-btn:hover {
 background-color: #a0a0a0;
 color: #1a1a1a;
 transform: translateY(-2px);
}

.result-container, .steps-container {
 margin-top: 25px;
 padding: 20px;
 border: 1px solid #6200ee;
 border-radius: 8px;
 background-color: #3f3f3f;
}

.result-container h3, .steps-container h3 {
 color: #bb86fc;
 margin-top: 0;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

h4 {
 color: #bb86fc;
 margin: 15px 0 10px 0;
 font-size: 1.05rem;
}

.result-value {
 color: #ffffff;
 font-size: 1rem;
}

.error-message {
 color: #ff9800;
 font-weight: bold;
}

.final-result {
 color: #4caf50;
 font-weight: bold;
}

.summation-section {
 margin: 15px 0;
}

.summation-display {
 display: flex;
 flex-wrap: wrap;
 gap: 15px 20px;
 padding: 12px 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
 font-family: 'Courier New', monospace;
}

.sum-item {
 color: #b7adad;
 white-space: nowrap;
 font-size: 0.9rem;
}

.equation-section {
 margin: 20px 0;
}

.equation-scroll {
 overflow-x: auto;
 padding: 15px 0;
}

.matrix-display {
 display: flex;
 align-items: center;
 justify-content: center;
 font-size: 1em;
 font-family: monospace;
 min-width: max-content;
 gap: 8px;
}

.matrix-content {
 display: flex;
 flex-direction: column;
 padding: 0 6px;
}

.matrix-row {
 display: flex;
 gap: 10px;
 justify-content: center;
 margin: 2px 0;
}

.matrix-row span {
 min-width: 70px;
 text-align: right;
 padding: 2px 4px;
 color: #ffffff;
}

.bracket {
 font-size: 2.6em;
 line-height: 1;
 font-family: serif;
 color: #bb86fc;
}

.left-bracket,
.right-bracket {
 transform: scaleY(1.4);
 margin: 0 4px;
}

.left-brace,
.right-brace {
 font-size: 3.2em;
 line-height: 0.9;
 margin: 0 4px;
}

.equals {
 font-size: 1.5em;
 margin: 0 8px;
 color: #bb86fc;
}

.coefficient-vector .matrix-row span,
.result-vector .matrix-row span {
 min-width: 45px;
 text-align: center;
}

.equation-result {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #4caf50;
}

.equation-text {
 font-family: 'Courier New', monospace;
 color: #4caf50;
 font-size: 1.05rem;
 word-break: break-word;
 margin: 5px 0;
}
</style>