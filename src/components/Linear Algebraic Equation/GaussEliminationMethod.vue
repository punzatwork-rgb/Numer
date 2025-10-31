<template>
 <div class="gauss-page">
  <h1>Gauss Elimination Method</h1>
  <div id="gauss-container">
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
     <button class="calculate-btn" @click="gaussElimination">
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

   <div v-if="steps.length > 0 && !errorMessage" class="steps-container">
    <h3>Matrix Transformation Steps:</h3>

    <div class="gauss-formulas">
     <p><b>Forward Elimination:</b> Transform matrix to upper triangular form</p>
     <p><b>Back Substitution:</b> Solve for x from bottom to top</p>
    </div>

    <div v-for="(step, index) in steps" :key="index" class="step-matrix">
     <h4>{{ step.description }}</h4>
     <table class="display-matrix">
      <tr v-for="(row, i) in step.matrix" :key="i">
       <td v-for="(val, j) in row" :key="j">
        {{ val.toFixed(4) }}
       </td>
      </tr>
     </table>
    </div>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "GaussEliminationMethod",
 data() {
  return {
   n: 2,
   A: [],
   B: [],
   result: [],
   steps: [],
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
   this.steps = [];
   this.errorMessage = "";
  },
  resetInputs() {
   this.n = 2;
   this.initMatrix();
  },
  snapshotMatrix(a, b) {
   return a.map((row, i) => [...row, b[i]]);
  },
  gaussElimination() {
   this.steps = [];
   this.result = [];
   this.errorMessage = "";

   if (this.A.some(row => row.some(val => isNaN(val))) || this.B.some(isNaN)) {
    this.errorMessage = "Please ensure all matrix and vector values are valid numbers.";
    return;
   }

   const n = this.n;
   let a = this.A.map((row) => [...row]);
   let b = [...this.B];

   this.steps.push({
    matrix: this.snapshotMatrix(a, b),
    description: "Initial Augmented Matrix [A|B]",
   });

   for (let i = 0; i < n; i++) {
    let maxRow = i;
    for (let k = i + 1; k < n; k++) {
     if (Math.abs(a[k][i]) > Math.abs(a[maxRow][i])) {
      maxRow = k;
     }
    }

    if (maxRow !== i) {
     [a[i], a[maxRow]] = [a[maxRow], a[i]];
     [b[i], b[maxRow]] = [b[maxRow], b[i]];
     this.steps.push({
      matrix: this.snapshotMatrix(a, b),
      description: `Swap R${i + 1} <-> R${maxRow + 1}`,
     });
    }

    if (Math.abs(a[i][i]) < 1e-10) {
     this.errorMessage = "Zero pivot encountered. The system may have no unique solution.";
     return;
    }

    for (let k = i + 1; k < n; k++) {
     const factor = a[k][i] / a[i][i];
     let description = "";

     if (factor < 0) {
      description = `R${k + 1} + ${Math.abs(factor).toFixed(4)} * R${i + 1}`;
     } else {
      description = `R${k + 1} - ${factor.toFixed(4)} * R${i + 1}`;
     }

     for (let j = i; j < n; j++) {
      a[k][j] -= factor * a[i][j];
     }
     b[k] -= factor * b[i];

     this.steps.push({
      matrix: this.snapshotMatrix(a, b),
      description: description,
     });
    }
   }

   let x = Array(n).fill(0);
   for (let i = n - 1; i >= 0; i--) {
    let sum = b[i];
    for (let j = i + 1; j < n; j++) {
     sum -= a[i][j] * x[j];
    }
    x[i] = sum / a[i][i];
    
    if (isNaN(x[i]) || !isFinite(x[i])) {
     this.errorMessage = "Calculation resulted in invalid values (NaN or Infinity).";
     this.result = [];
     return;
    }
   }

   this.result = x;
  },
 },
 mounted() {
  this.initMatrix();
 },
};
</script>

<style scoped>
.gauss-page {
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

#gauss-container {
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

.gauss-formulas p, .gauss-formulas b {
 color: #b7adad;
 font-size: 0.95rem;
 line-height: 1.6;
 margin: 5px 0;
}

.gauss-formulas b {
 color: #bb86fc;
}

.step-matrix {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
}

.step-matrix h4 {
 color: #bb86fc;
 margin-top: 0;
 margin-bottom: 15px;
 text-align: center;
 font-size: 1rem;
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
</style>