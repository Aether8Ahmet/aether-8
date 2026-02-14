EUSL++ (Eternal Ultra Shading Language) — Language Specification v1.0

---

0. Preface

EUSL++ is not a shading language.
It is a mathematical abstraction machine.
Shader = function. Render pipeline = function composition.
GPU = lambda calculus machine.

This document defines the syntax, symbol set, type system, and compilation principles of EUSL++.

---

1. Alphabet and Symbols

1.1 Core Symbols

```
Φ  = shader / function
Γ  = input signature
Δ  = output signature
Σ  = render intent / target environment
Π  = graph / pipeline composition
∫  = compose / pipeline operator
∘  = function composition operator
→  = output direction / mapping
←  = input binding / parameter assignment
∈  = type membership / domain specification
∀  = universal quantification / generic
∃  = existential quantification
λ  = anonymous function / lambda
∂  = partial derivative
∇  = gradient / spatial derivative
Δ  = Laplacian (∇²)
·  = dot product / field access
⊗  = tensor product
⊕  = overlay / blending composition
⊛  = convolution
⊥  = bottom type / error / unreachable
⊤  = top type / any
⊢  = entails / test assertion
≡  = equivalence / identity
≠  = not equal
≤  = less than or equal / roughness/metallic constraint
≥  = greater than or equal
√  = square root / normalize
∑  = summation / accumulation
∏  = product / tensor field
∫∫ = double integral / area sampling
```

1.2 Reserved Keywords

```
shader    → Φ
input     → Γ
output    → Δ
intent    → Σ
graph     → Π
compose   → ∫
test      → ⊢
import    → ⟸
export    → ⟹
uniform   → μ
varying   → ν
sampler   → σ
texture   → τ
buffer    → β
```

---

2. Type System

2.1 Primitive Types

```
R     = real number (f32)
R²    = vec2 (float2)
R³    = vec3 (float3)
R⁴    = vec4 (float4)
Rⁿ    = dynamic vector
Mⁿ    = matrix n×n
ℕ     = integer (u32)
𝔹     = boolean
```

2.2 Spatial Types

```
P²    = 2D position
P³    = 3D position
N²    = 2D normal
N³    = 3D normal
UV    = texture coordinate
T²    = 2D texture sample
T³    = 3D texture sample
C³    = RGB color
C⁴    = RGBA color
```

2.3 Semantic Types

```
Γ(Φ)  = input signature of shader Φ
Δ(Φ)  = output signature of shader Φ
Σ(Φ)  = render intent of shader Φ
μ(Φ)  = uniform parameters of Φ
ν(Φ)  = varying / interpolated parameters of Φ
```

2.4 Type Constraints

```
x ∈ R   = x is a real number
x ∈ [a,b] = x is bounded in interval [a,b]
v ∈ R³ = v is a 3D vector
v ∈ N³ = v is a normalized 3D vector (‖v‖ = 1)
M ∈ M⁴ = M is a 4x4 matrix
```

---

3. Shader Definition

3.1 Atomic Shader

```
Φ (name) {
    Γ { type identifier; ... }
    Δ { type identifier; ... }
    Σ { ... }
    
    λ(Γ) → Δ {
        // function body
    }
}
```

Example:

```
Φ (SimpleColor) {
    Γ {
        R³ position : POSITION;
        R³ normal   : NORMAL;
    }
    
    Δ {
        C⁴ color : SV_Target;
    }
    
    λ(Γ) → Δ {
        color = R⁴(1.0, 0.5, 0.2, 1.0);
    }
}
```

3.2 Shader Composition

```
Φ_Composite = Φ_A ∘ Φ_B ∘ Φ_C
Φ_Specular = Φ_PBR ∘ { metallic = 1.0, roughness = 0.1 }
Φ_Full = ∫(Φ_A, Φ_B, Φ_C)  // sequential composition
```

3.3 Parameterized Shader

