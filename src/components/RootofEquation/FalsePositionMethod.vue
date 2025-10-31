<template>
<div class="false-position-page">
 <h1>False-Position Method</h1>
 <div id="false-position-container">
 <div
  id="calculator-container"
  style="width: 100%; height: 400px; margin-top: 20px"
 ></div>
 <div class="input-form">
  <div class="form-group">
  <label for="equation">Enter the equation f(x):</label>
  <input
   type="text"
   id="equation"
   v-model="equation"
   placeholder="x**3 - x - 1"
  />
  </div>

  <div class="input-hint">
  <b>Notes:</b>
  <code>exp(x)</code> for <b>e<sup>x</sup></b>, <code>sqrt(x)</code> for
  <b>√x</b>, <code>sin(x)</code> for <b>sin(x)</b>,
  <code>cos(x)</code> for <b>cos(x)</b>, <code>log(x)</code> for
  <b>ln(x)</b>, <b><code>pow(x, 1/3)</code> for ∛x</b>
  </div>
  
  <div class="form-row">
  <div class="form-group">
   <label for="a">Initial Xl:</label>
   <input type="number" id="a" v-model.number="a" />
  </div>
  <div class="form-group">
   <label for="b">Initial Xr:</label>
   <input type="number" id="b" v-model.number="b" />
  </div>
  </div>
  
  <div class="form-group">
   <label for="epsilon">Error (ε):</label>
   <input
    type="number"
    id="epsilon"
    v-model.number="epsilon"
    step="0.00001"
   />
  </div>

  <div class="button-row">
  <button type="button" @click="calculateFalsePosition" class="calculate-btn">Calculate</button>
  <button type="button" @click="resetInputs" class="reset-btn">Reset</button>
  </div>
 </div>

 <div v-if="errorMessage" class="result-container error-message">
  <h3>Error:</h3>
  <p class="result-value">{{ errorMessage }}</p>
 </div>

 <div v-else-if="result !== null || isConverged === false" class="result-container">
  <h3>Root Result:</h3>
  <p class="result-value">
  <span v-if="isConverged">
   The approximate root of the equation is
   <b class="root-result">{{ result.toFixed(8) }}</b>
  </span>
  <span v-else>
   No root found in the specified interval. f(Xl) and f(Xr) must have opposite signs.
  </span>
  </p>
 </div>

 <div v-if="iterations.length > 0 && isConverged" class="steps-container iteration-table">
  <h3>Iteration Table:</h3>
  <table>
  <thead>
   <tr>
   <th>Round</th>
   <th>Xl</th>
   <th>Xr</th>
   <th>Xm</th>
   <th>f(Xm)</th>
   <th>Error (%)</th>
   </tr>
  </thead>
  <tbody>
   <tr v-for="(it, index) in iterations" :key="index">
   <td>{{ index + 1 }}</td>
   <td>{{ it.a.toFixed(6) }}</td>
   <td>{{ it.b.toFixed(6) }}</td>
   <td>{{ it.p.toFixed(6) }}</td>
   <td>{{ it.fp.toFixed(6) }}</td>
   <td>
    <span v-if="it.error !== null">{{ it.error.toFixed(8) }}</span>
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
 name: "FalsePositionMethod",
 data() {
  return {
   equation: "x**3 - x - 1",
   a: 1,
   b: 2,
   epsilon: 0.0001,
   result: null,
   isConverged: null,
   iterations: [],
   calculator: null,
   errorMessage: "",
  };
 },
 mounted() {
  const checkDesmosReady = () => {
   if (window.Desmos) {
    this.initDesmos();
   } else {
    setTimeout(checkDesmosReady, 100);
   }
  };
  checkDesmosReady();
 },
 methods: {
  initDesmos() {
   const elt = document.getElementById("calculator-container");
   if (elt && window.Desmos && !this.calculator) {
    this.calculator = new window.Desmos.GraphingCalculator(elt, {
     backgroundColor: '#ffffff',
     textColor: '#000000',
     xAxisLabel: 'x',
     yAxisLabel: 'f(x)',
    });
   }
   this.updateDesmosGraph();
  },
  updateDesmosGraph() {
   if (!this.calculator) return;
   
   this.calculator.setBlank();
   
   if (!this.equation) return;

   const func = this.parseEquation(this.equation);
   if (!func) return;

   const latex = "y=" + this.equation.replace(/\*\*/g, "^");
   this.calculator.setExpression({ id: "graph1", latex: latex, color: "#6200ee" });

   this.calculator.setExpression({
    id: "xaxis",
    latex: "y=0",
    color: "#a0a0a0",
    lineWidth: 1,
    lineStyle: window.Desmos.Styles.DASHED,
   });
  },
  plotRootPoint(root) {
   if (this.calculator) {
    this.calculator.removeExpression({ id: "rootPoint" });
    if (root !== null && !isNaN(root) && isFinite(root)) {
     this.calculator.setExpression({
      id: "rootPoint",
      latex: `\\left(${root},0\\right)`,
      color: "#4caf50",
      pointSize: 8,
      label: `root ≈ ${root.toFixed(6)}`,
      showLabel: true,
     });
    }
   }
  },
  parseEquation(equationString) {
   try {
    const fn = new Function("x", "with(Math){ return " + equationString + "}");
    fn(1);
    return fn;
   } catch (error) {
    return null;
   }
  },
  calculateFalsePosition() {
   this.errorMessage = "";
   
   if (
    !this.equation ||
    typeof this.a !== "number" ||
    typeof this.b !== "number" ||
    this.a >= this.b
   ) {
    this.errorMessage = "Please enter valid, ordered inputs (Xl < Xr)";
    this.result = null;
    this.isConverged = null;
    this.iterations = [];
    return;
   }

   const func = this.parseEquation(this.equation);
   if (!func) {
    this.errorMessage = "Your equation is invalid! Please check again.";
    this.result = null;
    this.isConverged = null;
    this.iterations = [];
    return;
   }

   let a = this.a;
   let b = this.b;
   let fa = func(a);
   let fb = func(b);

   this.result = null;
   this.isConverged = false;
   this.iterations = [];

   this.updateDesmosGraph();
   this.plotRootPoint(null);

   if (fa * fb >= 0) {
    this.result = null;
    this.isConverged = false;
    return;
   }

   let p, fp;
   let prevP = null;
   let maxIterations = 100;

   for (let i = 0; i < maxIterations; i++) {
    p = a - (fa * (b - a)) / (fb - fa);
    fp = func(p);

    let error = null;
    if (prevP !== null && p !== 0) {
     error = Math.abs((p - prevP) / p) * 100;
    }

    this.iterations.push({
     a: a,
     b: b,
     p: p,
     fp: fp,
     error: error,
    });

    if (
     Math.abs(fp) < this.epsilon ||
     (error !== null && error < this.epsilon)
    ) {
     this.result = p;
     this.isConverged = true;
     this.plotRootPoint(p);
     return;
    }

    if (fa * fp < 0) {
     b = p;
     fb = fp;
    } else {
     a = p;
     fa = fp;
    }
    prevP = p;
   }

   this.result = p;
   this.isConverged = false;
   this.plotRootPoint(null);
  },
  resetInputs() {
   this.equation = "x**3 - x - 1";
   this.a = 1;
   this.b = 2;
   this.epsilon = 0.0001;
   this.result = null;
   this.isConverged = null;
   this.iterations = [];
   this.errorMessage = "";
   if (this.calculator) {
    this.calculator.setBlank();
    this.initDesmos();
   }
  }
 },
};
</script>

