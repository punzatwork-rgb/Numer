<template>
  <h1>Gaussian Integration Method</h1>
  <hr />
  <div id="gauss-container">
    <div class="input-section">
      <label>Begin:</label>
      <input type="number" v-model.number="a" />

      <label>End:</label>
      <input type="number" v-model.number="b" />

      <div class="input-row">
        <label>Equation:</label>
        <div class="equation-wrapper">
          <input type="text" v-model="fx" placeholder="x^2 + 5*x + 4" />
          <div class="preview" ref="preview"></div>
        </div>
      </div>
    </div>

    <div class="input-section">
      <label>Number of Points (n):</label>
      <input type="number" v-model.number="n" min="2" max="5" />
    </div>

    <div class="input-section-buttons">
      <button @click="calculate">Calculate</button>
      <button @click="reset">Reset</button>
    </div>

    <!-- ✅ Updated Result Section -->
    <div v-if="result !== null" class="result">
      <h3 style="color: #007bff;">Result:</h3>
      <p>
        I = ∫<sub>{{ a }}</sub><sup>{{ b }}</sup> f(x) dx
      </p>
      <p><b>Exact:</b> {{ exact }}</p>
      <p><b>Approximation:</b> {{ result }}</p>
      <p><b>Error (%):</b> {{ relError }}</p>
      <p><b>Equation:</b> ( (b - a)/2 ) × Σ [ w<sub>i</sub> · f(x<sub>i</sub>) ]</p>

      <div class="steps">
        <h4>Steps:</h4>
        <p>
          Transformation formula:  
          <br />
          x = ( (b - a)/2 )·t + ( (b + a)/2 ) , where t ∈ [-1, 1]
        </p>

        <!-- ✅ Show steps as a table -->
        <table class="steps-table">
          <thead>
            <tr>
              <th>tᵢ</th>
              <th>wᵢ</th>
              <th>xᵢ</th>
              <th>f(xᵢ)</th>
              <th>wᵢ·f(xᵢ)</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, i) in tableData" :key="i">
              <td>{{ row.t }}</td>
              <td>{{ row.w }}</td>
              <td>{{ row.x }}</td>
              <td>{{ row.fx }}</td>
              <td>{{ row.term }}</td>
            </tr>
          </tbody>
        </table>

        <p>
          Final Result: I ≈ {{ result }}
        </p>
      </div>
    </div>
  </div>

  <small class="input-hint">
    <b>Notes:</b> <br />
    Supports Gaussian Quadrature up to 5 points<br />
    Functions: <code>exp(x)</code>, <code>sqrt(x)</code>, <code>sin(x)</code>,
    <code>log(x)</code> (mathjs syntax)
  </small>
</template>

<script>
import { evaluate } from "mathjs";