```
Φ (PBR) ∀ (R metallic, R roughness) {
    Γ {
        C³ albedo;
        N³ normal;
        R³ view;
        R³ light;
    }
    
    Δ { C⁴ color; }
    
    λ(Γ) → Δ {
        R³ L = normalize(light);
        R³ V = normalize(view);
        R³ N = normal;
        R³ H = normalize(L + V);
        
        R NdotL = max(0.0, dot(N, L));
        R NdotH = max(0.0, dot(N, H));
        
        R D = (roughness + 1.0) * pow(NdotH, roughness) / (2.0 * π);
        R G = 1.0 / (pow(NdotL, 2.0) + 0.5);
        R³ F = albedo + (1.0 - albedo) * pow(1.0 - NdotV, 5.0);
        
        R³ specular = D * G * F;
        R³ diffuse = albedo * (1.0 - metallic) / π;
        
        color = R⁴(diffuse + specular, 1.0);
    }
}
```

---

4. Intent System (Σ)

4.1 Intent Declaration

```
Σ {
    T: target_hardware;
    Q: quality_level;
    F: fallback_strategy;
    V: version_constraint;
}
```

4.2 Target Hardware (T)

```
T = desktop_g3d   // NVIDIA/AMD desktop
T = desktop_vk    // Vulkan native
T = mobile_gles   // OpenGL ES
T = mobile_mtl    // Apple Metal
T = console_ps    // PlayStation
T = console_xb    // Xbox
T = web_gl        // WebGL
T = web_gpu       // WebGPU
T = vr_platform   // VR headsets
T = cinematic     // Offline renderer
```

4.3 Quality Level (Q)

```
Q = perf_low     // performance priority
Q = perf_med     // balanced
Q = perf_high    // quality priority
Q = rt_basic     // ray tracing, basic effects
Q = rt_full      // full ray tracing
Q = pt           // path tracing
```

4.4 Fallback (F)

```
F = none         // no fallback, error if unsupported
F = auto         // automatic simplification
F = manual(Φ)    // explicit fallback shader
```

Example:

```
Σ {
    T = desktop_vk;
    Q = rt_full;
    F = auto;
}
```

4.5 Intent Polymorphism

```
Φ_Adaptive ∀ (Σ S) {
    if (S.Q == rt_full) {
        ∫(Φ_Base, Φ_RTShadows, Φ_RTReflections)
    } else if (S.Q == perf_high) {
        ∫(Φ_Base, Φ_ShadowMaps, Φ_CubeMaps)
    } else {
        Φ_Base
    }
}
```

---

5. Graph System (Π)

5.1 Graph Declaration

```
Π (name) {
    node id : Φ [parameters];
    edge src -> dst [port];
    
    node:id → Σ // graph-level intent
}
```

5.2 Node Definition

```
Π PostProcess {
    node S : SceneColor;
    node B : GaussianBlur { radius = 5.0 };
    node T : TonemapACES;
    node O : Output;
    
    S → B → T → O;
}
```

5.3 Parametric Graph

```
Π (Bloom) ∀ (R intensity, R radius) {
    node I : Input;
    node B : GaussianBlur { radius = radius };
    node M : Multiply { factor = intensity };
    node A : Add;
    node O : Output;
    
    I → B → M → A;
    I → A;
    A → O;
}
```

5.4 Graph Composition

```
Π_Full = Π_Base ∘ Π_Post ∘ Π_UI
Π_Full = ∫(Π_Base, Π_Post, Π_UI)
```

---

6. Mathematical Operators

6.1 Vector Operators

```
v · w      = dot(v, w)
v ⊗ w      = outer product
‖v‖        = length(v)
√v         = normalize(v)
v̂          = normalize(v)
v × w      = cross(v, w)
```

6.2 Matrix Operators

```
M¹         = transpose(M)
M⁻¹        = inverse(M)
det(M)     = determinant
tr(M)      = trace
M ⊗ N      = tensor product
```

6.3 Calculus Operators

```
∂f/∂x      = partial derivative
∇f         = gradient
∇·F        = divergence
∇×F        = curl
Δf         = Laplacian (∇²)
∫ f dx     = integral
∫∫ f dA    = double integral / area sampling
```

6.4 Sampling Operators

```
τ(s, uv)   = texture sample
τ(s, uv, lod) = texture sample with LOD
σ(filter)  = sampler state
⨂(kernel)  = convolution
⨁(a, b)    = blend / overlay
```

---

7. Shader Composition Laws

7.1 Identity

```
Φ_Identity = λ(x) → x
Φ ∘ I = I ∘ Φ = Φ
```

