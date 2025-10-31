<template>
  <div class="differentiation-page">
    <h1>Differentiation Method</h1>
    <div id="differentiation-container">
      <div
        id="calculator-container"
        style="width: 100%; height: 400px; margin-top: 20px"
      ></div>
      
      <div class="input-form">
        <div class="form-group">
          <label for="fx">Enter the equation f(x):</label>
          <input type="text" id="fx" v-model="fx" placeholder="x^2 + x + 4" />
        </div>
        
        <div class="input-hint">
          <b>Notes: </b>
          <code>exp(x)</code> for <b>e<sup>x</sup></b>, <code>sqrt(x)</code> for <b>√x</b>, 
          <code>sin(x)</code> for <b>sin(x)</b>, <code>cos(x)</code> for <b>cos(x)</b>, 
          <code>log(x)</code> for <b>ln(x)</b>, <code>pow(x, n)</code> for <b>xⁿ</b>
        </div>
        
        <div class="form-row">
          <div class="form-group">
            <label for="method">Differentiation Method:</label>
            <select id="method" v-model="method">
              <option value="forward">Forward Divided-Difference</option>
              <option value="backward">Backward Divided-Difference</option>
              <option value="central">Central Divided-Difference</option>
            </select>
          </div>
          
          <div class="form-group">
            <label for="order">Order:</label>
            <select id="order" v-model="order">
              <option value="h">O(h)</option>
              <option value="h2">O(h²)</option>
              <option value="h4" v-if="method === 'central'">O(h⁴)</option>
            </select>
          </div>
        </div>
        
        <div class="form-group">
          <label for="x">Point x:</label>
          <input type="text" id="x" v-model="xInput" />
        </div>
        
        <div class="form-group">
          <label for="h">Step Size h:</label>
          <input type="text" id="h" v-model="hInput" />
        </div>
        
        <button type="button" @click="calculateDifferentiation">Calculate</button>
      </div>

      <div v-if="result !== null" class="result-container">
        <h3>Result:</h3>
        <div class="result-grid">
          <div class="result-item">
            <span class="result-label">Method:</span>
            <span class="result-value">{{ getMethodName() }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Order:</span>
            <span class="result-value">{{ order === 'h' ? 'O(h)' : order === 'h2' ? 'O(h²)' : 'O(h⁴)' }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Point:</span>
            <span class="result-value">x = {{ calculatedX }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Exact Derivative:</span>
            <span class="result-value exact">{{ exactDerivative !== null ? exactDerivative.toFixed(8) : 'N/A' }}</span>
          </div>
          <div class="result-item">
            <span class="result-label">Estimated Result:</span>
            <span class="result-value estimated">{{ result.toFixed(8) }}</span>
          </div>
          <div class="result-item" v-if="error !== null">
            <span class="result-label">Error:</span>
            <span class="result-value error">{{ error.toFixed(8) }}%</span>
          </div>
        </div>
        <p class="points-used">
          <b>Points used:</b> {{ pointsUsed.map(p => p.toFixed(4)).join(', ') }}
        </p>
      </div>

      <div v-if="calculationSteps.length > 0" class="steps-container">
        <h3>Calculation Steps:</h3>
        <div class="step" v-for="(step, index) in calculationSteps" :key="index">
          <p><b>{{ step.label }}:</b> {{ step.value }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "NumericalDifferentiation",
  data() {
    return {
      fx: "x**2 + 3*x",
      method: "forward",
      order: "h",
      xInput: "2",
      hInput: "0.1",
      result: null,
      exactDerivative: null,
      calculatedX: null,
      error: null,
      pointsUsed: [],
      calculationSteps: [],
      calculator: null,
    };
  },
  mounted() {
    const checkDesmosReady = () => {
      if (window.Desmos) {
        this.initDesmos();
        this.updateDesmosGraph();
      } else {
        setTimeout(checkDesmosReady, 100);
      }
    };
    checkDesmosReady();
  },
  watch: {
    fx() {
      this.updateDesmosGraph();
    },
    method() {
      if (this.method !== 'central' && this.order === 'h4') {
        this.order = 'h2';
      }
      if (this.method === 'central' && this.order === 'h') {
        this.order = 'h2';
      }
    },
  },
  methods: {
    initDesmos() {
      const elt = document.getElementById("calculator-container");
      if (elt && window.Desmos && !this.calculator) {
        this.calculator = new window.Desmos.GraphingCalculator(elt);
      }
    },
    updateDesmosGraph() {
      if (this.calculator && this.fx) {
        const latex = "y=" + this.fx.replace(/\*\*/g, "^").replace(/\*/g, "");
        this.calculator.setExpression({
          id: "graph1",
          latex,
          color: "#bb86fc",
        });
      }
    },
    clearGraphPoints() {
      if (this.calculator) {
        this.calculator.removeExpression({ id: "tangentLine" });
        this.calculator.removeExpression({ id: "point" });
      }
    },
    plotTangentLine(x, slope) {
      if (this.calculator) {
        const func = this.parseEquation(this.fx);
        if (func) {
          const y = func(x);
          const tangentLatex = `y=${slope}(x-${x})+${y}`;
          this.calculator.setExpression({
            id: "tangentLine",
            latex: tangentLatex,
            color: "#ff6b6b",
            lineStyle: window.Desmos.Styles.DASHED,
          });
          this.calculator.setExpression({
            id: "point",
            latex: `(${x}, ${y})`,
            color: "#ff0000",
            pointSize: 12,
            label: `(${x.toFixed(2)}, ${y.toFixed(2)})`,
            showLabel: true,
          });
        }
      }
    },
    parseEquation(equationString) {
      try {
        return new Function("x", "with(Math){ return " + equationString + "}");
      } catch (error) {
        console.error("The equation is invalid:", error);
        return null;
      }
    },
    calculateExactDerivative(x) {
      // Numerical approximation of exact derivative using very small h
      const func = this.parseEquation(this.fx);
      if (!func) return null;
      
      const h_small = 0.0000001;
      try {
        return (func(x + h_small) - func(x - h_small)) / (2 * h_small);
      } catch (error) {
        return null;
      }
    },
    getMethodName() {
      const names = {
        forward: "Forward Divided-Difference",
        backward: "Backward Divided-Difference",
        central: "Central Divided-Difference",
      };
      return names[this.method];
    },
    calculateDifferentiation() {
      const x = parseFloat(this.xInput);
      const h = parseFloat(this.hInput);
      
      if (!this.fx || isNaN(x) || isNaN(h)) {
        alert("Please enter valid inputs");
        return;
      }

      const func = this.parseEquation(this.fx);
      if (!func) {
        alert("Your equation is invalid! Please check again.");
        return;
      }

      this.calculatedX = x;
      this.calculationSteps = [];
      this.pointsUsed = [];
      let derivative;

      try {
        if (this.method === "forward") {
          if (this.order === "h") {
            // O(h): f'(x) ≈ [f(x+h) - f(x)] / h
            const fx = func(x);
            const fxh = func(x + h);
            derivative = (fxh - fx) / h;
            this.pointsUsed = [x, x + h];
            this.calculationSteps = [
              { label: "f(x)", value: fx.toFixed(8) },
              { label: "f(x+h)", value: fxh.toFixed(8) },
              { label: "f'(x) = [f(x+h) - f(x)] / h", value: derivative.toFixed(8) },
            ];
          } else if (this.order === "h2") {
            // O(h²): f'(x) ≈ [-f(x+2h) + 4f(x+h) - 3f(x)] / (2h)
            const fx = func(x);
            const fxh = func(x + h);
            const fx2h = func(x + 2 * h);
            derivative = (-fx2h + 4 * fxh - 3 * fx) / (2 * h);
            this.pointsUsed = [x, x + h, x + 2 * h];
            this.calculationSteps = [
              { label: "f(x)", value: fx.toFixed(8) },
              { label: "f(x+h)", value: fxh.toFixed(8) },
              { label: "f(x+2h)", value: fx2h.toFixed(8) },
              { label: "f'(x) = [-f(x+2h) + 4f(x+h) - 3f(x)] / (2h)", value: derivative.toFixed(8) },
            ];
          }
        } else if (this.method === "backward") {
          if (this.order === "h") {
            // O(h): f'(x) ≈ [f(x) - f(x-h)] / h
            const fx = func(x);
            const fxh = func(x - h);
            derivative = (fx - fxh) / h;
            this.pointsUsed = [x - h, x];
            this.calculationSteps = [
              { label: "f(x-h)", value: fxh.toFixed(8) },
              { label: "f(x)", value: fx.toFixed(8) },
              { label: "f'(x) = [f(x) - f(x-h)] / h", value: derivative.toFixed(8) },
            ];
          } else if (this.order === "h2") {
            // O(h²): f'(x) ≈ [3f(x) - 4f(x-h) + f(x-2h)] / (2h)
            const fx = func(x);
            const fxh = func(x - h);
            const fx2h = func(x - 2 * h);
            derivative = (3 * fx - 4 * fxh + fx2h) / (2 * h);
            this.pointsUsed = [x - 2 * h, x - h, x];
            this.calculationSteps = [
              { label: "f(x-2h)", value: fx2h.toFixed(8) },
              { label: "f(x-h)", value: fxh.toFixed(8) },
              { label: "f(x)", value: fx.toFixed(8) },
              { label: "f'(x) = [3f(x) - 4f(x-h) + f(x-2h)] / (2h)", value: derivative.toFixed(8) },
            ];
          }
        } else if (this.method === "central") {
          if (this.order === "h2") {
            // O(h²): f'(x) ≈ [f(x+h) - f(x-h)] / (2h)
            const fxh_plus = func(x + h);
            const fxh_minus = func(x - h);
            derivative = (fxh_plus - fxh_minus) / (2 * h);
            this.pointsUsed = [x - h, x + h];
            this.calculationSteps = [
              { label: "f(x-h)", value: fxh_minus.toFixed(8) },
              { label: "f(x+h)", value: fxh_plus.toFixed(8) },
              { label: "f'(x) = [f(x+h) - f(x-h)] / (2h)", value: derivative.toFixed(8) },
            ];
          } else if (this.order === "h4") {
            // O(h⁴): f'(x) ≈ [-f(x+2h) + 8f(x+h) - 8f(x-h) + f(x-2h)] / (12h)
            const fx2h_plus = func(x + 2 * h);
            const fxh_plus = func(x + h);
            const fxh_minus = func(x - h);
            const fx2h_minus = func(x - 2 * h);
            derivative = (-fx2h_plus + 8 * fxh_plus - 8 * fxh_minus + fx2h_minus) / (12 * h);
            this.pointsUsed = [x - 2 * h, x - h, x + h, x + 2 * h];
            this.calculationSteps = [
              { label: "f(x-2h)", value: fx2h_minus.toFixed(8) },
              { label: "f(x-h)", value: fxh_minus.toFixed(8) },
              { label: "f(x+h)", value: fxh_plus.toFixed(8) },
              { label: "f(x+2h)", value: fx2h_plus.toFixed(8) },
              { label: "f'(x) = [-f(x+2h) + 8f(x+h) - 8f(x-h) + f(x-2h)] / (12h)", value: derivative.toFixed(8) },
            ];
          }
        }

        this.result = derivative;
        this.exactDerivative = this.calculateExactDerivative(x);
        
        // Calculate error
        if (this.exactDerivative !== null && this.exactDerivative !== 0) {
          this.error = Math.abs((this.exactDerivative - derivative) / this.exactDerivative) * 100;
        } else {
          this.error = null;
        }
        
        this.plotTangentLine(x, derivative);
      } catch (error) {
        alert("Error calculating derivative: " + error.message);
        console.error(error);
      }
    },
  },
};
</script>

<style scoped>
.differentiation-page {
  font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', sans-serif;
  padding: 30px 5%;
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

#differentiation-container {
  max-width: 900px;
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
select {
  padding: 12px 14px;
  border: 1px solid #6200ee;
  border-radius: 6px;
  background-color: #3f3f3f;
  color: #ffffff;
  font-size: 0.95rem;
  transition: all 0.2s;
}

input[type="text"]::-webkit-outer-spin-button,
input[type="text"]::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

select {
  cursor: pointer;
}

select option {
  background-color: #3f3f3f;
  color: #ffffff;
}

input[type="text"]:focus,
select:focus {
  outline: none;
  border-color: #bb86fc;
  background-color: #4a4a4a;
  box-shadow: 0 0 0 2px rgba(187, 134, 252, 0.2);
}

input::placeholder {
  color: #888;
}

button {
  padding: 14px;
  background-color: #6200ee;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.2s;
  margin-top: 10px;
}

button:hover {
  background-color: #bb86fc;
  color: #1a1a1a;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(187, 134, 252, 0.4);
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

.result-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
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

.points-used {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #4a4a4a;
  color: #a0a0a0;
  font-size: 0.9rem;
  margin-bottom: 0;
}

.points-used b {
  color: #bb86fc;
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

.step {
  padding: 10px 15px;
  margin-bottom: 10px;
  background-color: #2c2c2c;
  border-left: 3px solid #6200ee;
  border-radius: 4px;
}

.step:last-child {
  margin-bottom: 0;
  background-color: #4a4a4a;
  border-left-color: #bb86fc;
}

.step p {
  margin: 0;
  color: #ffffff;
  font-size: 0.95rem;
}

.step b {
  color: #bb86fc;
}

@media (max-width: 768px) {
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .result-grid {
    grid-template-columns: 1fr;
  }
}
</style>