<style scoped>
.false-position-page {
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

#false-position-container {
 max-width: 800px;
 margin: 0 auto;
 padding: 25px;
 border-radius: 10px;
 background-color: #2c2c2c;
 box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
}

#calculator-container {
 border-radius: 8px;
 overflow: hidden;
 margin-bottom: 25px;
 box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.input-form {
 display: flex;
 flex-direction: column;
 gap: 18px;
 margin-top: 25px;
}

.form-row {
 display: grid;
 grid-template-columns: 1fr 1fr;
 gap: 15px;
}

.form-group {
 display: flex;
 flex-direction: column;
}

label {
 font-weight: 600;
 margin-bottom: 8px;
 color: #bb86fc;
 font-size: 0.95rem;
}

input[type="text"],
input[type="number"],
select {
 padding: 12px 14px;
 border: 1px solid #6200ee;
 border-radius: 6px;
 background-color: #3f3f3f;
 color: #ffffff;
 font-size: 0.95rem;
 transition: all 0.2s;
}

input[type="text"]:focus,
input[type="number"]:focus,
select:focus {
 outline: none;
 border-color: #bb86fc;
 background-color: #4a4a4a;
 box-shadow: 0 0 0 2px rgba(187, 134, 252, 0.2);
}

input::placeholder {
 color: #888;
}