7.2 Associativity

```
(Φ_A ∘ Φ_B) ∘ Φ_C = Φ_A ∘ (Φ_B ∘ Φ_C)
∫(Φ_A, Φ_B, Φ_C) = ∫(∫(Φ_A, Φ_B), Φ_C)
```

7.3 Commutativity (Conditional)

```
Φ_A ∘ Φ_B ≠ Φ_B ∘ Φ_A  // generally non-commutative
Φ_A ⊕ Φ_B = Φ_B ⊕ Φ_A  // blending is commutative
```

7.4 Distribution

```
Φ_A ∘ (Φ_B ⊕ Φ_C) = (Φ_A ∘ Φ_B) ⊕ (Φ_A ∘ Φ_C)
(Φ_A ⊕ Φ_B) ∘ Φ_C = (Φ_A ∘ Φ_C) ⊕ (Φ_B ∘ Φ_C)
```

---

8. Memory and Buffer Model

8.1 Buffer Declaration

```
β (name) {
    layout = std140 | std430 | packed;
    access = read | write | readwrite;
    binding = ℕ;
    
    members { type identifier; ... }
}
```

8.2 Uniform Buffer

```
β (PerFrame) {
    layout = std140;
    access = read;
    binding = 0;
    
    members {
        M⁴ viewProjection;
        M⁴ view;
        M⁴ projection;
        R³ cameraPosition;
        R³ ambientColor;
    }
}
```

8.3 Storage Buffer

```
β (Particles) {
    layout = std430;
    access = readwrite;
    binding = 1;
    
    members {
        R³ position[];
        R³ velocity[];
        R⁴ color[];
        R lifetime[];
    }
}
```

8.4 Texture Declaration

```
τ (name) {
    type = tex2d | tex3d | texcube | tex2darray;
    format = rgba8 | rgba16f | rgba32f | depth;
    sample = σ(filter);
    binding = ℕ;
}
```

8.5 Sampler Declaration

```
σ (name) {
    filter = nearest | linear | anisotropic;
    address = repeat | mirror | clamp | border;
    lod = (min, max);
    anisotropy = ℕ;
}
```

---

9. Compute Shaders

9.1 Compute Kernel

```
Φ (Kernel) {
    Γ {
        β input;
        β output;
    }
    
    Σ {
        T = compute;
        threads = (X, Y, Z);
    }
    
    λ(Γ) → ⊥ {
        ivec3 gid = threadId();
        ivec3 num = threadCount();
        
        output[gid] = f(input[gid]);
    }
}
```

9.2 Thread Dispatch

```
Σ {
    T = compute;
    dispatch = (256, 1, 1);
    threads = (8, 8, 1);  // thread group size
}
```

9.3 Shared Memory

```
β (Shared) {
    layout = shared;
    size = ℕ;
    members { type cache[]; }
}
```

---

10. Ray Tracing Extensions

10.1 Ray Generation Shader

```
Φ (RayGen) {
    Σ { Q = rt_full; }
    
    λ() → ⊥ {
        τ(accel) → ray;
        trace(ray, 0.0, 10000.0);
    }
}
```

10.2 Hit Shader

```
Φ (ClosestHit) {
    Γ {
        R³ hitPoint;
        R³ hitNormal;
        τ(material);
        σ(sampler);
    }
    
    λ(Γ) → C³ {
        return τ(material, UV, 0.0);
    }
}
```

10.3 Miss Shader

```
Φ (Miss) {
    λ() → C³ {
        return C³(0.1, 0.1, 0.2);  // sky color
    }
}
```

10.4 Acceleration Structure

```
β (TLAS) {
    type = tlas;
    instances = β(Instances);
}

β (BLAS) {
    type = blas;
    vertices = β(Vertices);
    indices = β(Indices);
    flags = opaque | double_sided;
}
```

---

11. Shader Testing (⊢)

11.1 Test Assertion

```
⊢ (name) {
    Φ = target_shader;
    Γ = test_input;
    
    Δ_expected = reference;
    Δ_actual = Φ(Γ);
    
    assert Δ_actual ≡ Δ_expected within ε;
}
```

11.2 Unit Test

