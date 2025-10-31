<template>
 <div class="spline-page">
  <h1>Spline Interpolation Method</h1>
  <div id="spline-container">
   <h3>Data Points</h3>
   <table class="input-table">
    <thead>
     <tr>
      <th>X</th>
      <th>Y(fx)</th>
      <th>Delete</th>
     </tr>
    </thead>
    <tbody>
     <tr v-for="(point, i) in points" :key="i">
      <td><input type="number" v-model.number="point.x" step="any" /></td>
      <td><input type="number" v-model.number="point.y" step="any" /></td>
      <td><button @click="removePoint(i)" class="delete-btn">×</button></td>
     </tr>
    </tbody>
   </table>
   <button @click="addPoint" class="add-btn">+ Add Point</button>

   <div class="input-section">
    <label>Decimal places:</label>
    <input type="number" v-model.number="decimal" min="0" max="10" />

    <label>Target x:</label>
    <input type="number" v-model.number="targetX" step="any" />
   </div>

   <div class="input-section">
    <label>Method:</label>
    <select v-model="method">
     <option value="linear">Linear Spline</option>
     <option value="quadratic">Quadratic Spline (Natural)</option>
     <option value="cubic">Cubic Spline (Natural)</option>
    </select>
   </div>

   <div class="method-description">
    <p v-if="method === 'linear'">Linear spline: Connects points with straight lines</p>
    <p v-else-if="method === 'quadratic'">Quadratic spline: Natural condition S''(x<sub>0</sub>) = 0</p>
    <p v-else>Cubic spline: Natural condition S''(x<sub>0</sub>) = S''(x<sub>n</sub>) = 0</p>
   </div>

   <div class="button-row">
    <button @click="calculate" :disabled="points.length < minPoints" class="calculate-btn">
     Calculate
    </button>
    <button @click="reset" class="reset-btn">Reset</button>
   </div>

   <div v-if="result !== null || errorMessage" class="result-container">
    <h3>Final Result:</h3>
    <p v-if="errorMessage" class="result-value error-message">
     <b>Error:</b> {{ errorMessage }}
    </p>
    <div v-else>
     <p class="result-value">
      Segment: S<sub>{{ segmentIndex }}</sub>(x) on [{{ segmentRange[0] }}, {{ segmentRange[1] }}]
     </p>
     <p class="result-value">
      f({{ targetX }}) = <b class="final-result">{{ result }}</b>
     </p>
    </div>
   </div>

   <div v-if="pieces.length > 0 && !errorMessage" class="steps-container">
    <h3>Piecewise Coefficients:</h3>

    <div v-if="method === 'linear'" class="pieces-section">
     <div v-for="(seg, i) in pieces" :key="i" class="piece-item">
      <h4>Segment {{ i }}:</h4>
      <p class="piece-formula">
       S<sub>{{ i }}</sub>(x) = {{ seg.a }} + {{ seg.m }}(x - {{ seg.x0 }})
      </p>
      <p class="piece-range">on [{{ seg.x0 }}, {{ seg.x1 }}]</p>
     </div>
    </div>

    <div v-else-if="method === 'quadratic'" class="pieces-section">
     <div v-for="(seg, i) in pieces" :key="i" class="piece-item">
      <h4>Segment {{ i }}:</h4>
      <p class="piece-formula">
       S<sub>{{ i }}</sub>(x) = {{ seg.a }} + {{ seg.b }}(x - {{ seg.x0 }}) + {{ seg.c }}(x - {{ seg.x0 }})<sup>2</sup>
      </p>
      <p class="piece-range">on [{{ seg.x0 }}, {{ seg.x1 }}]</p>
     </div>
    </div>

    <div v-else-if="method === 'cubic'" class="pieces-section">
     <div v-for="(seg, i) in pieces" :key="i" class="piece-item">
      <h4>Segment {{ i }}:</h4>
      <p class="piece-formula">
       S<sub>{{ i }}</sub>(x) = {{ seg.A }}(x - {{ seg.x0 }})<sup>3</sup> + {{ seg.B }}(x - {{ seg.x0 }})<sup>2</sup> + {{ seg.C }}(x - {{ seg.x0 }}) + {{ seg.D }}
      </p>
      <p class="piece-range">on [{{ seg.x0 }}, {{ seg.x1 }}]</p>
     </div>
    </div>
   </div>
  </div>
 </div>
</template>

<script>
function zeros(n) {
 return Array.from({ length: n }, () => 0);
}