export default {
  name: "GaussMethod",
  data() {
    return {
      a: 0,
      b: 1,
      fx: "sin(x)",
      n: 2,
      result: null,
      exact: null,
      relError: null,
      steps: [],
      tableData: [], // ✅ for displaying steps in table
    };
  },
  computed: {
    latexExpr() {
      let expr = this.fx.replace(/\*\*/g, "^");
      expr = expr.replace(/sqrt\((.*?)\)/g, "\\sqrt{$1}");
      expr = expr.replace(/exp\((.*?)\)/g, "e^{ $1 }");
      expr = expr.replace(/sin\((.*?)\)/g, "\\sin{$1}");
      expr = expr.replace(/cos\((.*?)\)/g, "\\cos{$1}");
      expr = expr.replace(/tan\((.*?)\)/g, "\\tan{$1}");
      expr = expr.replace(/log\((.*?)\)/g, "\\log{$1}");
      expr = expr.replace(/ln\((.*?)\)/g, "\\ln{$1}");
      return `I = \\int_{${this.a}}^{${this.b}} ${expr}\\, dx`;
    },
  },
  mounted() {
    this.renderMath();
  },
  watch: {
    a() {
      this.renderMath();
    },
    b() {
      this.renderMath();
    },
    fx() {
      this.renderMath();
    },
  },
  methods: {
    renderMath() {
      if (this.$refs.preview) {
        this.$refs.preview.innerHTML = `\\(${this.latexExpr}\\)`;
        if (window.MathJax) {
          window.MathJax.typesetClear([this.$refs.preview]);
          window.MathJax.typesetPromise([this.$refs.preview]);
        }
      }
    },
    f(x) {
      try {
        const expr = this.fx.replace(/\*\*/g, "^");
        const val = evaluate(expr, { x });
        if (isNaN(val)) throw new Error("Invalid expression");
        return val;
      } catch (err) {
        alert("Invalid equation format. Please check your input.");
        throw err;
      }
    },
    getExact() {
      const N = 10000;
      const h = (this.b - this.a) / N;
      let sum = this.f(this.a) + this.f(this.b);
      for (let i = 1; i < N; i++) {
        sum += 2 * this.f(this.a + i * h);
      }
      return (h / 2) * sum;
    },
    getGaussCoeffs(n) {
      switch (n) {
        case 2:
          return { x: [-0.5773502692, 0.5773502692], w: [1, 1] };
        case 3:
          return {
            x: [-0.7745966692, 0, 0.7745966692],
            w: [0.5555555556, 0.8888888889, 0.5555555556],
          };
        case 4:
          return {
            x: [-0.8611363116, -0.3399810436, 0.3399810436, 0.8611363116],
            w: [0.3478548451, 0.6521451549, 0.6521451549, 0.3478548451],
          };
        case 5:
          return {
            x: [-0.9061798459, -0.5384693101, 0, 0.5384693101, 0.9061798459],
            w: [
              0.2369268851, 0.4786286705, 0.5688888889, 0.4786286705,
              0.2369268851,
            ],
          };
        default:
          throw new Error("Only supports n = 2 to 5");
      }
    },
    calculate() {
      this.steps = [];
      this.tableData = [];
      let coeffs;
      try {
        coeffs = this.getGaussCoeffs(this.n);
      } catch (err) {
        alert(err.message);
        return;
      }

      const c1 = (this.b - this.a) / 2;
      const c2 = (this.b + this.a) / 2;

      let approx = 0;
      for (let i = 0; i < this.n; i++) {
        const ti = coeffs.x[i];
        const wi = coeffs.w[i];
        const xi = c1 * ti + c2;
        const fxi = this.f(xi);
        const term = wi * fxi;

        this.steps.push(
          `t${i} = ${ti.toFixed(6)}, w${i} = ${wi.toFixed(6)}, x${i} = ${xi.toFixed(
            6
          )}, f(x${i}) = ${fxi.toFixed(6)}, w${i}*f(x${i}) = ${term.toFixed(6)}`
        );

        this.tableData.push({
          t: ti.toFixed(6),
          w: wi.toFixed(6),
          x: xi.toFixed(6),
          fx: fxi.toFixed(6),
          term: term.toFixed(6),
        });

        approx += term;
      }

      approx *= c1;

      this.result = approx.toFixed(6);
      const exactVal = this.getExact();
      this.exact = exactVal.toFixed(6);
      const relErr = (Math.abs(exactVal - approx) / Math.abs(exactVal)) * 100;
      this.relError = relErr.toFixed(4) + "%";

      this.renderMath();
    },
    reset() {
      this.a = 0;
      this.b = 1;
      this.fx = "sin(x)";
      this.n = 2;
      this.result = null;
      this.exact = null;
      this.relError = null;
      this.steps = [];
      this.tableData = [];
      this.renderMath();
    },
  },
};
</script>

<style scoped>
#gauss-container {
  max-width: 700px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background: #f9f9f9;
}
.input-section {
  margin: 15px 0;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  align-items: center;
}
.result {
  margin-top: 15px;
  padding: 10px;
  background: #eaf6ff;
  border: 1px solid #007bff;
  border-radius: 6px;
  line-height: 1.6;
}
.input-row {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-top: 10px;
  width: 100%;
}
.equation-wrapper {
  display: flex;
  flex-direction: column;
  flex: 1;
}
.preview {
  margin-top: 8px;
  font-size: 1.6em;
  font-style: italic;
  color: #222;
  min-height: 40px;
}
.equation-wrapper input {
  max-width: 250px;
}
.steps {
  margin-top: 10px;
  padding: 10px;
  background: #fff;
  border: 1px dashed #aaa;
  border-radius: 5px;
}
.steps ul {
  margin: 0;
  padding-left: 20px;
}
.steps li {
  margin: 4px 0;
  font-family: monospace;
}
.steps-table {
  width: 100%;
  border-collapse: collapse;
  margin: 10px 0;
}
.steps-table th,
.steps-table td {
  border: 1px solid #aaa;
  padding: 6px 8px;
  text-align: center;
  font-family: monospace;
}
.input-section-buttons {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}
</style>