```
⊢ (Metal_Roughness_0) {
    Φ = PBR;
    Γ = {
        albedo = R³(1.0, 0.8, 0.2);
        metallic = 1.0;
        roughness = 0.0;
        normal = R³(0.0, 0.0, 1.0);
        view = R³(0.0, 0.0, 1.0);
        light = R³(1.0, 1.0, 1.0);
    };
    
    Δ_actual = Φ(Γ);
    assert Δ_actual.r > 0.9;
    assert Δ_actual.g > 0.7;
    assert Δ_actual.b > 0.1;
}
```

11.3 Performance Test

```
⊢ (Performance_Baseline) {
    Φ = ComplexShader;
    iterations = 10000;
    
    time_ns = benchmark(Φ, iterations);
    assert time_ns < 1_000_000;
}
```

11.4 Visual Test

```
⊢ (Visual_Regression) {
    Φ = PostProcess;
    τ_input = texture("reference_input.png");
    
    τ_output = Φ(τ_input);
    τ_reference = texture("reference_output.png");
    
    R mse = MSE(τ_output, τ_reference);
    assert mse < 0.001;
}
```

---

12. Module System

12.1 Import

```
⟸ "eusl/core/math.eusl"
⟸ "eusl/core/color.eusl"
⟸ "project/shaders/pbr.eusl" as PBR
⟸ "project/textures/wood.eusl" :: τ_wood
```

12.2 Export

```
⟹ Φ_PBR
⟹ β_PerFrame
⟹ Π_PostProcess
```

12.3 Namespace

```
namespace eusl::rtx {
    Φ (RayQuery) { ... }
    β (AccelStruct) { ... }
}
```

---

13. Compilation Model

13.1 Compilation Phases

```
1. Lexical Analysis     → Token stream
2. Symbol Resolution    → Abstract Syntax Tree
3. Intent Analysis      → Σ specialization
4. Type Checking        → Γ/Δ validation
5. Optimization         → IR transformation
6. Code Generation      → Target bytecode
```

13.2 Specialization Rules

```
∀ Φ, Σ → Φ_Σ  // specialize shader for intent

Rule 1: if Σ.Q == perf_low:
    disable anisotropic filtering
    reduce sample count
    simplify lighting model

Rule 2: if Σ.T == mobile:
    disable compute shaders
    use half precision
    reduce register pressure

Rule 3: if Σ.T == web:
    restrict to GLSL ES 3.0
    limit uniform count
    no storage buffers
```

13.3 Optimization Guarantees

```
Φ_Original ≈ Φ_Optimized  // bitwise identical?
Φ_Original ≡ Φ_Optimized within ε  // perceptually identical

#pragma precision(high | medium | low)
#pragma fastmath(on | off)
#pragma denormals(flush | keep)
```

---

14. Error Handling

14.1 Error Types

```
⊥_syntax      = malformed expression
⊥_type        = type mismatch
⊥_binding     = invalid resource binding
⊥_intent      = unsupported target/quality
⊥_link        = missing symbol/import
⊥_resource    = resource limit exceeded
```

14.2 Error Propagation

```
Φ_A ∘ Φ_B → if Φ_B fails: ⊥_pipeline
Φ_A ⊕ Φ_B → if Φ_B fails: Φ_A  // blend fallback
```

14.3 Diagnostic Information

```
#error   "Custom error message"
#warning "Deprecated feature"
#pragma message "Compiling for " + Σ.T
```

---

15. Shader Variants

15.1 Conditional Compilation

```
#if Σ.Q == rt_full
    #define USE_RAY_TRACING 1
    #include "rtx_shadows.eusl"
#else
    #include "shadow_maps.eusl"
#endif
```

15.2 Permutation Generation

```
∀ metallic ∈ [0.0, 1.0], step 0.1
∀ roughness ∈ [0.0, 1.0], step 0.1
    Φ_PBR { metallic, roughness }
```

15.3 Variant Selection

```
Φ_Selected = select_variant(Φ, {
    metallic = 0.5,
    roughness = 0.2,
    Σ = desktop_rt
})
```

---

16. Reflection and Introspection

16.1 Shader Metadata

```
Φ (PBR) {
    #author = "EUSL++ Team"
    #version = 1.2
    #category = "surface"
    #tags = ["pbr", "metal", "roughness"]
}
```

