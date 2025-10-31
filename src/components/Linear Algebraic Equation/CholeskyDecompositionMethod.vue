<template>
 <div class="cholesky-page">
  <h1>Cholesky Decomposition Method</h1>

  <div id="cholesky-container">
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
    <button class="calculate-btn" @click="choleskyDecomposition">
     Calculate
    </button>
   </div>

   <div v-if="errorMessage" class="result-container error-message">
    <h3>Error:</h3>
    <p class="result-value">{{ errorMessage }}</p>
   </div>

   <div v-if="L.length > 0" class="steps-container result-matrix-container">
    <h3>Lower Triangular Matrix (L):</h3>
    <table class="result-matrix">
     <tr v-for="(row, i) in L" :key="i">
      <td v-for="(val, j) in row" :key="j">
       {{ val.toFixed(6) }}
      </td>
     </tr>
    </table>
    
    <h3>Upper Triangular Matrix (Lᵀ):</h3>
    <table class="result-matrix">
     <tr v-for="(row, i) in LT" :key="i">
      <td v-for="(val, j) in row" :key="j">
       {{ val.toFixed(6) }}
      </td>
     </tr>
    </table>
   </div>

   <div v-if="Y.length > 0" class="steps-container result-vector-container">
    <h3>Forward Substitution (L·Y = B):</h3>
    <table class="result-vector">
     <thead>
      <tr>
       <th>Variable</th>
       <th>Result</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(val, i) in Y" :key="i">
       <td>y{{ i + 1 }}</td>
       <td class="result-value">{{ val.toFixed(6) }}</td>
      </tr>
     </tbody>
    </table>
   </div>

   <div v-if="X.length > 0" class="steps-container result-vector-container">
    <h3>Final Solution (Lᵀ·X = Y):</h3>
    <table class="result-vector">
     <thead>
      <tr>
       <th>Variable</th>
       <th>Result</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(val, i) in X" :key="i">
       <td>x{{ i + 1 }}</td>
       <td class="result-value">{{ val.toFixed(6) }}</td>
      </tr>
     </tbody>
    </table>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "CholeskyDecomposition",
 data() {
  return {
   n: 3,
   A: [],
   B: [],
   L: [],
   LT: [],
   Y: [],
   X: [],
   errorMessage: "",
  };
 },
  mounted() {
    this.initMatrix();
  },
 methods: {
  initMatrix() {
   if (this.n < 2 || this.n > 8) {
    this.errorMessage = "Matrix size n must be between 2 and 8.";
    this.n = 3;
    return;
   }
   // Initialize with example values for a 3x3 symmetric positive definite matrix
   this.A = [
     [4, 12, -16],
     [12, 37, -43],
     [-16, -43, 98]
   ];
   this.B = [1, 2, 3];
   this.L = [];
   this.LT = [];
   this.Y = [];
   this.X = [];
   this.errorMessage = "";
  },
  choleskyDecomposition() {
   this.errorMessage = "";
   const n = this.n;
   let A = this.A.map((row) => [...row]);
      
      // Basic check for empty or invalid input
      if (A.length === 0 || A.some(row => row.some(val => isNaN(val)))) {
          this.errorMessage = "Please input valid numerical values for all matrix elements.";
          return;
      }

   // Create empty L matrix
   let L = Array.from({ length: n }, () => Array(n).fill(0));

   // Calculate Cholesky Decomposition
   for (let i = 0; i < n; i++) {
    for (let j = 0; j <= i; j++) {
     let sum = 0;
     for (let k = 0; k < j; k++) {
      sum += L[i][k] * L[j][k];
     }
     if (i === j) {
      let val = A[i][i] - sum;
      if (val <= 1e-10) { // Check for non-positive definite
       this.errorMessage = "Matrix must be Symmetric and Positive Definite for Cholesky Decomposition (A[i][i] - sum must be > 0).";
       this.L = []; this.LT = []; this.Y = []; this.X = [];
       return;
      }
      L[i][j] = Math.sqrt(val);
     } else {
      if (L[j][j] === 0) {
          this.errorMessage = "Division by zero encountered. Check matrix validity.";
          return;
      }
      L[i][j] = (A[i][j] - sum) / L[j][j];
     }
    }
   }

   // Calculate Lᵀ (Transpose of L)
   let LT = Array.from({ length: n }, (_, i) =>
    Array.from({ length: n }, (_, j) => L[j][i])
   );

   this.L = L;
   this.LT = LT;

   // Forward Substitution: L·Y = B (solve for Y)
   let Y = Array(n).fill(0);
   for (let i = 0; i < n; i++) {
    let sum = 0;
    for (let j = 0; j < i; j++) {
     sum += L[i][j] * Y[j];
    }
    Y[i] = (this.B[i] - sum) / L[i][i];
   }
   this.Y = Y;

   // Backward Substitution: Lᵀ·X = Y (solve for X)
   let X = Array(n).fill(0);
   for (let i = n - 1; i >= 0; i--) {
    let sum = 0;
    for (let j = i + 1; j < n; j++) {
     sum += LT[i][j] * X[j];
    }
    X[i] = (Y[i] - sum) / LT[i][i];
   }
   this.X = X;
  },
 },
};
</script>

<style scoped>
.cholesky-page {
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

#cholesky-container {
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

/* Matrix Input Styling */
.matrix-section h3 {
 color: #bb86fc;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

.matrix-grid {
 display: flex;
 gap: 20px;
 align-items: center;
 overflow-x: auto;
 padding-bottom: 10px;
 margin-bottom: 25px;
}

.matrix input {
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
 margin-left: 10px;
}

.vector input {
 width: 70px;
 padding: 8px;
 border: 1px solid #4a4a4a;
 background-color: #3f3f3f;
 color: #ffffff;
 text-align: center;
 border-radius: 4px;
}

/* Result Styling */
.steps-container {
 margin-top: 25px;
 padding: 20px;
 border: 1px solid #6200ee;
 border-radius: 8px;
 background-color: #3f3f3f;
}

.steps-container h3 {
 color: #bb86fc;
 margin-top: 0;
 margin-bottom: 15px;
 font-size: 1.2rem;
}

.result-matrix, .result-vector {
 width: 100%;
 border-collapse: collapse;
 margin-top: 15px;
}

.result-matrix td {
 border: 1px solid #4a4a4a;
 padding: 12px;
 text-align: center;
 color: #ffffff;
 font-weight: bold;
 background-color: #2c2c2c;
 font-size: 0.95rem;
}

.result-vector th,
.result-vector td {
 border: 1px solid #4a4a4a;
 padding: 12px;
 text-align: center;
 color: #ffffff;
}

.result-vector th {
 background-color: #6200ee;
 color: #ffffff;
 font-weight: 600;
}

.result-vector tbody tr {
 background-color: #2c2c2c;
}

.result-vector tbody tr:nth-child(even) {
 background-color: #3a3a3a;
}

.result-value {
 color: #4caf50;
 font-weight: bold;
}

.error-message {
  border-color: #f44336;
  background-color: #3f1f1f;
}

.error-message h3 {
  color: #f44336;
}
</style>