<template>
  <h1>Romberg Integration Method</h1>
  <hr />
  <div id="romberg-container">
    <div class="input-section">
      <label>Begin:</label>
      <input type="number" v-model.number="a" />

      <label>End:</label>
      <input type="number" v-model.number="b" />

      <div class="input-row">
        <label>Equation:</label>
        <div class="equation-wrapper">
          <input type="text" v-model="fx" placeholder=" x^2 + 3*x + 1" />
          <div class="preview" ref="preview"></div>
        </div>
      </div>
    </div>

    <div class="input-section">
      <label>Level of Romberg (k):</label>
      <input type="number" v-model.number="maxK" min="1" />
    </div>

    <div class="input-section-buttons">
      <button @click="calculate">Calculate</button>
      <button @click="reset">Reset</button>
    </div>

    <div v-if="rombergTable.length" class="result">
      <h3>Result:</h3>
      <p>
        I = ∫<sub>{{ a }}</sub
        ><sup>{{ b }}</sup> f(x) dx
      </p>
      <p><b>Exact:</b> {{ exact }}</p>
      <p><b>Romberg Approximation:</b> {{ finalResult }}</p>
      <p><b>Error (%):</b> {{ relError }}</p>
      <p><b>Equation:</b> Romberg Extrapolation</p>

      <div class="steps">
        <h4>Romberg Table:</h4>
        <table class="romberg-table">
          <tr v-for="(row, i) in rombergTable" :key="i">
            <td v-for="(val, j) in row" :key="j">{{ val }}</td>
          </tr>
        </table>
      </div>
    </div>
  </div>

  <small class="input-hint">
    <b>Notes:</b> <br />
    <code>exp(x)</code> for <b>e<sup>x</sup></b
    >, <code>sqrt(x)</code> for <b>√x</b>, <code>cbrt(x)</code> or
    <code>pow(x,1/3)</code> for <b>∛x</b>, <code>nthRoot(x,4)</code> for
    <b>⁴√x</b><br />
    <code>sin(x)</code>, <code>cos(x)</code>, <code>tan(x)</code>
    for trig functions,
    <code>log(x)</code> / <code>ln(x)</code> for logarithm
  </small>
</template>

<script>
import { evaluate } from "mathjs";

export default {
  name: "RombergMethod",
  data() {
    return {
      a: 0,
      b: 1,
      fx: "sin(x)",
      maxK: 3, // default 3 levels
      rombergTable: [],
      finalResult: null,
      exact: null,
      relError: null,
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
  mounted() {
    this.renderMath();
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
      return evaluate(this.fx, { x });
    },
    trapezoidal(h, n) {
      let sum = this.f(this.a) + this.f(this.b);
      for (let i = 1; i < n; i++) {
        sum += 2 * this.f(this.a + i * h);
      }
      return (h / 2) * sum;
    },
    getExact() {
      const n = 10000;
      const h = (this.b - this.a) / n;
      let sum = this.f(this.a) + this.f(this.b);
      for (let i = 1; i < n; i++) {
        sum += 2 * this.f(this.a + i * h);
      }
      return (h / 2) * sum;
    },
    calculate() {
      this.rombergTable = [];
      let exactVal = this.getExact();

      // สร้างตาราง Romberg
      for (let k = 0; k <= this.maxK; k++) {
        let row = [];
        const n = 2 ** k;
        const h = (this.b - this.a) / n;
        const Tk = this.trapezoidal(h, n);

        row.push(Tk.toFixed(6));

        for (let m = 1; m <= k; m++) {
          const prev = parseFloat(this.rombergTable[k - 1][m - 1]);
          const Rkm1 = parseFloat(row[m - 1]);
          const Rkm = Rkm1 + (Rkm1 - prev) / (Math.pow(4, m) - 1);
          row.push(Rkm.toFixed(6));
        }
        this.rombergTable.push(row);
      }

      this.finalResult =
        this.rombergTable[this.rombergTable.length - 1].slice(-1)[0];

      this.exact = exactVal.toFixed(6);
      const relErr =
        (Math.abs(exactVal - this.finalResult) / Math.abs(exactVal)) * 100;
      this.relError = relErr.toFixed(4) + "%";

      this.renderMath();
    },
    reset() {
      this.a = 0;
      this.b = 1;
      this.fx = "sin(x)";
      this.maxK = 3;
      this.rombergTable = [];
      this.finalResult = null;
      this.exact = null;
      this.relError = null;
      this.renderMath();
    },
  },
};
</script>

<style scoped>
#romberg-container {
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
}
.romberg-table {
  border-collapse: collapse;
  width: 100%;
}
.romberg-table td {
  border: 1px solid #aaa;
  padding: 5px 8px;
  text-align: center;
  font-family: monospace;
}
.input-section-buttons {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}
</style>