16.2 Runtime Query

```
info = reflect(Φ_PBR)
info.Γ  // input parameters
info.Δ  // output parameters
info.Σ  // supported intents
info.μ  // uniform buffers
info.τ  // texture bindings
```

---

17. Language Bindings

17.1 C++ Integration

```
eusl::Shader shader = eusl::compile(R"(
    Φ (MyShader) { ... }
)");

eusl::Buffer frameData = eusl::createBuffer(β_PerFrame);
eusl::Texture albedoMap = eusl::loadTexture("albedo.png");
eusl::Pipeline pipeline = eusl::createPipeline(Π_Scene);

pipeline.bind(shader);
pipeline.bind(frameData);
pipeline.bind(albedoMap, 0);
pipeline.dispatch();
```

17.2 Rust Integration

```
let shader = eusl::compile!("
    Φ (MyShader) { ... }
");

let pipeline = eusl::Pipeline::new()
    .attach(shader)
    .attach_buffer(per_frame)
    .attach_texture(albedo_map, 0)
    .build();
```

---

18. Backend Targets

18.1 SPIR-V (Vulkan)

```
euslc shader.eusl --target spirv --stage vertex --o vert.spv
euslc shader.eusl --target spirv --stage fragment --o frag.spv
```

18.2 DXIL (DirectX 12)

```
euslc shader.eusl --target dxil --stage vs --o vertex.dxil
euslc shader.eusl --target dxil --stage ps --o pixel.dxil
```

18.3 Metal Shading Language

```
euslc shader.eusl --target msl --stage vertex --o vertex.metal
euslc shader.eusl --target msl --stage fragment --o fragment.metal
```

18.4 GLSL (OpenGL)

```
euslc shader.eusl --target glsl --stage vert --o vertex.glsl
euslc shader.eusl --target glsl --stage frag --o fragment.glsl
```

18.5 C++ (Software Fallback)

```
euslc shader.eusl --target cpp --o software_shader.cpp
// SIMD-optimized software rasterization
```

---

19. Standard Library (eusl::core)

19.1 Math

```
namespace eusl::math {
    π = 3.14159265359
    ε = 1e-6
    
    Φ (radians) ∀ (R deg) → R
    Φ (degrees) ∀ (R rad) → R
    Φ (pow) ∀ (R x, R y) → R
    Φ (exp) ∀ (R x) → R
    Φ (log) ∀ (R x) → R
    Φ (sin) ∀ (R x) → R
    Φ (cos) ∀ (R x) → R
    Φ (tan) ∀ (R x) → R
    Φ (asin) ∀ (R x) → R
    Φ (acos) ∀ (R x) → R
    Φ (atan) ∀ (R x) → R
    Φ (atan2) ∀ (R y, R x) → R
    
    Φ (lerp) ∀ (R a, R b, R t) → R
    Φ (smoothstep) ∀ (R a, R b, R x) → R
    Φ (clamp) ∀ (R x, R a, R b) → R
    Φ (fract) ∀ (R x) → R
    Φ (floor) ∀ (R x) → R
    Φ (ceil) ∀ (R x) → R
    Φ (mod) ∀ (R x, R y) → R
    Φ (min) ∀ (R a, R b) → R
    Φ (max) ∀ (R a, R b) → R
    Φ (abs) ∀ (R x) → R
    Φ (sign) ∀ (R x) → R
}
```

19.2 Vector

```
namespace eusl::vector {
    Φ (dot) ∀ (Rⁿ a, Rⁿ b) → R
    Φ (cross) ∀ (R³ a, R³ b) → R³
    Φ (length) ∀ (Rⁿ v) → R
    Φ (distance) ∀ (Rⁿ a, Rⁿ b) → R
    Φ (normalize) ∀ (Rⁿ v) → Rⁿ
    Φ (reflect) ∀ (Rⁿ i, Rⁿ n) → Rⁿ
    Φ (refract) ∀ (Rⁿ i, Rⁿ n, R eta) → Rⁿ
    Φ (faceforward) ∀ (Rⁿ n, Rⁿ i, Rⁿ ng) → Rⁿ
}
```

19.3 Matrix

