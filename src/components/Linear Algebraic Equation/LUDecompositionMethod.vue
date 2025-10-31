<template>
 <div class="lu-page">
  <h1>LU Decomposition Method</h1>
  <div id="lu-container">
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

    <div class="button-row">
     <button class="calculate-btn" @click="luDecomposition">
      Calculate
     </button>
     <button class="reset-btn" @click="resetInputs">
      Reset
     </button>
    </div>
   </div>

   <div v-if="X.length > 0 || errorMessage" class="result-container">
    <h3>Final Result:</h3>
    <p v-if="errorMessage" class="result-value error-message">
     <b>Error:</b> {{ errorMessage }}
    </p>
    <div v-else>
     <p class="result-value" v-for="(val, i) in X" :key="'res' + i">
      x<sub>{{ i + 1 }}</sub> = <b class="final-result">{{ val.toFixed(8) }}</b>
     </p>
    </div>
   </div>

   <div v-if="L.length > 0 && U.length > 0 && !errorMessage" class="steps-container">
    <h3>Decomposition Details:</h3>

    <div class="lu-formulas">
     <p><b>LU Decomposition:</b> A = L × U (Doolittle's method)</p>
     <div class="formula-block">
      <div class="math">L: Lower triangular matrix with 1s on diagonal</div>
      <div class="math">U: Upper triangular matrix</div>
      <div class="math">Solve: L·Y = B (forward), then U·X = Y (backward)</div>
     </div>
    </div>

    <div class="matrix-display">
     <h4>Lower Triangular Matrix (L):</h4>
     <table class="display-matrix">
      <tr v-for="(row, i) in L" :key="i">
       <td v-for="(val, j) in row" :key="j">
        {{ val.toFixed(4) }}
       </td>
      </tr>
     </table>
    </div>

    <div class="matrix-display">
     <h4>Upper Triangular Matrix (U):</h4>
     <table class="display-matrix">
      <tr v-for="(row, i) in U" :key="i">
       <td v-for="(val, j) in row" :key="j">
        {{ val.toFixed(4) }}
       </td>
      </tr>
     </table>
    </div>

    <div class="substitution-section">
     <h4>Forward Substitution (L·Y = B):</h4>
     <table class="result-matrix">
      <thead>
       <tr>
        <th>Variable</th>
        <th>Value</th>
       </tr>
      </thead>
      <tbody>
       <tr v-for="(val, i) in Y" :key="i">
        <td>y<sub>{{ i + 1 }}</sub></td>
        <td class="result-value">{{ val.toFixed(8) }}</td>
       </tr>
      </tbody>
     </table>
    </div>

    <div class="substitution-section">
     <h4>Backward Substitution (U·X = Y):</h4>
     <table class="result-matrix">
      <thead>
       <tr>
        <th>Variable</th>
        <th>Value</th>
       </tr>
      </thead>
      <tbody>
       <tr v-for="(val, i) in X" :key="i">
        <td>x<sub>{{ i + 1 }}</sub></td>
        <td class="result-value">{{ val.toFixed(8) }}</td>
       </tr>
      </tbody>
     </table>
    </div>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "LUDecompositionMethod",
 data() {
  return {
   n: 2,
   A: [],
   B: [],
   L: [],
   U: [],
   Y: [],
   X: [],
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
    [4, 3],
    [6, 3]
   ];
   const defaultB = [7, 9];
   
   const newA = Array.from({ length: this.n }, (_, i) => 
    Array.from({ length: this.n }, (_, j) => defaultA[i]?.[j] ?? 0)
   );

   this.A = newA;
   this.B = Array.from({ length: this.n }, (_, i) => defaultB[i] ?? 0);
   this.L = [];
   this.U = [];
   this.Y = [];
   this.X = [];
   this.errorMessage = "";
  },
  resetInputs() {
   this.n = 2;
   this.initMatrix();
  },
  luDecomposition() {
   this.L = [];
   this.U = [];
   this.Y = [];
   this.X = [];
   this.errorMessage = "";

   if (this.A.some(row => row.some(val => isNaN(val))) || this.B.some(isNaN)) {
    this.errorMessage = "Please ensure all matrix and vector values are valid numbers.";
    return;
   }

   const n = this.n;
   let A = this.A.map((row) => [...row]);

   let L = Array.from({ length: n }, () => Array(n).fill(0));
   let U = Array.from({ length: n }, () => Array(n).fill(0));

   for (let i = 0; i < n; i++) {
    for (let k = i; k < n; k++) {
     let sum = 0;
     for (let j = 0; j < i; j++) {
      sum += L[i][j] * U[j][k];
     }
     U[i][k] = A[i][k] - sum;
    }

    for (let k = i; k < n; k++) {
     if (i === k) {
      L[i][i] = 1;
     } else {
      let sum = 0;
      for (let j = 0; j < i; j++) {
       sum += L[k][j] * U[j][i];
      }
      if (Math.abs(U[i][i]) < 1e-10) {
       this.errorMessage = "Zero pivot encountered. Matrix cannot be decomposed using LU method.";
       return;
      }
      L[k][i] = (A[k][i] - sum) / U[i][i];
     }
    }
   }

   this.L = L;
   this.U = U;

   let Y = Array(n).fill(0);
   for (let i = 0; i < n; i++) {
    let sum = 0;
    for (let j = 0; j < i; j++) {
     sum += L[i][j] * Y[j];
    }
    Y[i] = this.B[i] - sum;
    
    if (isNaN(Y[i]) || !isFinite(Y[i])) {
     this.errorMessage = "Forward substitution resulted in invalid values.";
     return;
    }
   }
   this.Y = Y;

   let X = Array(n).fill(0);
   for (let i = n - 1; i >= 0; i--) {
    let sum = 0;
    for (let j = i + 1; j < n; j++) {
     sum += U[i][j] * X[j];
    }
    if (Math.abs(U[i][i]) < 1e-10) {
     this.errorMessage = "Zero diagonal in U. Cannot complete backward substitution.";
     return;
    }
    X[i] = (Y[i] - sum) / U[i][i];
    
    if (isNaN(X[i]) || !isFinite(X[i])) {
     this.errorMessage = "Backward substitution resulted in invalid values.";
     return;
    }
   }
   this.X = X;
  },
 },
 mounted() {
  this.initMatrix();
 },
};
</script>

<style scoped>
.lu-page {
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

#lu-container {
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

.lu-formulas p, .lu-formulas b, .lu-formulas div {
 color: #b7adad;
 font-size: 0.95rem;
 line-height: 1.6;
}

.lu-formulas b {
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

.matrix-display {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
}

.matrix-display h4,
.substitution-section h4 {
 color: #bb86fc;
 margin-top: 0;
 margin-bottom: 15px;
 text-align: center;
 font-size: 1.1rem;
}

.display-matrix {
 width: auto;
 margin: 0 auto;
 border-collapse: collapse;
}

.display-matrix td {
 padding: 8px 12px;
 border: 1px solid #4a4a4a;
 text-align: center;
 color: #ffffff;
 background-color: #3a3a3a;
 min-width: 60px;
}

.substitution-section {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #4caf50;
}

.result-matrix {
 width: 100%;
 border-collapse: collapse;
 margin-top: 10px;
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
</style>