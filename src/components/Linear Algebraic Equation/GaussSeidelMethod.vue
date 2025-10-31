<template>
 <div class="gs-page">
  <h1>Gauss-Seidel Iteration Method</h1>
  <div id="gs-container">
   <div class="form-group">
    <label>Matrix size (n):</label>
    <div class="inline-input">
     <input type="number" v-model.number="n" min="2" max="8" />
     <button @click="initMatrix" class="calculate-btn init-btn">Create Matrix</button>
    </div>
   </div>

   <div v-if="A.length > 0" class="matrix-section">
    <h3>Enter the values of Matrix A and Vector B:</h3>

    <div class="matrix-grid">
     <table class="matrix">
      <tr v-for="(row, i) in A" :key="i">
       <td v-for="(val, j) in row" :key="j">
        <input type="number" v-model.number="A[i][j]" />
       </td>
      </tr>
     </table>
     <div class="vector">
      <div v-for="(val, i) in B" :key="i">
       <input type="number" v-model.number="B[i]" :placeholder="'b'+(i+1)" />
      </div>
     </div>
    </div>

    <div class="x0-row">
     <h3 class="x0-label">Initial Solution (X<sub>0</sub>):</h3>
     <div class="x0-inputs">
      <div v-for="(val, i) in X0" :key="'x0' + i" class="x0-cell">
       <span class="x0-index">x<sub>{{ i + 1 }}</sub></span>
       <input type="number" v-model.number="X0[i]" />
      </div>
     </div>
    </div>

    <div class="button-row">
     <button class="calculate-btn" @click="gaussSeidel">
      Calculate
     </button>
     <button class="reset-btn" @click="resetInputs">
      Reset
     </button>
    </div>
   </div>

   <div v-if="result.length > 0 || errorMessage" class="result-container">
    <h3>Final Result:</h3>
    <p v-if="errorMessage" class="result-value error-message">
     <b>Error:</b> {{ errorMessage }}
    </p>
    <div v-else>
     <p class="result-value" v-for="(val, i) in result" :key="'res' + i">
      x<sub>{{ i + 1 }}</sub> = <b class="final-result">{{ val.toFixed(8) }}</b>
     </p>
    </div>
   </div>

   <div v-if="iterations.length > 0 && !errorMessage" class="steps-container iteration-table">
    <h3>The Iteration Table:</h3>

    <div class="gs-formulas">
     <p><b>Gauss-Seidel Formula:</b> Uses updated values immediately as they are computed</p>
     <div class="formula-block">
      <div class="math">x<sub>i</sub><sup>(k+1)</sup> = (b<sub>i</sub> - &Sigma;<sub>j&lt;i</sub> a<sub>ij</sub>x<sub>j</sub><sup>(k+1)</sup> - &Sigma;<sub>j&gt;i</sub> a<sub>ij</sub>x<sub>j</sub><sup>(k)</sup>) / a<sub>ii</sub></div>
      <div class="math">Stop when error &lt; tolerance</div>
     </div>
    </div>

    <table class="result-matrix">
     <thead>
      <tr>
       <th>Round</th>
       <th v-for="i in n" :key="'x' + i">x<sub>{{ i }}</sub></th>
       <th>Error (%)</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(it, idx) in iterations" :key="idx">
       <td>{{ idx + 1 }}</td>
       <td v-for="x in it.x" :key="x" class="result-value">{{ x.toFixed(8) }}</td>
       <td>
        <span v-if="it.error !== null" class="result-value">{{ it.error.toFixed(8) }}</span>
        <span v-else>N/A</span>
       </td>
      </tr>
     </tbody>
    </table>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "GaussSeidelMethod",
 data() {
  return {
   n: 2,
   A: [],
   B: [],
   X0: [],
   iterations: [],
   result: [],
   maxIter: 50,
   epsilon: 0.00001,
   errorMessage: "",
  };
 },
 methods: {
  initMatrix() {
   if (this.n < 2 || this.n > 8) {
    alert("Matrix size n must be between 2 and 8.");
    this.n = 2;
    return;
   }

   const defaultA = [
    [5, 1],
    [1, 4]
   ];
   const defaultB = [6, 5];
   const defaultX0 = [0, 0];
   
   const newA = Array.from({ length: this.n }, (_, i) => 
    Array.from({ length: this.n }, (_, j) => defaultA[i]?.[j] ?? 0)
   );

   this.A = newA;
   this.B = Array.from({ length: this.n }, (_, i) => defaultB[i] ?? 0);
   this.X0 = Array.from({ length: this.n }, (_, i) => defaultX0[i] ?? 0);
   this.iterations = [];
   this.result = [];
   this.errorMessage = "";
  },
  resetInputs() {
   this.n = 2;
   this.initMatrix();
  },
  gaussSeidel() {
   this.iterations = [];
   this.result = [];
   this.errorMessage = "";

   if (this.A.some(row => row.some(val => isNaN(val))) || this.B.some(isNaN) || this.X0.some(isNaN)) {
    this.errorMessage = "Please ensure all matrix and vector values are valid numbers.";
    return;
   }

   const n = this.n;
   const A = this.A.map((row) => [...row]);
   const B = [...this.B];
   let X = [...this.X0];
   let error = null;

   for (let iter = 0; iter < this.maxIter; iter++) {
    let X_old = [...X];

    for (let i = 0; i < n; i++) {
     if (Math.abs(A[i][i]) < 1e-10) {
      this.errorMessage = `Division by zero detected at diagonal element A[${i}][${i}].`;
      return;
     }

     let sum = 0;
     for (let j = 0; j < n; j++) {
      if (j !== i) sum += A[i][j] * X[j];
     }
     X[i] = (B[i] - sum) / A[i][i];

     if (isNaN(X[i]) || !isFinite(X[i])) {
      this.errorMessage = `Calculation diverged at iteration ${iter + 1}, variable x${i + 1}.`;
      return;
     }
    }

    error = Math.max(
     ...X.map((xi, i) => Math.abs((xi - X_old[i]) / (xi || 1)) * 100)
    );

    this.iterations.push({
     x: [...X],
     error: iter === 0 ? null : error,
    });

    if (error < this.epsilon) break;
   }

   this.result = [...X];
   if (error >= this.epsilon) {
    this.errorMessage = `Did not converge after ${this.maxIter} iterations. Final error: ${error.toExponential(2)}%.`;
   }
  },
 },
 mounted() {
  this.initMatrix();
 },
};
</script>