```
namespace eusl::matrix {
    Φ (transpose) ∀ (Mⁿ m) → Mⁿ
    Φ (inverse) ∀ (Mⁿ m) → Mⁿ
    Φ (determinant) ∀ (Mⁿ m) → R
    Φ (trace) ∀ (Mⁿ m) → R
    
    Φ (translate) ∀ (R³ v) → M⁴
    Φ (rotate) ∀ (R angle, R³ axis) → M⁴
    Φ (scale) ∀ (R³ v) → M⁴
    
    Φ (lookAt) ∀ (R³ eye, R³ center, R³ up) → M⁴
    Φ (perspective) ∀ (R fov, R aspect, R near, R far) → M⁴
    Φ (orthographic) ∀ (R l, R r, R b, R t, R n, R f) → M⁴
}
```

19.4 Color

```
namespace eusl::color {
    Φ (rgb2hsv) ∀ (C³ rgb) → R³
    Φ (hsv2rgb) ∀ (R³ hsv) → C³
    Φ (rgb2luma) ∀ (C³ rgb) → R
    Φ (srgb2linear) ∀ (C³ srgb) → C³
    Φ (linear2srgb) ∀ (C³ linear) → C³
    
    Φ (tonemap_aces) ∀ (C³ hdr) → C³
    Φ (tonemap_reinhard) ∀ (C³ hdr) → C³
    Φ (tonemap_uncharted) ∀ (C³ hdr) → C³
    Φ (tonemap_filmic) ∀ (C³ hdr) → C³
}
```

---

20. Language Limitations

20.1 Hardware Limits

```
max_texture_size = 16384
max_cubemap_size = 16384
max_render_targets = 8
max_uniform_blocks = 16
max_storage_blocks = 8
max_texture_units = 32
max_compute_threads = (1024, 1024, 64)
max_thread_group_size = 1024
```

20.2 Recursion

```
// Recursion is prohibited in EUSL++
// Use iteration or bounded loops instead

#error "Recursive call detected"
```

20.3 Dynamic Allocation

```
// No dynamic memory allocation
// All buffers must be sized at compile time

β (Dynamic) {  // ERROR
    type = storage;
    members { R data[]; }  // invalid without size
}
```

---

21. Versioning and Compatibility

21.1 Language Version

```
#version EUSL++ 1.0
```

21.2 Feature Detection

```
#ifdef EUSL_RT
    // Ray tracing supported
#endif

#ifdef EUSL_COMPUTE
    // Compute shaders supported
#endif

#ifdef EUSL_FP16
    // Half precision supported
#endif
```

21.3 Deprecation

```
Φ (OldShader) {
    #deprecated("Use Φ_PBR instead")
}
```

---

22. Formal Grammar (BNF)

```
<shader>          ::= "Φ" "(" <identifier> ")" [ "∀" "(" <params> ")" ] "{" <body> "}"
<graph>           ::= "Π" "(" <identifier> ")" "{" <node>* <edge>* "}"
<intent>          ::= "Σ" "{" <target> <quality> <fallback> "}"
<type>            ::= "R" | "R²" | "R³" | "R⁴" | "M⁴" | "C³" | "C⁴" | <identifier>
<expression>      ::= <literal> | <identifier> | <call> | <binary> | <unary> | "(" <expression> ")"
<binary>          ::= <expression> ("+" | "-" | "*" | "/" | "·" | "∘" | "⊕") <expression>
<composition>     ::= <expression> ("∘" | "∫") <expression>
```

---

23. Design Philosophy

23.1 Principles

1. Shader is Function — No objects, no inheritance, only transformation
2. Explicit is Better — No implicit conversions, no magic
3. Intent First — Target environment declared upfront
4. Mathematics Native — Mathematical notation first class
5. Zero Cost Abstraction — Higher level constructs compile to optimal native code

23.2 Non-Goals

· Object oriented programming
· Runtime reflection (compile-time only)
· Garbage collection
· Dynamic code generation
· Full Turing completeness (bounded loops only)

---

24. Conclusion

EUSL++ is not just a shading language.

It is a mathematical notation for image synthesis.

Every shader is a theorem.
Every render is a proof.
Every pixel is a computation.

Φ ∘ Π ∘ Σ → ∞

---

EOF — EUSL++ v1.0 Specification
Eternal. Ultra. Shading.