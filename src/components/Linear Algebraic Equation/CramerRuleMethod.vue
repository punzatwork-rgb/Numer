<template>
 <div class="cramer-page">
  <h1>Cramer's Rule Method</h1>
  <div id="cramer-container">
   <div class="form-group">
    <label>Matrix size (n):</label>
    <div class="inline-input">
     <input type="number" v-model.number="n" min="2" max="10" />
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
     <button class="calculate-btn" @click="calculateCramer">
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

   <div v-if="result.length > 0 && !errorMessage" class="steps-container">
    <h3>Calculation Details:</h3>

    <div class="cramer-formulas">
     <p><b>Cramer's Rule Formula:</b></p>
     <div class="formula-block">
      <div class="math">x<sub>i</sub> = det(A<sub>i</sub>) / det(A)</div>
      <div class="math">where A<sub>i</sub> is matrix A with column i replaced by vector b</div>
     </div>
    </div>

    <div class="det-display">
     <p><b>det(A)</b> = {{ detA.toFixed(8) }}</p>
    </div>

    <div v-for="(matrix, i) in AiMatrices" :key="'Ai-' + i" class="matrix-display">
     <h4>Matrix A<sub>{{ i + 1 }}</sub></h4>
     <table class="display-matrix">
      <tr v-for="(row, rowIndex) in matrix" :key="rowIndex">
       <td v-for="(val, colIndex) in row" :key="colIndex">
        {{ val.toFixed(4) }}
       </td>
      </tr>
     </table>
     <p class="det-value">det(A<sub>{{ i + 1 }}</sub>) = {{ detAiList[i].toFixed(8) }}</p>
    </div>

    <table class="result-matrix">
     <thead>
      <tr>
       <th>Variable</th>
       <th>det(A<sub>i</sub>)</th>
       <th>det(A)</th>
       <th>Value</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(x, i) in result" :key="i">
       <td>x<sub>{{ i + 1 }}</sub></td>
       <td>{{ detAiList[i].toFixed(8) }}</td>
       <td>{{ detA.toFixed(8) }}</td>
       <td class="result-value">{{ x.toFixed(8) }}</td>
      </tr>
     </tbody>
    </table>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "CramerRuleMethod",
 data() {
  return {
   n: 2,
   A: [],
   B: [],
   result: [],
   detA: 0,
   detAiList: [],
   AiMatrices: [],
   errorMessage: "",
  };
 },
 methods: {
  initMatrix() {
   if (this.n < 2 || this.n > 10) {
    alert("Matrix size n must be between 2 and 10.");
    this.n = 2;
    return;
   }
   
   const defaultA = [
    [2, 1],
    [1, 3]
   ];
   const defaultB = [5, 8];
   
   const newA = Array.from({ length: this.n }, (_, i) => 
    Array.from({ length: this.n }, (_, j) => defaultA[i]?.[j] ?? 0)
   );

   this.A = newA;
   this.B = Array.from({ length: this.n }, (_, i) => defaultB[i] ?? 0);
   this.result = [];
   this.detA = 0;
   this.detAiList = [];
   this.AiMatrices = [];
   this.errorMessage = "";
  },
  resetInputs() {
   this.n = 2;
   this.initMatrix();
  },
  determinant(matrix) {
   const n = matrix.length;
   if (n === 1) return matrix[0][0];
   if (n === 2)
    return matrix[0][0] * matrix[1][1] - matrix[0][1] * matrix[1][0];

   let det = 0;
   for (let j = 0; j < n; j++) {
    const subMatrix = matrix
     .slice(1)
     .map((row) => row.filter((_, colIndex) => colIndex !== j));
    det +=
     (j % 2 === 0 ? 1 : -1) * matrix[0][j] * this.determinant(subMatrix);
   }
   return det;
  },
  calculateCramer() {
   this.result = [];
   this.detA = 0;
   this.detAiList = [];
   this.AiMatrices = [];
   this.errorMessage = "";

   if (this.A.some(row => row.some(val => isNaN(val))) || this.B.some(isNaN)) {
    this.errorMessage = "Please ensure all matrix and vector values are valid numbers.";
    return;
   }

   this.detA = this.determinant(this.A);
   
   if (Math.abs(this.detA) < 1e-10) {
    this.errorMessage = "det(A) = 0. The system has no unique solution (either no solution or infinitely many solutions).";
    return;
   }

   for (let i = 0; i < this.n; i++) {
    let Ai = this.A.map((row) => [...row]);
    
    for (let row = 0; row < this.n; row++) {
     Ai[row][i] = this.B[row];
    }

    this.AiMatrices.push(Ai);

    const detAi = this.determinant(Ai);
    this.detAiList.push(detAi);

    const xi = detAi / this.detA;
    
    if (isNaN(xi) || !isFinite(xi)) {
     this.errorMessage = "Calculation resulted in invalid values (NaN or Infinity).";
     this.result = [];
     this.detAiList = [];
     this.AiMatrices = [];
     return;
    }
    
    this.result.push(xi);
   }
  },
 },
 mounted() {
  this.initMatrix();
 },
};
</script>

<style scoped>
.cramer-page {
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

#cramer-container {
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

.cramer-formulas p, .cramer-formulas b, .cramer-formulas div {
 color: #b7adad;
 font-size: 0.95rem;
 line-height: 1.6;
}

.cramer-formulas b {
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

.det-display {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #4caf50;
}

.det-display p {
 color: #4caf50;
 font-size: 1.1rem;
 font-weight: bold;
 margin: 0;
}

.matrix-display {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border: 1px solid #4a4a4a;
 border-radius: 6px;
}

.matrix-display h4 {
 color: #bb86fc;
 margin-top: 0;
 margin-bottom: 15px;
 text-align: center;
 font-size: 1.1rem;
}

.display-matrix {
 width: auto;
 margin: 0 auto 10px auto;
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

.det-value {
 color: #4caf50;
 font-weight: bold;
 text-align: center;
 margin-top: 10px;
 font-size: 0.95rem;
}

.result-matrix {
 width: 100%;
 border-collapse: collapse;
 margin-top: 20px;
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