<style scoped>
.gs-page {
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

#gs-container {
 max-width: 900px;
 margin: 0 auto;
 padding: 25px;
 border-radius: 10px;
 background-color: #2c2c2c;
 box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
}

.form-group {
 display: flex;
 flex-direction: column;
 margin-bottom: 18px;
}

label {
 font-weight: 600;
 margin-bottom: 8px;
 color: #bb86fc;
 font-size: 0.95rem;
}

.inline-input {
 display: flex;
 gap: 15px;
 align-items: center;
}

input[type="number"] {
 padding: 12px 14px;
 border: 1px solid #6200ee;
 border-radius: 6px;
 background-color: #3f3f3f;
 color: #ffffff;
 font-size: 0.95rem;
 transition: all 0.2s;
 width: 80px;
 text-align: center;
}

input[type="number"]:focus {
 outline: none;
 border-color: #bb86fc;
 background-color: #4a4a4a;
 box-shadow: 0 0 0 2px rgba(187, 134, 252, 0.2);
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

.calculate-btn:hover {
 background-color: #bb86fc;
 color: #1a1a1a;
 transform: translateY(-2px);
 box-shadow: 0 4px 12px rgba(187, 134, 252, 0.4);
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
 box-shadow: 0 4px 12px rgba(160, 160, 160, 0.4);
}

.matrix-section h3 {
 color: #bb86fc;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

.matrix-grid {
 display: flex;
 gap: 20px;
 align-items: flex-start;
 overflow-x: auto;
 padding-bottom: 10px;
 margin-bottom: 20px;
}

.matrix input,
.vector input {
 width: 70px;
 padding: 8px;
 border: 1px solid #4a4a4a;
 background-color: #3f3f3f;
 color: #ffffff;
 text-align: center;
 border-radius: 4px;
}

.matrix td {
 padding: 4px;
 border: none;
}

.vector {
 display: flex;
 flex-direction: column;
 gap: 4px;
 margin-top: 10px;
}

.x0-row {
 margin-bottom: 25px;
 padding-top: 10px;
 border-top: 1px solid #3f3f3f;
}

.x0-label {
 color: #bb86fc;
 margin-bottom: 10px;
 font-size: 1.2rem;
}

.x0-inputs {
 display: flex;
 gap: 10px;
 flex-wrap: wrap;
}

.x0-cell {
 display: flex;
 flex-direction: column;
 align-items: center;
 color: #ffffff;
 font-size: 0.9rem;
}

.x0-cell input {
 margin-top: 4px;
}

.button-row {
 display: grid;
 grid-template-columns: 1fr 1fr;
 gap: 15px;
 margin-top: 20px;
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

.gs-formulas p, .gs-formulas b, .gs-formulas div {
 color: #b7adad;
 font-size: 0.95rem;
 line-height: 1.6;
}

.gs-formulas b {
 color: #bb86fc;
}

.formula-block {
 padding: 10px 15px;
 background-color: #2c2c2c;
 border-radius: 4px;
 border-left: 3px solid #6200ee;
 font-family: 'Courier New', monospace;
 margin-top: 10px;
}

.iteration-table {
 overflow-x: auto;
}

.result-matrix {
 width: 100%;
 border-collapse: collapse;
 margin-top: 15px;
}

.result-matrix th,
.result-matrix td {
 border: 1px solid #4a4a4a;
 padding: 12px;
 text-align: center;
 color: #ffffff;
}

.result-matrix th {
 background-color: #6200ee;
 color: #ffffff;
 font-weight: 600;
}

.result-matrix tbody tr {
 background-color: #2c2c2c;
}

.result-matrix tbody tr:nth-child(even) {
 background-color: #3a3a3a;
}

.result-matrix td {
 font-size: 0.95rem;
}
</style>