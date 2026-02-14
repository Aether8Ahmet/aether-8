VORTEX — Language Specification v1.0

A Physics-Based Shading Language for Fluids, Fields, and Forces

---

0. Preface

Vortex is not a shading language.
Vortex is not a physics engine.
Vortex is physics itself.

In this language, you do not write shaders.
You write equations.
The compiler transforms them into a simulation running on the GPU.

Every variable is a field.
Every function is a force.
Every shader is a universe.

---

1. Alphabet and Symbols

1.1 Core Symbols

```
Ω  = vortex / flow / physics domain
Φ  = scalar field (temperature, pressure, density)
Ψ  = vector field (velocity, force, acceleration)
Γ  = boundary condition
Δ  = change operator
∇  = gradient (spatial derivative)
∇· = divergence
∇× = curl / rotational
∂  = partial derivative
∫  = integral
∮  = closed integral
∑  = summation / superposition
·  = dot product
×  = cross product
⊗  = tensor product
‖  = norm / magnitude
→  = direction / flow
↻  = circulation / vorticity
↯  = discontinuity / shock wave
∞  = infinity / unbounded domain
```

1.2 Physical Quantities

```
t  = time (s)
x  = position (m)
v  = velocity (m/s)
a  = acceleration (m/s²)
F  = force (N)
p  = pressure (Pa)
ρ  = density (kg/m³)
μ  = dynamic viscosity (Pa·s)
ν  = kinematic viscosity (m²/s)
T  = temperature (K)
E  = energy (J)
P  = power (W)
τ  = stress (Pa)
ω  = angular velocity (rad/s)
```

---

2. Type System

2.1 Primitive Types

```
Scalar = ℝ (real number)
Vector = ℝ³ (3D vector)
Field  = ℝ³ → ℝ (scalar field)
VField = ℝ³ → ℝ³ (vector field)
Tensor = ℝ³⊗ℝ³ (stress tensor)
```

2.2 Field Declarations

```
field scalar   Φ(position) → ℝ
field vector   Ψ(position) → ℝ³
field tensor   Τ(position) → ℝ³⊗ℝ³
```

2.3 Unit Systems

```
#units si      // meter, kilogram, second
#units cgs     // centimeter, gram, second
#units natural // ħ = c = k = 1
#units pixel   // screen coordinates
```

---

3. Vortex Definition

3.1 Basic Vortex Structure

```
Ω (name) {
    field {
        Φ : scalar field;
        Ψ : vector field;
    }
    
    parameter {
        // physical constants
    }
    
    equation {
        // laws of physics
    }
    
    initial {
        // initial conditions
    }
    
    boundary {
        // boundary conditions
    }
}
```

3.2 Example: Heat Equation

```
Ω (HeatConduction) {
    field {
        Φ : temperature;
    }
    
    parameter {
        α = 0.1;  // thermal diffusivity
    }
    
    equation {
        ∂Φ/∂t = α ∇²Φ;
    }
    
    initial {
        Φ(x,0) = 20.0;  // 20°C initial
    }
    
    boundary {
        Γ₁: Φ(0,t) = 100.0;   // left edge hot
        Γ₂: ∂Φ/∂x(L,t) = 0;   // right edge insulated
    }
}
```

3.3 Example: Navier-Stokes

```
Ω (Fluid) {
    field {
        Ψ : velocity field;
        p  : pressure;
    }
    
    parameter {
        ρ = 1000.0;  // density
        ν = 1e-6;    // viscosity
    }
    
    equation {
        ∂Ψ/∂t = - (Ψ·∇)Ψ - (1/ρ)∇p + ν∇²Ψ;
        ∇·Ψ = 0;  // incompressible
    }
}
```

---

4. Field Operators

4.1 Differential Operators

```
∇Φ     = gradient(Φ)        // ∂Φ/∂x, ∂Φ/∂y, ∂Φ/∂z
∇·Ψ    = divergence(Ψ)      // ∂Ψx/∂x + ∂Ψy/∂y + ∂Ψz/∂z
∇×Ψ    = curl(Ψ)           // rotational
∇²Φ    = laplacian(Φ)      // ∂²Φ/∂x² + ∂²Φ/∂y² + ∂²Φ/∂z²
∂Φ/∂t  = time_derivative(Φ)
DΨ/Dt  = material_derivative(Ψ) // ∂Ψ/∂t + (Ψ·∇)Ψ
```

