<template>
 <div class="newton-page">
  <h1>Newton Divided Difference</h1>
  <div id="newton-container">
   <h3>Data Points</h3>
   <table class="input-table">
    <thead>
     <tr>
      <th>Select</th>
      <th>X</th>
      <th>Y(fx)</th>
      <th>Delete</th>
     </tr>
    </thead>
    <tbody>
     <tr v-for="(point, i) in points" :key="i">
      <td><input type="checkbox" v-model="point.selected" /></td>
      <td><input type="number" v-model.number="point.x" /></td>
      <td><input type="number" v-model.number="point.y" /></td>
      <td><button @click="removePoint(i)" class="delete-btn">×</button></td>
     </tr>
    </tbody>
   </table>
   <button @click="addPoint" class="add-btn">+ Add Point</button>

   <div class="input-section">
    <label>Decimal places:</label>
    <input type="number" v-model.number="decimal" min="0" max="10" />

    <label>Target x:</label>
    <input type="number" v-model.number="targetX" />
   </div>

   <div class="button-row">
    <button @click="calculate" class="calculate-btn">Calculate</button>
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
     <p class="result-formula">Newton form: P(x) = {{ polynomial }}</p>
    </div>
   </div>

   <div v-if="resultData && !errorMessage" class="steps-container">
    <h3>Calculation Details:</h3>

    <div class="points-section">
     <h4>Points used ({{ resultData.selected.length }}):</h4>
     <table class="result-table">
      <thead>
       <tr><th>i</th><th>x</th><th>y</th></tr>
      </thead>
      <tbody>
       <tr v-for="(p, i) in resultData.selected" :key="'pt'+i">
        <td>{{ i }}</td>
        <td class="mono">{{ fmt(p.x) }}</td>
        <td class="mono">{{ fmt(p.y) }}</td>
       </tr>
      </tbody>
     </table>
    </div>

    <div class="coeff-section">
     <h4>Divided-Difference Coefficients:</h4>
     <div class="coeff-list">
      <span v-for="(c, i) in resultData.coef" :key="'c'+i" class="coeff-item">
       c<sub>{{ i }}</sub> = {{ fmt(c) }}
      </span>
     </div>
    </div>

    <div class="dd-table-section">
     <h4>Divided Difference Table:</h4>
     <div class="table-scroll">
      <table class="result-table dd-table">
       <thead>
        <tr>
         <th>i</th>
         <th>x<sub>i</sub></th>
         <th>f[x<sub>i</sub>]</th>
         <th v-for="j in (resultData.n - 1)" :key="'head'+j">
          Δ<sup>{{ j }}</sup>
         </th>
        </tr>
       </thead>
       <tbody>
        <tr v-for="(row, i) in resultData.ddRows" :key="'dd'+i">
         <td>{{ i }}</td>
         <td class="mono">{{ fmt(row.x) }}</td>
         <td class="mono">{{ fmt(row.cols[0]) }}</td>
         <td v-for="(val, j) in row.cols.slice(1)" :key="'col'+i+'-'+j" class="mono">
          {{ val === null ? "" : fmt(val) }}
         </td>
        </tr>
       </tbody>
      </table>
     </div>
    </div>

    <div v-if="resultData.evalSteps && resultData.evalSteps.length" class="eval-section">
     <h4>Evaluation Steps (Horner's method):</h4>
     <div class="eval-steps">
      <div v-for="(st, k) in resultData.evalSteps" :key="'st'+k" class="eval-step">
       <span class="step-num">{{ k + 1 }}.</span>
       <span class="step-formula">
        p = c<sub>{{ st.i }}</sub> + (x* - x<sub>{{ st.i }}</sub>) · p
        = {{ fmt(st.c) }} + ({{ fmt(st.xstarMinusXi) }}) · {{ fmt(st.prev) }}
        = <b class="step-result">{{ fmt(st.next) }}</b>
       </span>
      </div>
     </div>
    </div>

    <div class="expanded-poly">
     <h4>Expanded Polynomial (Power Basis):</h4>
     <p class="poly-text">P(x) = {{ resultData.powerPoly }}</p>
    </div>
   </div>
  </div>
 </div>
</template>

<script>
export default {
 name: "NewtonDividedDifference",
 data() {
  return {
   points: [
    { x: 0, y: 0, selected: false },
    { x: 1, y: 1, selected: false },
    { x: 2, y: 4, selected: false },
   ],
   decimal: 6,
   targetX: 0.5,
   polynomial: "",
   result: null,
   resultData: null,
   errorMessage: "",
  };
 },
 methods: {
  addPoint() {
   this.points.push({ x: 0, y: 0, selected: false });
  },
  removePoint(i) {
   this.points.splice(i, 1);
  },
  reset() {
   this.points = [
    { x: 0, y: 0, selected: false },
    { x: 1, y: 1, selected: false },
    { x: 2, y: 4, selected: false },
   ];
   this.result = null;
   this.polynomial = "";
   this.targetX = 0.5;
   this.resultData = null;
   this.errorMessage = "";
  },
  fmt(v) {
   return Number(v).toFixed(this.decimal);
  },
  polyMul(a, b) {
   const res = Array(a.length + b.length - 1).fill(0);
   for (let i = 0; i < a.length; i++) {
    for (let j = 0; j < b.length; j++) {
     res[i + j] += a[i] * b[j];
    }
   }
   return res;
  },
  polyAdd(a, b) {
   const n = Math.max(a.length, b.length);
   const res = Array(n).fill(0);
   for (let i = 0; i < n; i++) {
    res[i] = (a[i] || 0) + (b[i] || 0);
   }
   return res;
  },
  polyToString(coeffs) {
   const terms = [];
   for (let k = coeffs.length - 1; k >= 0; k--) {
    const c = coeffs[k];
    const isZeroish = Math.abs(c) < 1e-12;
    if (isZeroish) continue;
    const coefStr = this.fmt(c);
    if (k === 0) {
     terms.push(`${coefStr}`);
    } else if (k === 1) {
     terms.push(`${coefStr}x`);
    } else {
     terms.push(`${coefStr}x^${k}`);
    }
   }
   return terms.length ? terms.join(" + ") : "0";
  },
  calculate() {
   this.errorMessage = "";
   this.result = null;
   this.resultData = null;
   this.polynomial = "";

   let selected = this.points.filter((p) => p.selected);
   if (selected.length === 0) selected = this.points;

   if (selected.length < 2) {
    this.errorMessage = "Please select at least two points.";
    return;
   }

   const n = selected.length;
   const x = selected.map((p) => p.x);
   const y = selected.map((p) => p.y);

   const xSet = new Set(x);
   if (xSet.size !== x.length) {
    this.errorMessage = "Duplicate x values are not allowed.";
    return;
   }

   if (this.targetX === null || Number.isNaN(this.targetX)) {
    this.errorMessage = "Please enter a valid target x value.";
    return;
   }

   const dd = Array.from({ length: n }, () => Array(n).fill(null));
   for (let i = 0; i < n; i++) dd[i][0] = y[i];
   for (let i = 1; i < n; i++) {
    for (let j = 1; j <= i; j++) {
     dd[i][j] = (dd[i][j - 1] - dd[i - 1][j - 1]) / (x[i] - x[i - j]);
    }
   }

   const coef = Array.from({ length: n }, (_, k) => dd[k][k]);

   const terms = [`${this.fmt(coef[0])}`];
   for (let i = 1; i < n; i++) {
    let term = this.fmt(coef[i]);
    for (let j = 0; j < i; j++) term += `*(x-${x[j]})`;
    terms.push(term);
   }
   this.polynomial = terms.join(" + ");

   let power = Array(n).fill(0);
   let basis = [1];
   for (let k = 0; k < n; k++) {
    power = this.polyAdd(power, basis.map((v) => v * coef[k]));
    basis = this.polyMul(basis, [-x[k], 1]);
   }
   const powerPoly = this.polyToString(power);

   let evalSteps = [];
   let px = coef[n - 1];
   for (let i = n - 2; i >= 0; i--) {
    const prev = px;
    const xstarMinusXi = this.targetX - x[i];
    px = coef[i] + xstarMinusXi * px;
    evalSteps.push({
     i,
     c: coef[i],
     prev,
     xstarMinusXi,
     next: px,
    });
   }
   this.result = this.fmt(px);
   evalSteps = evalSteps.reverse();

   const ddRows = x.map((xi, i) => ({
    x: xi,
    cols: dd[i],
   }));

   this.resultData = {
    n,
    selected: selected.map((p) => ({ x: p.x, y: p.y })),
    coef,
    ddRows,
    powerCoeffs: power,
    powerPoly,
    evalSteps,
   };
  },
 },
};
</script>

<style scoped>
.newton-page {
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

#newton-container {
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

h4 {
 color: #bb86fc;
 margin: 15px 0 10px 0;
 font-size: 1.05rem;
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

.input-table input[type="number"] {
 width: 80px;
 padding: 6px;
 border: 1px solid #6200ee;
 border-radius: 4px;
 background-color: #3f3f3f;
 color: #ffffff;
 text-align: center;
}

.input-table input[type="checkbox"] {
 transform: scale(1.2);
 cursor: pointer;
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

input[type="number"] {
 padding: 8px 12px;
 border: 1px solid #6200ee;
 border-radius: 6px;
 background-color: #3f3f3f;
 color: #ffffff;
 font-size: 0.95rem;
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

.calculate-btn:hover {
 background-color: #bb86fc;
 color: #1a1a1a;
 transform: translateY(-2px);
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

.result-formula {
 color: #b7adad;
 font-family: 'Courier New', monospace;
 margin-top: 10px;
 word-break: break-word;
}

.points-section, .coeff-section, .dd-table-section, .eval-section, .expanded-poly {
 margin: 20px 0;
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
}

.result-table {
 width: 100%;
 border-collapse: collapse;
 margin-top: 10px;
}

.result-table th,
.result-table td {
 border: 1px solid #4a4a4a;
 padding: 10px;
 text-align: center;
}

.result-table th {
 background-color: #6200ee;
 color: #ffffff;
 font-weight: 600;
}

.result-table tbody tr {
 background-color: #2c2c2c;
}

.result-table tbody tr:nth-child(even) {
 background-color: #3a3a3a;
}

.mono {
 font-family: 'Courier New', monospace;
 color: #ffffff;
}

.coeff-list {
 display: flex;
 flex-wrap: wrap;
 gap: 15px;
 padding: 10px;
}

.coeff-item {
 font-family: 'Courier New', monospace;
 color: #4caf50;
 font-size: 0.95rem;
}

.table-scroll {
 overflow-x: auto;
 max-height: 400px;
}

.dd-table {
 font-size: 0.9rem;
}

.eval-steps {
 display: flex;
 flex-direction: column;
 gap: 10px;
}

.eval-step {
 display: flex;
 gap: 10px;
 padding: 8px 10px;
 background-color: #3a3a3a;
 border-radius: 4px;
}

.step-num {
 color: #bb86fc;
 font-weight: bold;
 min-width: 30px;
}

.step-formula {
 font-family: 'Courier New', monospace;
 color: #b7adad;
 font-size: 0.9rem;
}

.step-result {
 color: #4caf50;
}

.poly-text {
 font-family: 'Courier New', monospace;
 color: #4caf50;
 font-size: 1rem;
 word-break: break-word;
 margin: 10px 0;
}
</style>