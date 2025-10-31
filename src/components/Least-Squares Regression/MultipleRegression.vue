<template>
 <div class="multiple-regression-page">
  <h1>Multiple Linear & Polynomial Regression</h1>
  <div id="regression-container">
   <div class="form-group">
    <label>Number of variables (X):</label>
    <input type="number" v-model.number="numVars" min="1" max="5" @change="resetVars" />
   </div>

   <h3>Data Points</h3>
   <div class="table-wrapper">
    <table class="input-table">
     <thead>
      <tr>
       <th v-for="j in numVars" :key="'xhead' + j">X<sub>{{ j }}</sub></th>
       <th>Y(fx)</th>
       <th>Delete</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(point, i) in points" :key="i">
       <td v-for="(xj, j) in point.features" :key="'x' + i + j">
        <input type="number" v-model.number="point.features[j]" step="any" />
       </td>
       <td><input type="number" v-model.number="point.y" step="any" /></td>
       <td><button @click="removePoint(i)" class="delete-btn">×</button></td>
      </tr>
     </tbody>
    </table>
   </div>
   <button @click="addPoint" class="add-btn">+ Add Point</button>

   <div class="input-section">
    <label>Decimal places:</label>
    <input type="number" v-model.number="decimal" min="0" max="10" />

    <label>Target x:</label>
    <div class="target-x-row">
     <input
      v-for="j in numVars"
      :key="'tx' + j"
      type="number"
      v-model.number="targetX[j - 1]"
      step="any"
      :placeholder="'X' + j"
     />
    </div>
   </div>

   <div class="input-section">
    <label>Method:</label>
    <select v-model="method">
     <option value="linear">Multiple Linear Regression</option>
     <option value="polynomial">Multiple Polynomial Regression</option>
    </select>

    <div v-if="method === 'polynomial'" class="poly-degree">
     <label>Degree:</label>
     <input type="number" v-model.number="degree" min="2" max="4" />
    </div>
   </div>

   <div class="method-description">
    <p v-if="method === 'linear'">Fit: y = a<sub>0</sub> + a<sub>1</sub>x<sub>1</sub> + a<sub>2</sub>x<sub>2</sub> + ...</p>
    <p v-else>Polynomial expansion of features</p>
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
      f({{ targetX.join(", ") }}) = <b class="final-result">{{ result }}</b>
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
 name: "MultipleRegression",
 data() {
  return {
   numVars: 2,
   points: [
    { features: [0, 0], y: 1 },
    { features: [1, 0], y: 2 },
    { features: [0, 1], y: 2 },
    { features: [1, 1], y: 3 },
   ],
   targetX: [0.5, 0.5],
   method: "linear",
   degree: 2,
   decimal: 6,
   coeffs: [],
   equation: "",
   result: null,
   normalEquations: { A: [], B: [], coeffs: [] },
   summations: {},
   errorMessage: "",
  };
 },
 computed: {
  minPoints() {
   return this.numVars + 1;
  },
 },
 methods: {
  resetVars() {
   this.points.forEach((p) => {
    p.features = Array(this.numVars).fill(0);
   });
   this.targetX = Array(this.numVars).fill(0);
  },
  addPoint() {
   this.points.push({ features: Array(this.numVars).fill(0), y: 0 });
  },
  removePoint(i) {
   this.points.splice(i, 1);
  },
  reset() {
   this.points = [
    { features: [0, 0], y: 1 },
    { features: [1, 0], y: 2 },
    { features: [0, 1], y: 2 },
    { features: [1, 1], y: 3 },
   ];
   this.targetX = Array(this.numVars).fill(0.5);
   this.result = null;
   this.coeffs = [];
   this.equation = "";
   this.normalEquations = { A: [], B: [], coeffs: [] };
   this.summations = {};
   this.errorMessage = "";
  },

  buildDesignMatrix(points, degree) {
   const X = [];
   const y = [];
   for (let p of points) {
    let row = [1];
    if (degree === 1) {
     row.push(...p.features);
    } else {
     row.push(...this.expandFeatures(p.features, degree));
    }
    X.push(row);
    y.push(p.y);
   }
   return { X, y };
  },

  expandFeatures(features, degree) {
   const results = [];
   function generate(current, start, degLeft) {
    if (degLeft === 0) {
     if (current.length > 0) {
      const value = current.reduce((prod, [idx, pow]) => prod * Math.pow(features[idx], pow), 1);
      results.push(value);
     }
     return;
    }
    for (let i = start; i < features.length; i++) {
     for (let p = 1; p <= degLeft; p++) {
      generate([...current, [i, p]], i, degLeft - p);
     }
    }
   }
   for (let d = 1; d <= degree; d++) {
    generate([], 0, d);
   }
   return results;
  },

  calculate() {
   this.errorMessage = "";
   this.result = null;

   if (this.points.length < this.minPoints) {
    this.errorMessage = `Need at least ${this.minPoints} points`;
    return;
   }

   try {
    const { X, y } = this.buildDesignMatrix(this.points, this.method === "linear" ? 1 : this.degree);
    const Xt = this.transpose(X);
    const XtX = this.multiply(Xt, X);
    const Xty = this.multiplyVec(Xt, y);

    this.normalEquations.A = XtX.map((r) => r.map((v) => v.toFixed(this.decimal)));
    this.normalEquations.B = Xty.map((v) => v.toFixed(this.decimal));
    this.normalEquations.coeffs = Array.from({ length: XtX.length }, (_, i) => "a" + i);

    this.coeffs = this.solveLinear(XtX, Xty);
    
    if (this.coeffs.some(c => isNaN(c) || !isFinite(c))) {
     this.errorMessage = "Failed to solve system. Matrix may be singular.";
     return;
    }

    this.equation = this.formatEquation(this.coeffs);

    const targetRow = [
     1,
     ...(this.method === "linear" ? this.targetX : this.expandFeatures(this.targetX, this.degree)),
    ];
    const yPred = this.coeffs.reduce((s, c, i) => s + c * targetRow[i], 0);
    this.result = yPred.toFixed(this.decimal);

    let sums = {};
    sums["n"] = this.points.length.toFixed(0);
    sums["Σy"] = this.points.reduce((s, p) => s + p.y, 0).toFixed(this.decimal);

    for (let j = 0; j < this.numVars; j++) {
     sums[`Σx${j + 1}`] = this.points.reduce((s, p) => s + p.features[j], 0).toFixed(this.decimal);
     sums[`Σx${j + 1}²`] = this.points.reduce((s, p) => s + p.features[j] ** 2, 0).toFixed(this.decimal);
     sums[`Σx${j + 1}y`] = this.points.reduce((s, p) => s + p.features[j] * p.y, 0).toFixed(this.decimal);
    }

    if (this.method === "polynomial") {
     for (let i = 0; i < this.numVars; i++) {
      for (let j = i + 1; j < this.numVars; j++) {
       sums[`Σx${i + 1}x${j + 1}`] = this.points
        .reduce((s, p) => s + p.features[i] * p.features[j], 0)
        .toFixed(this.decimal);
      }
     }
    }

    this.summations = sums;
   } catch (error) {
    this.errorMessage = "Calculation error: " + error.message;
   }
  },

  transpose(M) {
   return M[0].map((_, j) => M.map((row) => row[j]));
  },
  multiply(A, B) {
   const res = Array(A.length).fill(0).map(() => Array(B[0].length).fill(0));
   for (let i = 0; i < A.length; i++)
    for (let j = 0; j < B[0].length; j++)
     for (let k = 0; k < B.length; k++) res[i][j] += A[i][k] * B[k][j];
   return res;
  },
  multiplyVec(A, v) {
   return A.map((row) => row.reduce((s, x, i) => s + x * v[i], 0));
  },
  solveLinear(A, B) {
   const n = A.length;
   A = A.map((r) => r.slice());
   B = B.slice();
   for (let i = 0; i < n; i++) {
    let maxRow = i;
    for (let k = i + 1; k < n; k++)
     if (Math.abs(A[k][i]) > Math.abs(A[maxRow][i])) maxRow = k;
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
  formatEquation(coeffs) {
   return "y = " + coeffs.map((c, i) => `${c >= 0 && i > 0 ? "+ " : ""}${c.toFixed(this.decimal)} * a${i}`).join(" ");
  },
 },
};
</script>

<style scoped>
.multiple-regression-page {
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

.form-group {
 display: flex;
 gap: 15px;
 align-items: center;
 margin-bottom: 20px;
}

h3 {
 color: #bb86fc;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

.table-wrapper {
 overflow-x: auto;
 margin-bottom: 15px;
}

.input-table {
 width: max-content;
 min-width: 100%;
 border-collapse: collapse;
}

.input-table th,
.input-table td {
 border: 1px solid #4a4a4a;
 padding: 8px;
 text-align: center;
 min-width: 80px;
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

.target-x-row {
 display: flex;
 flex-wrap: wrap;
 gap: 8px;
}

.target-x-row input {
 flex: 1 1 80px;
 min-width: 70px;
 max-width: 120px;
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

.result-container, .steps-container {
 margin-top: 25px;
 padding: 20px;
 border: 1px solid #6200ee;
 border-radius: 8px;
 background-color: #3f3f3f;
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

.left-bracket, .right-bracket {
 transform: scaleY(1.4);
}

.left-brace, .right-brace {
 font-size: 3.2em;
 line-height: 0.9;
}

.equals {
 font-size: 1.5em;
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