function solveLinear(A, b) {
 const n = A.length;
 A = A.map((row) => row.slice());
 b = b.slice();

 for (let i = 0; i < n; i++) {
  let maxRow = i;
  for (let k = i + 1; k < n; k++) {
   if (Math.abs(A[k][i]) > Math.abs(A[maxRow][i])) maxRow = k;
  }
  if (Math.abs(A[maxRow][i]) < 1e-12) {
   continue;
  }
  [A[i], A[maxRow]] = [A[maxRow], A[i]];
  [b[i], b[maxRow]] = [b[maxRow], b[i]];
  for (let k = i + 1; k < n; k++) {
   const c = A[k][i] / A[i][i];
   for (let j = i; j < n; j++) A[k][j] -= c * A[i][j];
   b[k] -= c * b[i];
  }
 }
 const x = Array(n).fill(0);
 for (let i = n - 1; i >= 0; i--) {
  let s = b[i];
  for (let j = i + 1; j < n; j++) s -= A[i][j] * x[j];
  x[i] = Math.abs(A[i][i]) < 1e-12 ? 0 : s / A[i][i];
 }
 return x;
}

function solveTridiagonal(L, D, U, b) {
 const n = D.length;
 const cp = Array(n).fill(0);
 const dp = Array(n).fill(0);
 if (n === 0) return [];

 cp[0] = U[0] / D[0];
 dp[0] = b[0] / D[0];
 for (let i = 1; i < n; i++) {
  const denom = D[i] - L[i - 1] * cp[i - 1];
  if (Math.abs(denom) < 1e-12) {
   return zeros(n);
  }
  cp[i] = i < n - 1 ? U[i] / denom : 0;
  dp[i] = (b[i] - L[i - 1] * dp[i - 1]) / denom;
 }

 const x = Array(n).fill(0);
 x[n - 1] = dp[n - 1];
 for (let i = n - 2; i >= 0; i--) x[i] = dp[i] - cp[i] * x[i + 1];
 return x;
}

export default {
 name: "SplineInterpolation",
 data() {
  return {
   points: [
    { x: 0, y: 1 },
    { x: 1, y: 0 },
    { x: 2, y: 1 },
   ],
   decimal: 6,
   targetX: 0.5,
   method: "linear",
   result: null,
   pieces: [],
   segmentIndex: null,
   segmentRange: [null, null],
   errorMessage: "",
  };
 },
 computed: {
  minPoints() {
   return this.method === "cubic" ? 3 : 2;
  },
 },
 methods: {
  addPoint() {
   const lastX = this.points.length ? this.points[this.points.length - 1].x : 0;
   this.points.push({ x: lastX + 1, y: 0 });
   this.points.sort((a, b) => a.x - b.x);
  },
  removePoint(i) {
   this.points.splice(i, 1);
  },
  reset() {
   this.points = [
    { x: 0, y: 1 },
    { x: 1, y: 0 },
    { x: 2, y: 1 },
   ];
   this.result = null;
   this.pieces = [];
   this.segmentIndex = null;
   this.segmentRange = [null, null];
   this.errorMessage = "";
  },

  validateAndPrep() {
   const pts = this.points.slice().sort((a, b) => a.x - b.x);
   const n = pts.length;
   if (n < this.minPoints) {
    this.errorMessage = `Need at least ${this.minPoints} points for ${this.method} spline.`;
    return null;
   }
   const x = pts.map((p) => p.x);
   const y = pts.map((p) => p.y);
   const setx = new Set(x);
   if (setx.size !== x.length) {
    this.errorMessage = "Duplicate x values not allowed.";
    return null;
   }
   if (this.targetX === null || typeof this.targetX === "undefined") {
    this.errorMessage = "Enter target x";
    return null;
   }

   let k = -1;
   for (let i = 0; i < n - 1; i++) {
    if (this.targetX >= x[i] && this.targetX <= x[i + 1]) {
     k = i;
     break;
    }
   }
   if (k === -1) {
    this.errorMessage = "targetX outside data range";
    return null;
   }

   const h = [];
   for (let i = 0; i < n - 1; i++) h.push(x[i + 1] - x[i]);

   return { n, x, y, h, k, pts };
  },

  calculateLinear({ n, x, y, h, k }) {
   const m = n - 1;
   const pieces = [];

   for (let i = 0; i < m; i++) {
    const h_i = h[i];
    const slope = (y[i + 1] - y[i]) / h_i;

    pieces.push({
     x0: x[i],
     x1: x[i + 1],
     a: Number(y[i].toFixed(this.decimal)),
     m: Number(slope.toFixed(this.decimal)),
    });
   }

   const seg = pieces[k];
   const dx = this.targetX - seg.x0;
   const Sx = seg.a + seg.m * dx;
   return { Sx, pieces };
  },

  calculateQuadratic({ n, x, y, h, k }) {
   const m = n - 1;
   const N = 2 * m;
   const A = Array.from({ length: N }, () => Array(N).fill(0));
   const rhs = Array(N).fill(0);

   for (let i = 0; i < m; i++) {
    A[i][i] = h[i];
    A[i][m + i] = h[i] * h[i];
    rhs[i] = y[i + 1] - y[i];
   }

   for (let j = 1; j < m; j++) {
    const idx = m + (j - 1);
    A[idx][j] = 1;
    A[idx][j - 1] = -1;
    A[idx][m + (j - 1)] = -2 * h[j - 1];
    rhs[idx] = 0;
   }

   if (m > 0) {
    A[N - 1][m + 0] = 1;
    rhs[N - 1] = 0;
   }

   const sol = solveLinear(A, rhs);
   const b_coeffs = sol.slice(0, m);
   const c_coeffs = sol.slice(m, m + m);

   const pieces = [];
   for (let i = 0; i < m; i++) {
    const a = y[i];
    pieces.push({
     x0: x[i],
     x1: x[i + 1],
     a: Number(a.toFixed(this.decimal)),
     b: Number(b_coeffs[i].toFixed(this.decimal)),
     c: Number(c_coeffs[i].toFixed(this.decimal)),
    });
   }

   const seg = pieces[k];
   const dx = this.targetX - seg.x0;
   const Sx = seg.a + seg.b * dx + seg.c * dx * dx;
   return { Sx, pieces };
  },

  calculateCubic({ n, x, y, h, k }) {
   const m = n - 2;
   let M = Array(n).fill(0);

   if (m > 0) {
    const L = [], D = [], U = [], rhs = [];
    for (let i = 1; i < n - 1; i++) {
     if (i > 1) L.push(h[i - 1]);
     D.push(2 * (h[i - 1] + h[i]));
     if (i < n - 2) U.push(h[i]);

     const val = 6 * ((y[i + 1] - y[i]) / h[i] - (y[i] - y[i - 1]) / h[i - 1]);
     rhs.push(val);
    }

    const M_inner = solveTridiagonal(L, D, U, rhs);
    for (let i = 1; i < n - 1; i++) M[i] = M_inner[i - 1];
   }

   const pieces = [];
   for (let i = 0; i < n - 1; i++) {
    const h_i = h[i];
    const Mi = M[i], Mi1 = M[i + 1];
    const yi = y[i], yi1 = y[i + 1];

    const a3 = (Mi1 - Mi) / (6 * h_i);
    const a2 = Mi / 2;
    const a1 = (yi1 - yi) / h_i - (h_i * (2 * Mi + Mi1)) / 6;
    const a0 = yi;

    pieces.push({
     x0: x[i],
     x1: x[i + 1],
     A: Number(a3.toFixed(this.decimal)),
     B: Number(a2.toFixed(this.decimal)),
     C: Number(a1.toFixed(this.decimal)),
     D: Number(a0.toFixed(this.decimal)),
    });
   }

   const seg = pieces[k];
   const t = this.targetX - seg.x0;
   const Sx = seg.A * t * t * t + seg.B * t * t + seg.C * t + seg.D;
   return { Sx, pieces, M };
  },

  calculate() {
   this.errorMessage = "";
   this.result = null;
   this.pieces = [];

   const data = this.validateAndPrep();
   if (!data) return;

   let res;
   if (this.method === "linear") {
    res = this.calculateLinear(data);
   } else if (this.method === "quadratic") {
    res = this.calculateQuadratic(data);
   } else if (this.method === "cubic") {
    res = this.calculateCubic(data);
   } else {
    return;
   }

   this.pieces = res.pieces;
   this.result = Number(res.Sx).toFixed(this.decimal);
   this.segmentIndex = data.k;
   this.segmentRange = [data.x[data.k], data.x[data.k + 1]];
  },
 },
 mounted() {
  this.points.sort((a, b) => a.x - b.x);
 },
};
</script>