4.2 Integral Operators

```
∫ f dV     = volume integral
∮ f dS     = closed surface integral
∫∫ f dA    = area integral
∫ f dt     = time integral
```

4.3 Special Vortex Operators

```
↻Ψ        = vorticity magnitude (‖∇×Ψ‖)
↯(Φ)      = shock wave (discontinuity)
∞(Ω)      = infinite domain extension
Ω₁ ⊕ Ω₂   = field superposition
Ω₁ ⊗ Ω₂   = interacting fields
```

---

5. Physics Modules

5.1 Fluid Dynamics

```
module Fluid {
    Ω (PotentialFlow) {
        // Potential flow
        ∇²Φ = 0;
        Ψ = ∇Φ;
    }
    
    Ω (Turbulence) {
        // RANS or LES models
        ∂Ψ/∂t + (Ψ·∇)Ψ = -∇p/ρ + ν∇²Ψ + ∇·τ;
    }
    
    Ω (Compressible) {
        ∂ρ/∂t + ∇·(ρΨ) = 0;
        ρ(∂Ψ/∂t + Ψ·∇Ψ) = -∇p + μ∇²Ψ + (μ/3)∇(∇·Ψ);
    }
}
```

5.2 Solid Mechanics

```
module Solid {
    Ω (Elasticity) {
        field { u : displacement; }
        equation {
            ρ ∂²u/∂t² = ∇·σ + F;
            σ = C : ε;
            ε = (∇u + (∇u)ᵀ)/2;
        }
    }
    
    Ω (Plasticity) {
        // Von Mises criterion
        ‖σ_dev‖ ≤ σ_yield;
    }
}
```

5.3 Electromagnetism

```
module EM {
    Ω (Maxwell) {
        ∇·E = ρ/ε₀;
        ∇·B = 0;
        ∇×E = -∂B/∂t;
        ∇×B = μ₀J + μ₀ε₀ ∂E/∂t;
    }
    
    Ω (Wave) {
        ∇²E - (1/c²) ∂²E/∂t² = 0;
    }
}
```

5.4 Thermodynamics

```
module Thermo {
    Ω (Heat) {
        ∂T/∂t = α∇²T + Q/ρc;
    }
    
    Ω (Convection) {
        ∂T/∂t + Ψ·∇T = α∇²T;
    }
}
```

---

6. Numerical Methods

6.1 Discretization

```
#discrete {
    method = fdm     // finite difference
           | fem     // finite element
           | fvm     // finite volume
           | sph;    // smoothed particle hydrodynamics
    
    grid = uniform | adaptive | unstructured;
    resolution = (nx, ny, nz);
}
```

6.2 Time Integration

```
#time {
    scheme = euler      // forward Euler
            | rk4      // Runge-Kutta 4
            | crank    // Crank-Nicolson
            | implicit;
    
    dt = 0.01;         // time step
    t_max = 10.0;      // total time
}
```

6.3 Example: FDM Heat Equation

```
Ω (Heat_FDM) {
    field { Φ: temperature; }
    equation { ∂Φ/∂t = α∇²Φ; }
    
    #discrete {
        method = fdm;
        grid = uniform(256, 256);
    }
    
    #time {
        scheme = crank;
        dt = 0.001;
        t_max = 1.0;
    }
}
```

---

7. Visualization

7.1 Render Pipeline

```
render Ω {
    style = field        // scalar field map
          | vector      // vector field arrows
          | streamline  // flow lines
          | particle    // particle traces
          | iso;        // isosurface
    
    colormap = jet | plasma | inferno | viridis | coolwarm;
    
    camera {
        position = (10, 10, 10);
        lookat = (0, 0, 0);
        up = (0, 1, 0);
    }
}
```

7.2 Field Visualization

