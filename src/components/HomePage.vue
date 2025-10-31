<template>
  <div class="HomePage">
    <h1>Numerical Methods Calculator</h1>

    <div v-for="(section, i) in sections" :key="i" class="category">
      <div class="category-header" @click="toggle(i)">
        <h2>{{ section.title }}</h2>
        <span>{{ section.open ? "▲" : "▼" }}</span>
      </div>

      <transition name="fade">
        <div v-if="section.open" class="ButtonGrid">
          <router-link
            v-for="(btn, j) in section.buttons"
            :key="j"
            :to="btn.to"
          >
            <button>{{ btn.label }}</button>
          </router-link>
        </div>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: "HomePage",
  data() {
    return {
      sections: [
        {
          title: "Root of Equation",
          open: false,
          buttons: [
            { label: "Graphical Method", to: "/Graphical" },
            { label: "Bisection Method", to: "/bisection" },
            { label: "False-Position Method", to: "/False-Position" },
            { label: "One-Point Iteration Method", to: "/One-Point" },
            { label: "Newton-Raphson Method", to: "/NewtonRaphson" },
            { label: "Secant Method", to: "/Secant" },
          ],
        },
        {
          title: "Linear Algebraic Equation",
          open: false,
          buttons: [
            { label: "Cramer's Rule Method", to: "/Cramer" },
            { label: "Gauss Elimination Method", to: "/GaussElimination" },
            { label: "Gauss Jordan Method", to: "/GaussJordan" },
            { label: "Matrix Inversion Method", to: "/MatrixInversion" },
            { label: "LU Decomposition Method", to: "/LU" },
            { label: "Cholesky Decomposition Method", to: "/Cholesky" },
            { label: "Jacobi Iteration Method", to: "/Jacobi" },
            { label: "Gauss-Seidel Iteration Method", to: "/GaussSeidel" },
            { label: "Conjugate Gradient Method", to: "/ConjugateGradient" },
          ],
        },
        {
          title: "Interpolation and Extrapolation",
          open: false,
          buttons: [
            { label: "Newton's Divided-Differences Method", to: "/NewtonDivided" },
            { label: "Lagrange Interpolation Method", to: "/Lagrange" },
            { label: "Spline Interpolation Method", to: "/Spline" },
          ],
        },
        {
          title: "Least Squares Regression",
          open: false,
          buttons: [
            { label: "Linear & Polynomial Regression", to: "/Linear_Polynomial_Regress" },
            { label: "Multiple Regression", to: "/MultipleRegression" },
          ],
        },
        {
          title: "Integration and Differentiation",
          open: false,
          buttons: [
            { label: "Trapezoidal Rule Method", to: "/Trapezoidal" },
            { label: "Simpson's Rule Method", to: "/Simpson" },
            { label: "Romberg Integration Method", to: "/Romberg" },
            { label: "Gauss Integration Method", to: "/GaussIntegration" },
            { label: "Differentiation Method", to: "/Differentiation" },
          ],
        },
      ],
    };
  },
  methods: {
    toggle(i) {
      this.sections[i].open = !this.sections[i].open;
    },
  },
};
</script>

<style scoped>


.HomePage {
 
  font-family: 'Trebuchet MS', 'Lucida Sans Unicode', 'Lucida Grande', 'Lucida Sans', sans-serif;
  padding: 30px 5%;
 
  background-color: #1a1a1a;
  min-height: 100vh;
  box-sizing: border-box;
}

h1 {
  text-align: center;
  color: #bb86fc; 
  font-size: 2.2rem;
  margin-bottom: 5px;
  font-weight: bold; 
  text-decoration: none; 
}

.subtitle {
  text-align: center;
  color: #a0a0a0; 
  margin-bottom: 25px;
  font-size: 1rem;
}


.category {

  background: #2c2c2c;
  border-radius: 10px;

  box-shadow: 0 4px 10px rgba(0,0,0,0.5);
  margin-bottom: 20px;
  overflow: hidden;
  transition: box-shadow 0.2s ease;
}

.category:hover {

  box-shadow: 0 8px 15px rgba(0,0,0,0.7);
}


.category-header {

  background-color: #6200ee; 
  color: white;
  padding: 14px 20px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
  font-size: 1.1rem;
}

.category-header h2 {
  margin: 0;
}

.ButtonGrid {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  padding: 15px 20px;
}

.ButtonGrid button {
  
  background-color: #3f3f3f; 
  color: #ffffff; 
  border: 1px solid #6200ee; 
  padding: 12px 18px;
  border-radius: 6px;
  font-size: 0.95rem;
  flex: 1 1 180px;
  transition: all 0.2s;
  cursor: pointer;
}

.ButtonGrid button:hover {
  background-color: #bb86fc; 
  color: #1a1a1a; 
  transform: translateY(-2px);
}

.fade-enter-active, .fade-leave-active {
  transition: all 0.2s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  height: 0;
}

a {
  text-decoration: none;
}
</style>