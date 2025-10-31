<template>
  <div class="TrapezoidalPage">
    <h1>Trapezoidal Rule Method</h1>
    
    <div id="trapezoidal-container">

      <div class="visual-equation">
        <span class="equation-label">Equation:</span>
        <div class="preview" ref="preview"></div>
      </div>
      
      <div class="input-form">
        
        <div class="form-row">
          <div class="form-group half-width">
            <label>Begin (a):</label>
            <input type="number" v-model.number="a" />
          </div>

          <div class="form-group half-width">
            <label>End (b):</label>
            <input type="number" v-model.number="b" />
          </div>
        </div>
        
        <div class="form-group">
          <label for="equation-input">Enter the equation f(x):</label>
          <input id="equation-input" type="text" v-model="fx" placeholder="x**4 + 3*x**2 + 1" />
        </div>

        <div class="input-hint">
          <b>Notes: </b>
          <code>exp(x)</code> for <b>e<sup>x</sup></b>, <code>sqrt(x)</code> for <b>√x</b>, 
          <code>sin(x)</code> for <b>sin(x)</b>, <code>cos(x)</code> for <b>cos(x)</b>, 
          <code>log(x)</code> for <b>ln(x)</b>, <code>pow(x, n)</code> for <b>xⁿ</b>
        </div>
        
        <div class="form-row">
          <div class="form-group half-width">
            <label>Method:</label>
            <select v-model="method">
              <option value="single">Single Trapezoidal</option>
              <option value="composite">Composite Trapezoidal</option>
            </select>
          </div>

          <div v-if="method === 'composite'" class="form-group half-width">
            <label>Number of Interval (n):</label>
            <input type="number" v-model.number="n" min="1" />
          </div>
        </div>
        
        <div class="button-group">
          <button @click="calculate">Calculate</button>
          <button @click="reset" class="reset-button">Reset</button>
        </div>
      </div>

      <div v-if="result !== null" class="result-container">
        <h3>Result:</h3>
        <div class="result-grid">
          <div class="result-item">
            <span class="result-label">Formula Used:</span>
            <span class="result-value formula">{{ displayEquation }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Integrated Range:</span>
            <span class="result-value">I = ∫<sub>{{ a }}</sub><sup>{{ b }}</sup> f(x) dx</span>
          </div>
          <div class="result-item">
            <span class="result-label">Exact Value:</span>
            <span class="result-value exact">{{ exact }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Approximation:</span>
            <span class="result-value estimated">{{ result }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Error:</span>
            <span class="result-value error">{{ relError }}</span>
          </div>
        </div>

        <div class="steps-container">
          <h4>Calculation Steps:</h4>
          <ul>
            <li v-for="(step, index) in steps" :key="index">{{ step }}</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { evaluate } from "mathjs";

export default {
  name: "TrapezoidalMethod",
  data() {
    return {
      a: -2,
      b: 4,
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
    a: 'renderMath',
    b: 'renderMath',
    fx: 'renderMath',
  },
  mounted() {
    this.renderMath();
  },
  methods: {
    renderMath() {
      if (this.$refs.preview) {
        this.$refs.preview.innerHTML = `\\(${this.latexExpr}\\)`;
        if (window.MathJax) {
          setTimeout(() => {
              window.MathJax.typesetClear([this.$refs.preview]);
              window.MathJax.typesetPromise([this.$refs.preview]);
          }, 50);
        }
      }
    },
    f(x) {
      try {
        const expr = this.fx.replace(/\*\*/g, "^");
        const val = evaluate(expr, { x });

        if (isNaN(val)) {
          throw new Error("Invalid expression");
        }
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
      for (let i = 1; i < n; i++) {
        sum += 2 * this.f(this.a + i * h);
      }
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
        const h = this.b - this.a;
        const fa = this.f(this.a);
        const fb = this.f(this.b);

        this.steps.push(`h = b - a = ${this.b} - ${this.a} = ${h.toFixed(6)}`);
        this.steps.push(`f(a) = f(${this.a.toFixed(6)}) = ${fa.toFixed(6)}`);
        this.steps.push(`f(b) = f(${this.b.toFixed(6)}) = ${fb.toFixed(6)}`);

        approx = (h / 2) * (fa + fb);
        this.displayEquation = `h/2 * [ f(a) + f(b) ]`;
      } else {
        if (this.n < 1) {
            alert("Number of intervals (n) must be 1 or greater.");
            return;
        }
        const h = (this.b - this.a) / this.n;
        this.steps.push(
          `h = (b - a)/n = (${this.b} - ${this.a})/${this.n} = ${h.toFixed(6)}`
        );

        let sum = this.f(this.a) + this.f(this.b);
        this.steps.push(`x0 = ${this.a.toFixed(6)}, f(x0) = ${this.f(this.a).toFixed(6)}`);

        for (let i = 1; i < this.n; i++) {
          const xi = this.a + i * h;
          const fxi = this.f(xi);
          this.steps.push(`x${i} = ${xi.toFixed(6)}, f(x${i}) = ${fxi.toFixed(6)} (x2)`);
          sum += 2 * fxi;
        }

        this.steps.push(
          `x${this.n} = ${this.b.toFixed(6)}, f(x${this.n}) = ${this.f(this.b).toFixed(6)}`
        );

        approx = (h / 2) * sum;
        this.displayEquation = `h/2 * [ f(x0) + 2Σ f(xi) + f(xn) ]`;
      }

      this.result = approx.toFixed(6);
      this.exact = exactVal.toFixed(6);

      const relErr = (Math.abs(exactVal - approx) / Math.abs(exactVal)) * 100;
      this.relError = relErr.toFixed(4) + "%";

      this.renderMath();
    },
    reset() {
      this.a = 2;
      this.b = 8;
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
/* 1. Page Background to Black */
.TrapezoidalPage {
    font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', sans-serif;
    padding: 30px 5%;
    background-color: #1a1a1a; /* Black background */
    min-height: 100vh;
    box-sizing: border-box;
    color: #ffffff;
}

h1 {
  /* Title accent color (Purple), Bold, and Trebuchet MS font */
  color: #bb86fc; 
  text-align: center;
  font-size: 2.2rem;
  margin-bottom: 25px;
  font-weight: bold;
  text-decoration: none; /* Crucial: Remove underline */
}

/* 2. Main Container to Dark Gray/Silver Box */
#trapezoidal-container {
  max-width: 700px;
  margin: 0 auto;
  padding: 25px;
  border-radius: 10px;
  background-color: #2c2c2c; /* Dark Gray/Silver Box */
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* Visual Equation Styling */
.visual-equation {
  background-color: #3f3f3f; 
  border: 1px solid #6200ee;
  padding: 15px 20px;
  border-radius: 6px;
  font-size: 1.2rem;
  font-weight: 600;
  display: flex;
  justify-content: flex-start;
  align-items: center;
  font-family: serif; 
}

.equation-label {
  color: #ffffff; 
  margin-right: 20px;
  font-weight: normal;
  font-family: 'Trebuchet MS', sans-serif;
}

.preview {
  font-size: 1.8em; 
  font-style: italic;
  color: #bb86fc; 
  min-height: 40px;
}


.input-form {
    display: flex;
    flex-direction: column;
    gap: 15px;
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

input[type="number"],
input[type="text"],
select {
  padding: 12px 14px;
  border: 1px solid #6200ee;
  border-radius: 6px;
  background-color: #3f3f3f; 
  color: #ffffff;
  font-size: 0.95rem;
  transition: all 0.2s;
}

select {
  cursor: pointer;
}

input[type="number"]:focus,
input[type="text"]:focus,
select:focus {
  outline: none;
  border-color: #bb86fc;
  background-color: #4a4a4a;
  box-shadow: 0 0 0 2px rgba(187, 134, 252, 0.2);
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

.input-hint code{
    background-color: #3f3f3f;
}

.input-hint b {
    color: #bb86fc; 
}

.button-group {
    display: flex;
    gap: 15px;
    margin-top: 10px;
}

.button-group button {
  padding: 14px;
  flex: 1;
  background-color: #6200ee;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.2s;
}

.button-group button:hover {
  background-color: #bb86fc;
  color: #1a1a1a;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(187, 134, 252, 0.4);
}

.reset-button {
    background-color: #3f3f3f !important;
    border: 1px solid #6200ee;
}

.reset-button:hover {
    background-color: #ff6b6b !important;
    color: white !important;
}


.result-container {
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

.result-grid {
 display: grid;
 grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
 gap: 12px;
 margin-bottom: 15px;
}

.result-item {
 display: flex;
 flex-direction: column;
 gap: 4px;
 padding: 10px;
 background-color: #2c2c2c; 
 border-radius: 6px;
}

.result-label {
 color: #bb86fc; 
 font-weight: 600;
 font-size: 0.9rem;
}

.result-value {
 color: #ffffff;
 font-size: 1rem;
}

.result-value.exact {
 color: #4caf50; 
 font-weight: bold;
}

.result-value.estimated {
 color: #2196f3; 
 font-weight: bold;
}

.result-value.error {
 color: #ff9800; 
 font-weight: bold;
}


.steps-container {
 margin-top: 15px;
 padding: 15px;
 background-color: #2c2c2c; 
 border-radius: 6px;
}

.steps-container h4 {
    color: #bb86fc;
    margin-top: 0;
    margin-bottom: 10px;
}

.steps-container ul {
 margin: 0;
 padding-left: 20px;
 list-style-type: disc; 
 color: #a0a0a0;
}

.steps-container li {
 margin: 4px 0;
 font-family: monospace;
 color: #ffffff; 
}

@media (max-width: 600px) {
  .form-row, .button-group {
    grid-template-columns: 1fr;
    flex-direction: column;
  }
}
</style>