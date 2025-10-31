<template>
 <div class="graphical-page">
  <h1>Graphical Method</h1>
  <div id="graphical-container">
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
      placeholder="x**2 - 4"
     />
    </div>

    <div class="input-hint">
     <b>Notes:</b>
     <code>exp(x)</code> for <b>e<sup>x</sup></b>, <code>sqrt(x)</code> for <b>√x</b>,
     <code>sin(x)</code> for <b>sin(x)</b>, <code>cos(x)</code> for <b>cos(x)</b>,
     <code>log(x)</code> for <b>ln(x)</b>,
     <b><code>pow(x, 1/3)</code> for ∛x</b>
    </div>
    
    <div class="form-row">
     <div class="form-group">
      <label for="xmin">Xmin:</label>
      <input type="number" id="xmin" v-model.number="xmin" />
     </div>
     <div class="form-group">
      <label for="xmax">Xmax:</label>
      <input type="number" id="xmax" v-model.number="xmax" />
     </div>
    </div>
    
    <div class="button-row">
     <button type="button" @click="onPlotButton" class="calculate-btn">Calculate</button>
     <button type="button" @click="resetInputs" class="reset-btn">Reset</button>
    </div>
   </div>

   <div v-if="root !== null || rootFound === false" class="result-container">
    <h3>Root Result:</h3>
    <p class="result-value">
     <span v-if="rootFound">
      The approximate root of the equation is
      <b class="root-result">{{ root.toFixed(8) }}</b>
     </span>
     <span v-else>No root found in the specified interval.</span>
    </p>
   </div>

   <div v-if="tableData.length > 0 && rootFound" class="steps-container iteration-table">
    <h3>Iteration Table (x and f(x)):</h3>
    <table>
     <thead>
      <tr>
       <th>x</th>
       <th>f(x)</th>
      </tr>
     </thead>
     <tbody>
      <tr v-for="(row, idx) in tableData.slice(0, 20)" :key="idx">
       <td>{{ row.x.toFixed(6) }}</td>
       <td>{{ row.fx.toFixed(6) }}</td>
      </tr>
     </tbody>
    </table>
    <p class="points-used" v-if="tableData.length > 20">... showing first 20 points of {{ tableData.length }} total points for clarity.</p>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "GraphicalMethod",
 data() {
  return {
   equation: "x**2 - 4",
   xmin: -3,
   xmax: 3,
   calculator: null,
   root: null,
   rootFound: null, 
   tableData: [],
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
   this.onPlotButton();
  },
  onPlotButton() {
   this.plotGraph();
  },
  plotGraph() {
   if (
    !this.equation ||
    typeof this.xmin !== "number" ||
    typeof this.xmax !== "number"
   ) {
    this.root = null;
    this.rootFound = false;
    this.tableData = [];
    if (this.calculator) this.calculator.setBlank();
    return;
   }
   if (!this.calculator) return;

   this.calculator.setBlank();

   const func = this.parseEquation(this.equation);
   if (!func) {
    this.root = null;
    this.rootFound = false;
    this.tableData = [];
    alert("Your equation is invalid! Please check again.");
    return;
   }

   const latex = "y=" + this.equation.replace(/\*\*/g, "^");
   this.calculator.setExpression({ id: "graph1", latex: latex, color: "#6200ee" });

   this.calculator.setExpression({
    id: "xaxis",
    latex: "y=0",
    color: "#a0a0a0",
    lineWidth: 1,
    lineStyle: window.Desmos.Styles.DASHED,
   });

   this.calculator.setMathBounds({
    left: this.xmin,
    right: this.xmax,
   });

   this.tableData = [];
   const N = 500;
   let foundRoot = false;
   let approxRoot = null;
   let prevX = this.xmin;
   let prevFx = func(prevX);
   this.tableData.push({ x: prevX, fx: prevFx });

   for (let i = 1; i <= N; i++) {
    const x = this.xmin + ((this.xmax - this.xmin) * i) / N;
    const fx = func(x);
    this.tableData.push({ x, fx });

    if (fx === 0) {
     approxRoot = x;
     foundRoot = true;
     break; 
    } else if (prevFx === 0) {
     approxRoot = prevX;
     foundRoot = true;
     break;
    } else if (prevFx * fx < 0) { 
     approxRoot = (prevX + x) / 2;
     foundRoot = true;
     break;
    }
    prevX = x;
    prevFx = fx;
   }

   this.root = approxRoot;
   this.rootFound = foundRoot;

   this.calculator.removeExpression({ id: "rootPoint" });
   if (foundRoot && approxRoot !== null) {
    this.calculator.setExpression({
     id: "rootPoint",
     latex: `\\left(${approxRoot},0\\right)`,
     color: "#4caf50",
     pointSize: 8,
     label: `root ≈ ${approxRoot.toFixed(6)}`,
     showLabel: true,
    });
   }
  },
  parseEquation(equationString) {
   try {
    const fn = new Function(
     "x",
     "with(Math){ return " + equationString + "}"
    );
    fn(1);
    return fn;
   } catch (error) {
    return null;
   }
  },
  resetInputs() {
   this.equation = "x**2 - 4";
   this.xmin = -3;
   this.xmax = 3;
   this.root = null;
   this.rootFound = null;
   this.tableData = [];
   if (this.calculator) {
    this.calculator.setBlank();
    this.initDesmos(); 
   }
  }
 },
};
</script>

<style scoped>
.graphical-page {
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

#graphical-container {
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

.points-used {
 margin-top: 15px;
 padding-top: 15px;
 border-top: 1px solid #4a4a4a;
 color: #a0a0a0;
 font-size: 0.9rem;
 margin-bottom: 0;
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