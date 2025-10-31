<template>
  <h1>Simpson's Rule Method</h1>
  <hr />
  <div id="simpson-container">
    <div class="input-section">
      <label>Begin:</label>
      <input type="number" v-model.number="a" />

      <label>End:</label>
      <input type="number" v-model.number="b" />

      <div class="input-row">
        <label>Equation:</label>
        <div class="equation-wrapper">
          <input type="text" v-model="fx" placeholder="x^2 + 3*x + 1" />
          <!-- ✅ Preview Integrate -->
          <div class="preview" ref="preview"></div>
        </div>
      </div>
    </div>

    <div class="input-section">
      <label>Method:</label>
      <select v-model="method">
        <option value="single">Single Simpson's 1/3</option>
        <option value="composite">Composite Simpson's 1/3</option>
        <option value="threeEight">Simpson's 3/8 Rule</option>
      </select>

      <div v-if="method === 'composite' || method === 'threeEight'">
        <label>Number of Interval (n):</label>
        <input type="number" v-model.number="n" min="1" />
      </div>
    </div>

    <div class="input-section-buttons">
      <button @click="calculate">Calculate</button>
      <button @click="reset">Reset</button>
    </div>

    <div v-if="result !== null" class="result">
      <h3>Result:</h3>
      <p>I = ∫<sub>{{ a }}</sub><sup>{{ b }}</sup> f(x) dx</p>
      <p><b>Exact:</b> {{ exact }}</p>
      <p><b>Approximation:</b> {{ result }}</p>
      <p><b>Error (%):</b> {{ relError }}</p>
      <p><b>Equation:</b> {{ displayEquation }}</p>

      <div class="steps">
        <h4>Steps:</h4>
        <ul>
          <li v-for="(step, index) in steps" :key="index">{{ step }}</li>
        </ul>
      </div>
    </div>
  </div>
  <small class="input-hint">
    <b>Notes:</b> <br />
    <code>exp(x)</code> for <b>e<sup>x</sup></b>,
    <code>sqrt(x)</code> for <b>√x</b>,
    <code>cbrt(x)</code> or <code>pow(x,1/3)</code> for <b>∛x</b>,
    <code>nthRoot(x,4)</code> for <b>⁴√x</b><br />
    <code>sin(x)</code>, <code>cos(x)</code>, <code>tan(x)</code>
    for trig functions,
    <code>log(x)</code> / <code>ln(x)</code> for logarithm
  </small>
</template>

<script>
import { evaluate } from "mathjs";

export default {
  name: "SimpsonRule",
  data() {
    return {
      a: 0,
      b: 6,
      fx: "x^2",
      method: "single",
      n: 2,
      result: null,
      exact: null,
      relError: null,
      displayEquation: "",
      steps: [],
    };
  },
  computed: {
    latexExpr() {
      let expr = this.fx.replace(/\*\*/g, "^");
      expr = expr.replace(/sqrt\((.*?)\)/g, "\\sqrt{$1}");
      expr = expr.replace(/cbrt\((.*?)\)/g, "\\sqrt[3]{$1}");
      expr = expr.replace(/nthRoot\((.*?),(.*?)\)/g, "\\sqrt[$2]{$1}");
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
      const n = 10000;
      const h = (this.b - this.a) / n;
      let sum = this.f(this.a) + this.f(this.b);
      for (let i = 1; i < n; i++) sum += 2 * this.f(this.a + i * h);
      return (h / 2) * sum;
    },
    calculate() {
      this.steps = [];
      let approx = 0;
      let exactVal;
      try {
        exactVal = this.getExact();
      } catch {
        return;
      }

      if (this.method === "single") {
        // Simpson's 1/3 Single
        const h = (this.b - this.a) / 2;
        const fa = this.f(this.a);
        const fm = this.f((this.a + this.b) / 2);
        const fb = this.f(this.b);

        this.steps.push(`h = (b - a)/2 = ${h}`);
        this.steps.push(`f(${this.a}) = ${fa}`);
        this.steps.push(`f(mid) = f(${(this.a + this.b) / 2}) = ${fm}`);
        this.steps.push(`f(${this.b}) = ${fb}`);

        approx = (h / 3) * (fa + 4 * fm + fb);
        this.displayEquation = `(h/3) * [ f(a) + 4f(mid) + f(b) ]`;

      } else if (this.method === "composite") {
        // Simpson's 1/3 Composite
        if (this.n % 2 !== 0) {
          alert("n must be even number for Simpson's 1/3");
          return;
        }

        const h = (this.b - this.a) / this.n;
        let sum = this.f(this.a) + this.f(this.b);

        this.steps.push(`h = (b - a)/n = (${this.b} - ${this.a})/${this.n} = ${h}`);
        this.steps.push(`X0 = ${this.a}, f(x0) = ${this.f(this.a)}`);

        for (let i = 1; i < this.n; i++) {
          const xi = this.a + i * h;
          const fxi = this.f(xi);
          sum += (i % 2 === 0 ? 2 : 4) * fxi;
          this.steps.push(`x${i} = ${xi}, f(x${i}) = ${fxi}`);
        }

        this.steps.push(`x${this.n} = ${this.b}, f(x${this.n}) = ${this.f(this.b)}`);

        approx = (h / 3) * sum;
        this.displayEquation = `(h/3) * [ f(x0) + 4Σf(odd) + 2Σf(even) + f(xn) ]`;

      } else if (this.method === "threeEight") {
        // Simpson's 3/8 Rule
        if (this.n % 3 !== 0) {
          alert("n must be divisible by 3 for Simpson's 3/8");
          return;
        }

        const h = (this.b - this.a) / this.n;
        let sum = this.f(this.a) + this.f(this.b);
        
        this.steps.push(`h = (b - a)/n = (${this.b} - ${this.a})/${this.n} = ${h}`);
        this.steps.push(`x0 = ${this.a}, f(x0) = ${this.f(this.a)}`);

        for (let i = 1; i < this.n; i++) {
          const xi = this.a + i * h;
          const fxi = this.f(xi);
          sum += (i % 3 === 0 ? 2 : 3) * fxi;
          this.steps.push(`x${i} = ${xi}, f(x${i}) = ${fxi}`);
        }

        this.steps.push(`x${this.n} = ${this.b}, f(x${this.n}) = ${this.f(this.b)}`);

        approx = (3 * h / 8) * sum;
        this.displayEquation = `(3h/8) * [ f(x0) + 3Σf(not multiple of 3) + 2Σf(multiples of 3) + f(xn) ]`;
      }

      this.result = approx.toFixed(6);
      this.exact = exactVal.toFixed(6);

      const relErr = (Math.abs(exactVal - approx) / Math.abs(exactVal)) * 100;
      this.relError = relErr.toFixed(4) + "%";

      this.renderMath();
    },
    reset() {
      this.a = 0;
      this.b = 6;
      this.fx = "x^2";
      this.method = "single";
      this.n = 2;
      this.result = null;
      this.exact = null;
      this.relError = null;
      this.displayEquation = "";
      this.steps = [];
      this.renderMath();
    },
  },
};
</script>

<style scoped>
#simpson-container {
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
.input-section-buttons {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}
</style>
