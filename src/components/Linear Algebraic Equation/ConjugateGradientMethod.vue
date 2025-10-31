<template>
 <div class="cg-page">
  <h1>Conjugate Gradient Method</h1>
  <div id="cg-container">
   <div class="form-group">
    <label>Matrix size (n):</label>
    <div class="inline-input">
     <input type="number" v-model.number="n" min="2" max="8" />
     <button @click="initMatrix" class="calculate-btn init-btn">Create Matrix</button>
    </div>
   </div>

   <div v-if="A.length > 0" class="matrix-section">
    <h3>Enter the values of Matrix A (Symmetric) and Vector B:</h3>

    <div class="matrix-grid">
     <table class="matrix">
      <tr v-for="(row, i) in A" :key="i">
       <td v-for="(val, j) in row" :key="j">
        <input
         type="number"
         v-model.number="A[i][j]"
         @input="makeSymmetric(i, j)"
        />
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
     <h3 class="x0-label">Initial Solution (X₀):</h3>
     <div class="x0-inputs">
      <div v-for="(val, i) in X0" :key="'x0' + i" class="x0-cell">
       <span class="x0-index">x{{ i + 1 }}</span>
       <input type="number" v-model.number="X0[i]" />
      </div>
     </div>
    </div>

    <div class="button-row">
     <button class="calculate-btn" @click="conjugateGradient">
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
      x{{ i + 1 }} = <b class="final-result">{{ val.toFixed(8) }}</b>
     </p>
    </div>
   </div>

   <div v-if="iterations.length > 0 && !errorMessage" class="steps-container iteration-table">
    <h3>The Iteration Table:</h3>

    <div class="cg-formulas">
     <p><b>Assumptions:</b> A is symmetric positive definite (SPD)</p>
     <p><b>Initialization:</b> r<sub>0</sub> = b − A x<sub>0</sub>, p<sub>0</sub> = r<sub>0</sub></p>
     <p><b>Per-iteration (k = 0, 1, &hellip;):</b></p>
     <div class="formula-block">
      <div class="math">&alpha;<sub>k</sub> = (r<sub>k</sub><sup>T</sup> r<sub>k</sub>) / (p<sub>k</sub><sup>T</sup> A p<sub>k</sub>)</div>
      <div class="math">x<sub>k+1</sub> = x<sub>k</sub> + &alpha;<sub>k</sub> p<sub>k</sub></div>
      <div class="math">r<sub>k+1</sub> = r<sub>k</sub> − &alpha;<sub>k</sub> A p<sub>k</sub></div>
      <div class="math">&beta;<sub>k</sub> = (r<sub>k+1</sub><sup>T</sup> r<sub>k+1</sub>) / (r<sub>k</sub><sup>T</sup> r<sub>k</sub>)</div>
      <div class="math">p<sub>k+1</sub> = r<sub>k+1</sub> + &beta;<sub>k</sub> p<sub>k</sub></div>
      <div class="math">Stop when ||r<sub>k+1</sub>|| &lt; tolerance</div>
     </div>
    </div>

    <table class="result-matrix">
     <thead>
      <tr>
       <th>Round</th>
       <th v-for="i in n" :key="'x' + i">x<sub>{{ i }}</sub></th>
       <th>&alpha; (alpha)</th>
       <th>&beta; (beta)</th>
       <th v-for="i in n" :key="'r' + i">r<sub>{{ i }}</sub></th>
       <th>Residual Norm (||r||)</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(it, idx) in iterations" :key="idx">
       <td>{{ idx + 1 }}</td>
       <td v-for="x in it.x" :key="x" class="result-value">{{ x.toFixed(8) }}</td>
       <td>{{ it.alpha !== null ? it.alpha.toFixed(8) : "N/A" }}</td>
       <td>{{ it.beta !== null ? it.beta.toFixed(8) : "N/A" }}</td>
       <td v-for="r in it.r" :key="r">{{ r.toFixed(8) }}</td>
       <td>
        <span v-if="it.residualNorm === null">N/A</span>
        <span v-else class="result-value">{{ it.residualNorm.toFixed(8) }}</span>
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
 name: "ConjugateGradientMethod",
 data() {
  return {
   n: 2,
   A: [],
   B: [],
   X0: [],
   iterations: [],
   result: [],
   errorMessage: "",
   maxIter: 50,
   tolerance: 1e-6,
  };
 },
 methods: {
  dot(v1, v2) {
   return v1.reduce((acc, val, i) => acc + val * v2[i], 0);
  },
  matVecMult(A, v) {
   return A.map((row) => this.dot(row, v));
  },
  vecSub(v1, v2) {
   return v1.map((val, i) => val - v2[i]);
  },
  vecAdd(v1, v2) {
   return v1.map((val, i) => val + v2[i]);
  },
  vecScale(v, scalar) {
   return v.map((val) => val * scalar);
  },
  vecNorm(v) {
   return Math.sqrt(v.reduce((sum, val) => sum + val * val, 0));
  },
  isSymmetric(A) {
   for (let i = 0; i < A.length; i++) {
    for (let j = 0; j < A.length; j++) {
     if (A[i][j] !== A[j][i]) return false;
    }
   }
   return true;
  },
  initMatrix() {
   if (this.n < 2 || this.n > 8) {
    alert("Matrix size n must be between 2 and 8.");
    this.n = 2;
    return;
   }
   const defaultA = [
    [4, 1],
    [1, 3]
   ];
   const defaultB = [1, 2];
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
  makeSymmetric(i, j) {
   if (i !== j) {
    this.$set(this.A[j], i, this.A[i][j]);
   }
  },
  conjugateGradient() {
   this.iterations = [];
   this.result = [];
   this.errorMessage = "";
      
   if (this.A.length === 0 || this.A.some(row => row.some(val => isNaN(val))) || this.B.some(isNaN) || this.X0.some(isNaN)) {
    this.errorMessage = "Please ensure all matrix and vector values are valid numbers.";
    return;
   }
   if (!this.isSymmetric(this.A)) {
    this.errorMessage = "Matrix A must be symmetric (A[i][j] = A[j][i]).";
    return;
   }

   const A = this.A;
   const B = this.B;
   let x_k = [...this.X0];

   let Ax0 = this.matVecMult(A, x_k);
   let r_k = this.vecSub(B, Ax0);
   let p_k = [...r_k];

   let rs_old = this.dot(r_k, r_k);
   let residualNorm = this.vecNorm(r_k);

   this.iterations.push({
    x: [...x_k],
    residualNorm: residualNorm,
    alpha: null,
    beta: null,
    r: [...r_k],
   });
   
   if (residualNorm < this.tolerance) {
     this.result = x_k;
     return;
   }

   for (let k = 0; k < this.maxIter; k++) {
    let Ap_k = this.matVecMult(A, p_k);
    let denom = this.dot(p_k, Ap_k);
    
    if (Math.abs(denom) < 1e-15) {
     this.errorMessage = "Zero or near-zero denominator (pᵀ A p) detected. Matrix may not be positive definite.";
     return;
    }
    let alpha_k = rs_old / denom;

    let alpha_p_k = this.vecScale(p_k, alpha_k);
    x_k = this.vecAdd(x_k, alpha_p_k);

    let alpha_Ap_k = this.vecScale(Ap_k, alpha_k);
    r_k = this.vecSub(r_k, alpha_Ap_k);

    let rs_new = this.dot(r_k, r_k);
    residualNorm = this.vecNorm(r_k);

    if (x_k.some(x => isNaN(x) || !isFinite(x)) || residualNorm > 1e10) {
     this.errorMessage = "Calculation diverged (NaN/Infinity or large residual detected).";
     return;
    }

    let beta_k = rs_new / rs_old;
    if (rs_old === 0 && rs_new === 0) {
      beta_k = 0;
    }

    this.iterations.push({
     x: [...x_k],
     residualNorm: residualNorm,
     alpha: alpha_k,
     beta: beta_k,
     r: [...r_k],
    });
    
    if (residualNorm < this.tolerance) {
     break;
    }

    let beta_p_k = this.vecScale(p_k, beta_k);
    p_k = this.vecAdd(r_k, beta_p_k);
    rs_old = rs_new;
   }

   this.result = x_k;
   if (this.vecNorm(r_k) >= this.tolerance) {
    this.errorMessage = `Did not converge after ${this.maxIter} iterations. Residual Norm: ${this.vecNorm(r_k).toExponential(2)}.`;
   }
  },
 },
 mounted() {
  this.initMatrix();
 },
};
</script>

<style scoped>
.cg-page {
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

#cg-container {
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

/* Matrix Input Styling */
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

/* Result Styling */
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

.cg-formulas p, .cg-formulas b, .cg-formulas div {
 color: #b7adad; 
 font-size: 0.95rem;
 line-height: 1.6;
}
.cg-formulas b {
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

.result-matrix, .result-vector {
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