.button-row {
 display: grid;
 grid-template-columns: 1fr 1fr;
 gap: 15px;
 margin-top: 10px;
}

button {
 padding: 14px;
 color: white;
 border: none;
 border-radius: 6px;
 cursor: pointer;
 font-size: 1rem;
 font-weight: 600;
 transition: all 0.2s;
}

.calculate-btn {
 background-color: #6200ee;
}

.calculate-btn:hover {
 background-color: #bb86fc;
 color: #1a1a1a;
 transform: translateY(-2px);
 box-shadow: 0 4px 12px rgba(187, 134, 252, 0.4);
}

.reset-btn {
 background-color: #4a4a4a;
 border: 1px solid #a0a0a0;
}

.reset-btn:hover {
 background-color: #a0a0a0;
 color: #1a1a1a;
 transform: translateY(-2px);
 box-shadow: 0 4px 12px rgba(160, 160, 160, 0.4);
}

.input-hint {
  display: block;
  margin-top: -10px;
  margin-bottom: 15px;
  padding: 5px;
  color: #b7adad;
  font-size: 0.85rem;
  line-height: 1.4;
  border-left: 3px solid #6200ee;
  padding-left: 10px;
  background-color: #3a3a3a40;
  border-radius: 4px;
}

.input-hint code {
  background-color: #3f3f3f;
}

.input-hint b {
  color: #bb86fc;
}

.result-container {
 margin-top: 25px;
 padding: 20px;
 border: 1px solid #6200ee;
 border-radius: 8px;
 background-color: #3f3f3f;
}

.result-container h3 {
 margin-top: 0;
 margin-bottom: 15px;
 color: #bb86fc;
 font-size: 1.2rem;
}

.result-value {
 color: #ffffff;
 font-size: 1rem;
}

.root-result {
 color: #4caf50;
 font-weight: bold;
}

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

.iteration-table table {
 width: 100%;
 border-collapse: collapse;
 margin-top: 15px;
}
.iteration-table th,
.iteration-table td {
 border: 1px solid #4a4a4a;
 padding: 12px;
 text-align: center;
 color: #ffffff;
}
.iteration-table th {
 background-color: #6200ee;
 color: #ffffff;
 font-weight: 600;
}
.iteration-table tbody tr {
  background-color: #2c2c2c;
}
.iteration-table tbody tr:nth-child(even) {
 background-color: #3a3a3a;
}
.iteration-table td {
 font-size: 0.95rem;
}

.error-message {
  border-color: #f44336;
  background-color: #3f1f1f;
}

.error-message h3 {
  color: #f44336;
}

@media (max-width: 768px) {
 .form-row {
  grid-template-columns: 1fr;
 }
 .button-row {
  grid-template-columns: 1fr;
 }
}
</style>