```
Ω (VorticityVis) {
    field { Ψ: velocity; }
    
    render {
        style = streamline;
        seeds = 1000;     // number of streamlines
        color = ↻Ψ;       // vorticity magnitude
    }
}
```

7.3 Time Series

```
Ω (TimeSeries) {
    render {
        timeline = true;
        frame_rate = 60;
        export = "simulation_%04d.png";
    }
}
```

---

8. Coupling and Interaction

8.1 Field Coupling

```
Ω (FluidStructure) {
    field {
        Ψ : fluid velocity;
        u : solid displacement;
    }
    
    coupling {
        // Fluid-solid interface
        τ_f · n = τ_s · n;  // stress continuity
        Ψ = ∂u/∂t;          // velocity matching
    }
}
```

8.2 Multi-Physics

```
Ω (ThermoFluid) {
    field {
        Ψ : velocity;
        T : temperature;
    }
    
    equation {
        // Boussinesq approximation
        ∂Ψ/∂t + (Ψ·∇)Ψ = -∇p/ρ + ν∇²Ψ + β(T - T₀)g;
        ∂T/∂t + Ψ·∇T = α∇²T;
    }
}
```

---

9. Optimization

9.1 Performance Hints

```
#pragma parallel threads(256)
#pragma vectorize width(8)
#pragma unroll factor(4)
#pragma fastmath
```

9.2 Adaptive Refinement

```
#adaptive {
    refine = gradient(Φ) > threshold;
    coarsen = gradient(Φ) < threshold/4;
    max_depth = 8;
}
```

---

10. Validation

10.1 Analytical Verification

```
verify Ω_Simulation == Ω_Analytical {
    tolerance = 1e-6;
    norm = L2;
}
```

10.2 Experimental Validation

```
validate Ω_Simulation against "experiment_data.csv" {
    variable = temperature;
    metric = mse;
    threshold = 0.05;
}
```

---

11. Export Formats

11.1 Data Export

```
export Ω {
    format = vtk          // ParaView/VTK
           | ensight      // EnSight
           | tecplot     // Tecplot
           | csv;        // Comma separated
    
    variables = [Φ, Ψ, p];
    frequency = 10;       // every 10 timesteps
}
```

11.2 Shader Export

```
export Ω → Φ_Shader {
    target = glsl | hlsl | metal | spirv;
    
    // Convert physics field to real-time shader
    optimize = true;
}
```

---

12. Standard Library (vortex::core)

12.1 Basic Fields

```
namespace vortex::core {
    Ω (Uniform) ∀ (ℝ value) {
        Φ(x) = value;
    }
    
    Ω (LinearGradient) ∀ (ℝ³ direction, ℝ slope) {
        Φ(x) = slope * (x · direction);
    }
    
    Ω (Radial) ∀ (ℝ³ center, ℝ intensity) {
        Φ(x) = intensity / ‖x - center‖;
    }
    
    Ω (Vortex) ∀ (ℝ³ axis, ℝ strength) {
        Ψ(x) = strength × (axis × (x - center)) / ‖x - center‖²;
    }
    
    Ω (SineWave) ∀ (ℝ³ k, ℝ ω, ℝ A) {
        Φ(x,t) = A * sin(k·x - ω*t);
    }
}
```

12.2 Boundary Conditions

```
namespace vortex::boundary {
    Γ (Dirichlet) ∀ (Φ = value) { Φ = constant; }
    Γ (Neumann)   ∀ (∂Φ/∂n = value) { flux = constant; }
    Γ (Robin)     ∀ (∂Φ/∂n + hΦ = value) { mixed; }
    Γ (Periodic)  { Φ(0) = Φ(L); }
    Γ (Symmetry)  { ∂Φ/∂n = 0; Ψ·n = 0; }
    Γ (NoSlip)    { Ψ = 0; }
    Γ (FreeSlip)  { Ψ·n = 0; ∂(Ψ·t)/∂n = 0; }
}
```

12.3 Material Models