<style scoped>
.spline-page {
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

#spline-container {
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
 margin: 10px 0;
 font-size: 1rem;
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

.input-table input {
 width: 100%;
 padding: 6px;
 border: 1px solid #6200ee;
 border-radius: 4px;
 background-color: #3f3f3f;
 color: #ffffff;
 text-align: center;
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

input[type="number"],
select {
 padding: 8px 12px;
 border: 1px solid #6200ee;
 border-radius: 6px;
 background-color: #3f3f3f;
 color: #ffffff;
 font-size: 0.95rem;
}

.method-description {
 padding: 10px 15px;
 background-color: #3f3f3f;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
 margin: 10px 0;
}

.method-description p {
 margin: 0;
 color: #b7adad;
 font-size: 0.9rem;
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

.calculate-btn:hover:not(:disabled) {
 background-color: #bb86fc;
 color: #1a1a1a;
 transform: translateY(-2px);
}

.calculate-btn:disabled {
 background-color: #555;
 cursor: not-allowed;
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
 margin: 8px 0;
}

.error-message {
 color: #ff9800;
 font-weight: bold;
}

.final-result {
 color: #4caf50;
 font-weight: bold;
}

.pieces-section {
 display: flex;
 flex-direction: column;
 gap: 15px;
}

.piece-item {
 padding: 15px;
 background-color: #2c2c2c;
 border-radius: 6px;
 border-left: 3px solid #6200ee;
}

.piece-item h4 {
 margin-top: 0;
}

.piece-formula {
 font-family: 'Courier New', monospace;
 color: #4caf50;
 font-size: 0.95rem;
 margin: 8px 0;
 word-break: break-word;
}

.piece-range {
 color: #b7adad;
 font-size: 0.85rem;
 font-style: italic;
 margin: 5px 0 0 0;
}
</style>