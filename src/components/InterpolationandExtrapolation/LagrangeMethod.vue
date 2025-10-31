<template>
 <div class="lagrange-page">
  <h1>Lagrange Interpolation Method</h1>
  <div id="lagrange-container">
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
     <p class="result-formula">P(x) = Σ y<sub>i</sub> · L<sub>i</sub>(x)</p>
    </div>
   </div>

   <div v-if="resultData && !errorMessage" class="steps-container">
    <h3>Calculation Details:</h3>

    <div class="points-used">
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

    <div class="lagrange-table">
     <h4>Lagrange Basis Contributions:</h4>
     <table class="result-table">
      <thead>
       <tr>
        <th>i</th>
        <th>y<sub>i</sub></th>
        <th>L<sub>i</sub>(x) Formula</th>
        <th>L<sub>i</sub>({{ targetX }})</th>
        <th>y<sub>i</sub> · L<sub>i</sub>({{ targetX }})</th>
       </tr>
      </thead>
      <tbody>
       <tr v-for="(row, i) in resultData.basisRows" :key="'b'+i">
        <td>{{ i }}</td>
        <td class="mono">{{ fmt(resultData.selected[i].y) }}</td>
        <td class="formula-cell">{{ row.liFormula }}</td>
        <td class="mono">{{ row.liAtXstar === null ? "—" : fmt(row.liAtXstar) }}</td>
        <td class="mono result-highlight">{{ row.contrib === null ? "—" : fmt(row.contrib) }}</td>
       </tr>
       <tr class="total-row">
        <td colspan="4"><strong>Total (Sum)</strong></td>
        <td class="mono result-highlight"><strong>{{ result }}</strong></td>
       </tr>
      </tbody>
     </table>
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
 name: "LagrangeInterpolation",
 data() {
  return {
   points: [
    { x: 0, y: 0, selected: false },
    { x: 1, y: 1, selected: false },
    { x: 2, y: 4, selected: false },
   ],
   decimal: 6,
   targetX: 0.5,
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
   for (let i = 0; i < n; i++) res[i] = (a[i] || 0) + (b[i] || 0);
   return res;
  },
  polyToString(coeffs) {
   const terms = [];
   for (let k = coeffs.length - 1; k >= 0; k--) {
    const c = coeffs[k];
    if (Math.abs(c) < 1e-12) continue;
    const cs = this.fmt(c);
    if (k === 0) terms.push(`${cs}`);
    else if (k === 1) terms.push(`${cs}x`);
    else terms.push(`${cs}x^${k}`);
   }
   return terms.length ? terms.join(" + ") : "0";
  },
  calculate() {
   this.errorMessage = "";
   this.result = null;
   this.resultData = null;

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

   const basisRows = [];
   let px = 0;
   const hasTarget = true;
   let power = Array(n).fill(0);

   for (let i = 0; i < n; i++) {
    let den = 1;
    const formulaParts = [];
    for (let j = 0; j < n; j++) {
     if (i !== j) {
      den *= (x[i] - x[j]);
      formulaParts.push(`(x-${x[j]})/(${x[i]}-${x[j]})`);
     }
    }
    const liFormula = `L${i}(x) = ${formulaParts.join(" * ")}`;

    let liAtXstar = null, contrib = null;
    if (hasTarget) {
     let num = 1;
     for (let j = 0; j < n; j++) {
      if (i !== j) num *= (this.targetX - x[j]);
     }
     liAtXstar = num / den;
     contrib = y[i] * liAtXstar;
     px += contrib;
    }

    basisRows.push({ liFormula, liAtXstar, contrib });

    let basis = [1];
    for (let j = 0; j < n; j++) {
     if (i !== j) basis = this.polyMul(basis, [-x[j], 1]);
    }
    const scale = y[i] / den;
    basis = basis.map((c) => c * scale);
    power = this.polyAdd(power, basis);
   }

   this.result = this.fmt(px);
   const powerPoly = this.polyToString(power);

   this.resultData = {
    selected: selected.map((p) => ({ x: p.x, y: p.y })),
    basisRows,
    powerPoly,
   };
  },
 },
};
</script>

<style scoped>
.lagrange-page {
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

#lagrange-container {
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
 font-style: italic;
 margin-top: 10px;
}

.points-used, .lagrange-table, .expanded-poly {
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

.formula-cell {
 font-family: 'Courier New', monospace;
 font-size: 0.85rem;
 text-align: left;
 padding-left: 10px;
 word-break: break-word;
}

.result-highlight {
 color: #4caf50;
 font-weight: bold;
}

.total-row {
 border-top: 2px solid #6200ee;
 background-color: #6200ee33 !important;
}

.poly-text {
 font-family: 'Courier New', monospace;
 color: #4caf50;
 font-size: 1rem;
 word-break: break-word;
 margin: 10px 0;
}
</style>