```
namespace vortex::material {
    Ω (Newtonian) ∀ (μ) {
        τ = μ(∇Ψ + (∇Ψ)ᵀ);
    }
    
    Ω (NonNewtonian) ∀ (μ₀, n) {
        μ = μ₀ * ‖∇Ψ‖ⁿ⁻¹;  // power law
    }
    
    Ω (Hookean) ∀ (E, ν) {
        σ = (E/(1+ν)) ε + (Eν/((1+ν)(1-2ν))) tr(ε)I;
    }
}
```

---

13. Error Handling

13.1 Physical Violations

```
#check {
    conservation_mass:     ∂ρ/∂t + ∇·(ρΨ) = 0;
    conservation_energy:   ∂E/∂t + ∇·(EΨ) = -∇·(pΨ) + ∇·(τ·Ψ) - ∇·q;
    
    courant_number:        ‖Ψ‖Δt/Δx < 1.0;
    divergence_free:       |∇·Ψ| < ε;
}
```

13.2 Diagnostics

```
#diagnostic {
    monitor residual(Φ);
    plot convergence;
    log energy;
}
```

---

14. Compilation Pipeline

```
1. Parse physical equations
2. Verify dimensional consistency
3. Discretize spatial operators
4. Select time integration scheme
5. Generate numerical kernel
6. Optimize for target hardware
7. Emit GPU code (HLSL/GLSL/Metal/SPIR-V)
8. Emit visualization passes
```

---

15. Design Philosophy

15.1 Core Principles

1. Physics First — Write equations, not code
2. Continuum Assumption — Fields are continuous until discretized
3. Dimensionally Safe — Unit mismatches are compile errors
4. Conservation Laws — Built-in validation
5. GPU Native — Born for parallel computation

15.2 Non-Goals

· Particle systems (use SPH module)
· Rigid body dynamics (use external solver)
· Collision detection (domain-specific)
· General purpose computing

---

16. Example Gallery

16.1 Smoke Simulation

```
Ω (Smoke) {
    field {
        Ψ : velocity;
        ρ : density;
        T : temperature;
    }
    
    equation {
        ∂Ψ/∂t = - (Ψ·∇)Ψ - ∇p + ν∇²Ψ + β(T - T₀)g;
        ∂ρ/∂t = - ∇·(ρΨ) + D∇²ρ;
        ∂T/∂t = - Ψ·∇T + α∇²T;
    }
    
    render {
        style = field;
        color = ρ;
        alpha = ρ/ρ_max;
    }
}
```

16.2 Ocean Waves

```
Ω (Ocean) {
    field {
        η : surface height;
        Φ : velocity potential;
    }
    
    equation {
        ∂η/∂t = ∂Φ/∂z;
        ∂Φ/∂t = -gη - ½‖∇Φ‖²;
        ∇²Φ = 0;  // depth domain
    }
    
    render {
        style = wave;
        spectrum = jonswap;
        wind_speed = 10.0;
        fetch = 100000.0;
    }
}
```

16.3 Magnetic Reconnection

```
Ω (Plasma) {
    field {
        B : magnetic field;
        Ψ : velocity;
    }
    
    equation {
        ∂B/∂t = ∇×(Ψ×B) + η∇²B;
        ∂Ψ/∂t = - (Ψ·∇)Ψ + (∇×B)×B/ρ + ν∇²Ψ;
    }
}
```

---

17. Future Extensions

17.1 Quantum Domain

```
Ω (Schrödinger) {
    field { Ψ : complex wavefunction; }
    equation {
        iħ ∂Ψ/∂t = -ħ²/2m ∇²Ψ + VΨ;
    }
}
```

17.2 Relativistic Domain

```
Ω (Einstein) {
    field { g : metric tensor; }
    equation {
        G_μν = 8πG T_μν;
    }
}
```

---

18. Conclusion

Vortex is the language of nature.

Every fluid is a program.
Every wave is a function.
Every vortex is a line of code.

The universe wrote its laws in mathematics.
We just compile them.

---

Ω ∮ ∇·Ψ dV = ∮ Ψ·n dS
The flux through the boundary equals the divergence within.

---

EOF — VORTEX v1.0 Specification
Write equations. Simulate universes.