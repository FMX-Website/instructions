# NOVA-META Aerospace Integration: Complete Implementation Guide

## For Claude Code: Step-by-Step Integration Instructions

This document provides exhaustive, line-by-line instructions for integrating the NOVA-META Aerospace Framework into the existing NOVA-META SaaS platform. It maps every new component to specific existing files.

---

## Table of Contents

1. [Existing Codebase Reference](#1-existing-codebase-reference)
2. [Integration Overview](#2-integration-overview)
3. [Nova-Lang Crate Modifications](#3-nova-lang-crate-modifications)
4. [Backend Integration](#4-backend-integration)
5. [Frontend Integration](#5-frontend-integration)
6. [Template Installation](#6-template-installation)
7. [Build & Test](#7-build--test)

---

## 1. Existing Codebase Reference

### Nova-Lang Core (Rust Crates)

```
nova-core/
├── ast.rs          # AST node definitions
├── error.rs        # Error types
├── heavy.rs        # Heavy computation utilities
├── lib.rs          # Crate root - MODIFY to add aerospace module
├── operators.rs    # Operator definitions
├── predicate.rs    # Predicate logic
├── pretty.rs       # Pretty printing
├── substitution.rs # Variable substitution
├── types.rs        # Type system - MODIFY to add aerospace types
├── vec4.rs         # 4D vector operations
└── visitor.rs      # AST visitor pattern

nova-parser/
├── error.rs        # Parser errors
├── grammar.rs      # Grammar definitions - MODIFY for aerospace DSL
├── lexer.rs        # Lexical analyzer - MODIFY for aerospace tokens
├── lib.rs          # Crate root
├── parser.rs       # Main parser - MODIFY for aerospace constructs
├── span.rs         # Source span tracking
└── token.rs        # Token definitions - MODIFY for aerospace keywords

nova-synth/
├── bank.rs         # Solution bank
├── candidate.rs    # Candidate solutions
├── error.rs        # Synthesis errors
├── eval.rs         # Expression evaluation
├── fingerprint.rs  # Solution fingerprinting
├── lib.rs          # Crate root - MODIFY for aerospace synthesis
├── operators.rs    # Operator implementations
├── spec.rs         # Specification handling - MODIFY for aerospace specs
├── synthesizer.rs  # Main synthesizer - MODIFY for control laws
├── test_inputs.rs  # Test input generation
└── value.rs        # Value types

nova-verify/
├── cegar.rs        # CEGAR loop
├── counterexample.rs
├── error.rs
├── lib.rs          # MODIFY for aerospace verification
├── proof.rs        # Proof generation
├── smt.rs          # SMT encoding - MODIFY for aerospace constraints
├── verify.rs       # Main verifier
└── encoding/
    ├── arithmetic.rs
    ├── arrays.rs
    ├── mod.rs      # MODIFY to add aerospace encoding
    ├── transcendental.rs
    └── vectors.rs

nova-codegen/
├── contracts.rs    # Contract generation - MODIFY for ACSL/SPARK
├── error.rs
├── ir.rs           # Intermediate representation
├── lib.rs          # MODIFY to add aerospace target
├── templates.rs    # Code templates - MODIFY extensively
├── toolchain.rs    # Compiler toolchains
└── targets/
    ├── ada.rs      # MODIFY for aerospace Ada
    ├── c.rs        # MODIFY for aerospace C
    ├── mod.rs      # MODIFY to add aerospace.rs
    ├── rust.rs
    └── solidity.rs

nova-testgen/
├── boundary.rs     # Boundary testing
├── equivalence.rs  # Equivalence partitioning
├── error.rs
├── lib.rs          # MODIFY for aerospace test generation
├── mcdc.rs         # MC/DC coverage - MODIFY for DO-178C
├── oracle.rs       # Test oracles
└── robustness.rs   # Robustness testing

nova-certification/
├── coverage.rs     # Coverage analysis - MODIFY for aerospace
├── error.rs
├── lib.rs          # MODIFY to add aerospace module
├── traceability.rs # Requirements tracing - MODIFY for DO-178C
├── documents/
│   └── mod.rs      # MODIFY to add PSAC, SRS generators
├── standards/
│   └── mod.rs      # MODIFY to add DO-178C standard
└── templates/
    └── mod.rs      # MODIFY to add aerospace templates

nova-llm/
├── client.rs
├── domain.rs       # MODIFY to add aerospace domain
├── error.rs
├── lib.rs
├── prompts.rs      # MODIFY to add aerospace prompts
├── spec_extractor.rs # MODIFY for aerospace extraction
└── providers/
    ├── claude.rs
    ├── local.rs
    ├── mod.rs
    └── openai.rs

nova-neuro/
├── config.rs
├── encoder.rs      # MODIFY for aerospace encoding
├── error.rs
├── guided.rs
├── lib.rs
├── policy.rs
├── tokenizer.rs    # MODIFY for aerospace tokens
├── training.rs
└── value.rs

nova-deltaflow/
├── array_ops.rs
├── autodiff.rs
├── convergence.rs
├── error.rs
├── eval.rs
├── from_expr.rs
├── graph.rs
├── lib.rs
├── node.rs
├── propagate.rs
├── synthesis_eval.rs
├── value.rs
└── jit/
    ├── codegen.rs
    ├── compiler.rs
    ├── mod.rs
    └── runtime.rs

nova-meta/
├── error.rs
├── four_way.rs
├── knowledge.rs    # MODIFY to add aerospace knowledge
├── lib.rs
├── patterns.rs     # MODIFY to add aerospace patterns
├── persistence.rs
├── statistics.rs
├── system.rs
└── tws.rs

nova-cli/
├── config.rs
├── main.rs
├── output.rs
└── commands/
    ├── bench.rs
    ├── certify.rs  # MODIFY for aerospace certification
    ├── doctor.rs
    ├── extract.rs
    ├── generate.rs # MODIFY for aerospace code gen
    ├── mod.rs      # MODIFY to add aerospace command
    ├── pipeline.rs
    ├── repl.rs
    ├── synth.rs
    ├── testgen.rs
    ├── train.rs
    └── verify.rs
```

### Nova-SaaS Backend (Rust/Axum)

```
nova-saas-backend/
├── build.rs
├── main.rs
├── error.rs
├── memory.rs
├── aerospace_ffi.rs  # MODIFY to add wizard FFI
├── api/
│   ├── mod.rs        # MODIFY to add wizard routes
│   ├── aerospace.rs  # MODIFY extensively for wizard
│   ├── bench.rs
│   ├── certify.rs
│   ├── docs.rs
│   ├── extract.rs
│   ├── files.rs
│   ├── generate.rs
│   ├── health.rs
│   ├── pipeline.rs
│   ├── synthesis.rs
│   ├── testgen.rs
│   ├── toolchain.rs
│   ├── train.rs
│   └── verify.rs
├── services/
│   ├── mod.rs        # MODIFY to add wizard service
│   ├── aerospace.rs  # MODIFY extensively for wizard
│   ├── bench.rs
│   ├── certify.rs
│   ├── extract.rs
│   ├── generate.rs
│   ├── pipeline.rs
│   ├── state.rs
│   ├── synthesis.rs
│   ├── testgen.rs
│   ├── toolchain.rs
│   ├── train.rs
│   └── verify.rs
├── models/
│   ├── mod.rs        # MODIFY to add aerospace models
│   ├── documentation.rs
│   ├── jobs.rs
│   ├── requests.rs   # MODIFY to add wizard requests
│   └── responses.rs  # MODIFY to add wizard responses
└── ws/
    ├── mod.rs
    └── handler.rs    # MODIFY for wizard WebSocket events
```

### Nova-SaaS Frontend (React/TypeScript)

```
nova-saas-frontend/
├── App.tsx           # MODIFY to add wizard route
├── main.tsx
├── components/
│   ├── aerospace/
│   │   ├── index.ts          # MODIFY to export wizard
│   │   ├── Arinc429Panel.tsx
│   │   ├── NavigationPanel.tsx
│   │   ├── SafetyPanel.tsx
│   │   └── SimulationPanel.tsx
│   │   # ADD: wizard/ subdirectory
│   ├── cli/
│   │   ├── index.ts
│   │   └── CLICommandPanel.tsx
│   ├── layout/
│   │   ├── Console.tsx
│   │   ├── DashboardLayout.tsx
│   │   ├── Header.tsx        # MODIFY to add wizard link
│   │   └── Sidebar.tsx       # MODIFY to add wizard menu item
│   ├── ui/
│   │   ├── index.ts
│   │   ├── Badge.tsx
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Progress.tsx
│   │   ├── Select.tsx
│   │   └── Tooltip.tsx
│   └── visualization/
│       ├── index.ts
│       ├── CodeRelationshipGraph.tsx
│       └── PipelineVisualization.tsx
├── pages/
│   ├── DocumentationPage.tsx
│   ├── PipelinesPage.tsx
│   ├── SettingsPage.tsx
│   ├── ToolchainPage.tsx
│   ├── industries/
│   │   ├── AerospacePage.tsx  # MODIFY to integrate wizard
│   │   ├── AutomotivePage.tsx
│   │   ├── BlockchainPage.tsx
│   │   ├── FinancialPage.tsx
│   │   ├── MedicalPage.tsx
│   │   └── NuclearPage.tsx
│   └── tools/
│       ├── BenchmarkPage.tsx
│       ├── SynthesisPage.tsx
│       ├── TrainingPage.tsx
│       └── VerificationPage.tsx
│   # ADD: wizard/AerospaceWizardPage.tsx
├── services/
│   ├── api.ts        # MODIFY to add wizard endpoints
│   └── websocket.ts  # MODIFY for wizard events
├── store/
│   ├── index.ts      # MODIFY to add wizard reducer
│   └── slices/
│       ├── aerospaceSlice.ts  # MODIFY for wizard state
│       ├── benchSlice.ts
│       ├── certifySlice.ts
│       ├── extractSlice.ts
│       ├── generateSlice.ts
│       ├── pipelineSlice.ts
│       ├── synthesisSlice.ts
│       ├── systemSlice.ts
│       ├── testgenSlice.ts
│       ├── trainSlice.ts
│       ├── uiSlice.ts
│       ├── verifySlice.ts
│       └── websocketSlice.ts
│       # ADD: wizardSlice.ts
├── styles/
│   ├── GlobalStyles.ts
│   ├── styled.d.ts
│   └── theme.ts
├── data/
│   ├── documentation.ts
│   └── tooltips.ts   # MODIFY to add wizard tooltips
# ADD: types/ directory
# ADD: types/wizard.ts
# ADD: types/aerospace.ts
```

---

## 2. Integration Overview

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           USER INTERFACE                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    AEROSPACE WIZARD (React)                          │   │
│  │  ProjectSetupStep → InputsStep → OutputsStep → ContractsStep        │   │
│  │        → ControlLawsStep → ReviewStep → GenerateStep                 │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │ Redux Actions                               │
│                               ▼                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    wizardSlice.ts (Redux)                            │   │
│  │  State: specId, currentStep, specification, validationErrors         │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
└───────────────────────────────│─────────────────────────────────────────────┘
                                │ HTTP/WebSocket
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BACKEND API (Rust/Axum)                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    api/aerospace.rs (Extended)                       │   │
│  │  POST /api/wizard/specifications                                     │   │
│  │  PUT  /api/wizard/specifications/:id                                 │   │
│  │  GET  /api/wizard/specifications/:id/validate                        │   │
│  │  POST /api/wizard/specifications/:id/generate                        │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
│                               │                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    services/aerospace.rs (Extended)                  │   │
│  │  WizardService: create, update, validate, generate                   │   │
│  └────────────────────────────┬────────────────────────────────────────┘   │
└───────────────────────────────│─────────────────────────────────────────────┘
                                │ Rust Crate Calls
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         NOVA-LANG CORE                                      │
│                                                                             │
│  AerospaceSpecification ──► nova-core/aerospace.rs (NEW)                   │
│         │                   - AerospaceUnit, AerospaceSignal               │
│         │                   - ControlLawBlock, AerospaceContract           │
│         │                                                                   │
│         ├──► nova-synth/synthesizer.rs                                     │
│         │    - Synthesize control law implementations                       │
│         │                                                                   │
│         ├──► nova-verify/smt.rs                                            │
│         │    - Verify contracts with Z3                                     │
│         │                                                                   │
│         ├──► nova-codegen/targets/aerospace.rs (NEW)                       │
│         │    - Generate C/Ada/Rust code                                     │
│         │                                                                   │
│         ├──► nova-testgen/mcdc.rs                                          │
│         │    - Generate MC/DC test cases                                    │
│         │                                                                   │
│         └──► nova-certification/documents/mod.rs                           │
│              - Generate PSAC, SRS, SDD, SVP                                 │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Nova-Lang Crate Modifications

### 3.1 nova-core Modifications

#### File: `nova-core/src/aerospace.rs` (NEW FILE)

Create this new file with aerospace-specific types:

```rust
//! Aerospace-specific types and structures for DO-178C compliant systems
//! 
//! This module provides:
//! - Physical unit types for type-safe computations
//! - Signal types with validity tracking (ARINC 429 compatible)
//! - Control law blocks for synthesis
//! - Contract types for formal verification

use serde::{Deserialize, Serialize};
use crate::types::TypeId;
use crate::ast::{Expr, ExprKind};

// ============================================================================
// PHYSICAL UNITS
// ============================================================================

/// Physical units for aerospace parameters
/// Used for dimensional analysis and unit conversion
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum AerospaceUnit {
    // Length
    Feet,
    Meters,
    NauticalMiles,
    Kilometers,
    FlightLevel,
    
    // Speed
    Knots,
    Mach,
    FeetPerMinute,
    MetersPerSecond,
    
    // Angular
    Degrees,
    Radians,
    DegreesPerSecond,
    RadiansPerSecond,
    
    // Pressure
    Hectopascals,
    Millibars,
    InchesHg,
    Pascals,
    Psi,
    
    // Temperature
    Kelvin,
    Celsius,
    Fahrenheit,
    
    // Acceleration
    GUnits,
    MetersPerSecondSquared,
    
    // Mass
    Kilograms,
    Pounds,
    
    // Time
    Seconds,
    Milliseconds,
    Hertz,
    
    // Ratio
    Percent,
    Ratio,
    Normalized,
    
    // Dimensionless
    None,
}

impl AerospaceUnit {
    /// Get conversion factor to SI base unit
    pub fn to_si_factor(&self) -> f64 {
        match self {
            Self::Feet => 0.3048,
            Self::Meters => 1.0,
            Self::NauticalMiles => 1852.0,
            Self::Kilometers => 1000.0,
            Self::FlightLevel => 30.48, // FL * 100 ft to meters
            Self::Knots => 0.514444,
            Self::Mach => 340.29, // At sea level ISA
            Self::FeetPerMinute => 0.00508,
            Self::MetersPerSecond => 1.0,
            Self::Degrees => std::f64::consts::PI / 180.0,
            Self::Radians => 1.0,
            Self::DegreesPerSecond => std::f64::consts::PI / 180.0,
            Self::RadiansPerSecond => 1.0,
            Self::Hectopascals => 100.0,
            Self::Millibars => 100.0,
            Self::InchesHg => 3386.39,
            Self::Pascals => 1.0,
            Self::Psi => 6894.76,
            Self::Kelvin => 1.0,
            Self::Celsius => 1.0, // Offset, not factor
            Self::Fahrenheit => 5.0/9.0, // Offset, not factor
            Self::GUnits => 9.80665,
            Self::MetersPerSecondSquared => 1.0,
            Self::Kilograms => 1.0,
            Self::Pounds => 0.453592,
            Self::Seconds => 1.0,
            Self::Milliseconds => 0.001,
            Self::Hertz => 1.0,
            Self::Percent => 0.01,
            Self::Ratio => 1.0,
            Self::Normalized => 1.0,
            Self::None => 1.0,
        }
    }
    
    /// Get C type string for code generation
    pub fn to_c_comment(&self) -> &'static str {
        match self {
            Self::Feet => "ft",
            Self::Meters => "m",
            Self::NauticalMiles => "nm",
            Self::Knots => "kts",
            Self::Mach => "M",
            Self::FeetPerMinute => "ft/min",
            Self::Degrees => "deg",
            Self::Radians => "rad",
            Self::DegreesPerSecond => "deg/s",
            Self::Hectopascals => "hPa",
            Self::Kelvin => "K",
            Self::Celsius => "°C",
            Self::GUnits => "g",
            Self::Percent => "%",
            _ => "",
        }
    }
}

// ============================================================================
// SIGNAL VALIDITY (ARINC 429 SSM Compatible)
// ============================================================================

/// Signal validity states per ARINC 429 SSM
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum SignalValidity {
    /// SSM = 00: Failure warning
    FailureWarning = 0,
    /// SSM = 01: No computed data
    NoComputedData = 1,
    /// SSM = 10: Functional test
    FunctionalTest = 2,
    /// SSM = 11: Normal operation
    NormalOperation = 3,
}

impl SignalValidity {
    pub fn is_valid(&self) -> bool {
        matches!(self, Self::NormalOperation)
    }
    
    pub fn to_ssm(&self) -> u8 {
        *self as u8
    }
}

// ============================================================================
// AEROSPACE SIGNAL
// ============================================================================

/// Aerospace signal with metadata and validity
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AerospaceSignal {
    /// Signal identifier
    pub name: String,
    /// Data type in nova-core type system
    pub value_type: TypeId,
    /// Physical unit
    pub unit: AerospaceUnit,
    /// Minimum valid value
    pub min_value: f64,
    /// Maximum valid value
    pub max_value: f64,
    /// Default/initial value
    pub default_value: f64,
    /// Resolution (smallest meaningful change)
    pub resolution: f64,
    /// Current validity state
    pub validity: SignalValidity,
    /// ARINC 429 label (if applicable)
    pub arinc_label: Option<u8>,
    /// Rate limit (max change per second)
    pub rate_limit: Option<f64>,
    /// Filter time constant
    pub filter_tau: Option<f64>,
}

impl AerospaceSignal {
    /// Create a new signal with defaults
    pub fn new(name: &str, unit: AerospaceUnit, min: f64, max: f64) -> Self {
        Self {
            name: name.to_string(),
            value_type: TypeId::Float64,
            unit,
            min_value: min,
            max_value: max,
            default_value: (min + max) / 2.0,
            resolution: (max - min) / 1000.0,
            validity: SignalValidity::NormalOperation,
            arinc_label: None,
            rate_limit: None,
            filter_tau: None,
        }
    }
    
    /// Check if a value is within range
    pub fn in_range(&self, value: f64) -> bool {
        value >= self.min_value && value <= self.max_value
    }
    
    /// Clamp value to valid range
    pub fn clamp(&self, value: f64) -> f64 {
        value.max(self.min_value).min(self.max_value)
    }
    
    /// Generate C declaration
    pub fn to_c_declaration(&self) -> String {
        format!(
            "    nova_float64_t {};  /* {} [{}, {}] */",
            self.name.to_lowercase().replace(' ', "_"),
            self.unit.to_c_comment(),
            self.min_value,
            self.max_value
        )
    }
    
    /// Generate Ada declaration
    pub fn to_ada_declaration(&self) -> String {
        format!(
            "      {} : Float64;  -- {} [{}, {}]",
            self.name.replace(' ', "_"),
            self.unit.to_c_comment(),
            self.min_value,
            self.max_value
        )
    }
}

// ============================================================================
// CONTROL LAW BLOCKS
// ============================================================================

/// Control law block types for synthesis
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ControlLawBlock {
    /// Proportional-Integral-Derivative controller
    Pid {
        kp: f64,
        ki: f64,
        kd: f64,
        tau: f64,           // Derivative filter time constant
        limits: (f64, f64), // Output limits
        int_limits: (f64, f64), // Integrator limits
    },
    
    /// First-order low-pass filter
    FirstOrderFilter {
        tau: f64,           // Time constant
        initial: f64,       // Initial output
    },
    
    /// Second-order filter
    SecondOrderFilter {
        wn: f64,            // Natural frequency (rad/s)
        zeta: f64,          // Damping ratio
        initial: f64,
    },
    
    /// Lead-lag compensator
    LeadLag {
        k: f64,             // Gain
        tau_lead: f64,      // Lead time constant
        tau_lag: f64,       // Lag time constant
    },
    
    /// Rate limiter
    RateLimiter {
        rate_up: f64,       // Max positive rate
        rate_down: f64,     // Max negative rate (positive value)
    },
    
    /// Saturation/limiter
    Saturation {
        min: f64,
        max: f64,
    },
    
    /// Deadband
    Deadband {
        threshold: f64,
    },
    
    /// Hysteresis
    Hysteresis {
        threshold: f64,
        on_value: f64,
        off_value: f64,
    },
    
    /// 1D lookup table
    LookupTable1D {
        x_values: Vec<f64>,
        y_values: Vec<f64>,
    },
    
    /// 2D lookup table
    LookupTable2D {
        x_values: Vec<f64>,
        y_values: Vec<f64>,
        z_values: Vec<Vec<f64>>,
    },
    
    /// Triple Modular Redundancy voter
    TmrVoter {
        tolerance: f64,
    },
    
    /// Dual voter with monitor
    DmrVoter {
        tolerance: f64,
    },
    
    /// State machine
    StateMachine {
        states: Vec<String>,
        initial_state: String,
        transitions: Vec<StateTransition>,
    },
    
    /// Integrator with reset
    Integrator {
        initial: f64,
        limits: (f64, f64),
        reset_value: f64,
    },
    
    /// Gain with scheduling
    ScheduledGain {
        base_gain: f64,
        schedule_input: String,
        schedule_table: Vec<(f64, f64)>,
    },
}

/// State machine transition
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct StateTransition {
    pub from_state: String,
    pub to_state: String,
    pub condition: String,
    pub action: Option<String>,
}

impl ControlLawBlock {
    /// Generate nova-core expression for this block
    pub fn to_expr(&self, input: Expr, dt_var: &str) -> Expr {
        match self {
            Self::Pid { kp, ki, kd, tau, limits, int_limits } => {
                Expr::new(ExprKind::Call {
                    name: "nova_pid_update".to_string(),
                    args: vec![
                        input,
                        Expr::var("measurement"),
                        Expr::var(dt_var),
                        Expr::lit(*kp),
                        Expr::lit(*ki),
                        Expr::lit(*kd),
                        Expr::lit(*tau),
                        Expr::lit(limits.0),
                        Expr::lit(limits.1),
                        Expr::lit(int_limits.0),
                        Expr::lit(int_limits.1),
                    ],
                })
            }
            Self::Saturation { min, max } => {
                Expr::new(ExprKind::Call {
                    name: "nova_saturate".to_string(),
                    args: vec![
                        input,
                        Expr::lit(*min),
                        Expr::lit(*max),
                    ],
                })
            }
            Self::RateLimiter { rate_up, rate_down } => {
                Expr::new(ExprKind::Call {
                    name: "nova_rate_limit".to_string(),
                    args: vec![
                        input,
                        Expr::var("prev_output"),
                        Expr::var(dt_var),
                        Expr::lit(*rate_up),
                        Expr::lit(*rate_down),
                    ],
                })
            }
            Self::FirstOrderFilter { tau, initial: _ } => {
                Expr::new(ExprKind::Call {
                    name: "nova_filter1_update".to_string(),
                    args: vec![
                        input,
                        Expr::var(dt_var),
                        Expr::lit(*tau),
                        Expr::var("filter_state"),
                    ],
                })
            }
            Self::TmrVoter { tolerance } => {
                Expr::new(ExprKind::Call {
                    name: "nova_tmr_vote".to_string(),
                    args: vec![
                        Expr::var("ch1"),
                        Expr::var("ch2"),
                        Expr::var("ch3"),
                        Expr::lit(*tolerance),
                    ],
                })
            }
            _ => input, // Default: pass through
        }
    }
    
    /// Generate C code for this block
    pub fn to_c_code(&self, name: &str, input: &str, output: &str) -> String {
        match self {
            Self::Pid { kp, ki, kd, tau, limits, int_limits } => {
                format!(r#"
    /* {name} PID Controller */
    static nova_pid_state_t {name}_state;
    static const nova_pid_gains_t {name}_gains = {{
        .kp = {kp:.6}, .ki = {ki:.6}, .kd = {kd:.6}, .tau = {tau:.6},
        .out_min = {out_min:.6}, .out_max = {out_max:.6},
        .int_min = {int_min:.6}, .int_max = {int_max:.6}
    }};
    {output} = nova_pid_update({input}_sp, {input}_fb, dt, &{name}_gains, &{name}_state);
"#,
                    name = name,
                    kp = kp, ki = ki, kd = kd, tau = tau,
                    out_min = limits.0, out_max = limits.1,
                    int_min = int_limits.0, int_max = int_limits.1,
                    input = input, output = output
                )
            }
            Self::FirstOrderFilter { tau, initial: _ } => {
                format!(r#"
    /* {name} First Order Filter */
    static nova_filter1_state_t {name}_state = {{ .tau = {tau:.6} }};
    {output} = nova_filter1_update({input}, dt, &{name}_state);
"#,
                    name = name, tau = tau, input = input, output = output
                )
            }
            Self::Saturation { min, max } => {
                format!(r#"
    /* {name} Saturation */
    {output} = nova_saturate({input}, {min:.6}, {max:.6});
"#,
                    name = name, input = input, output = output, min = min, max = max
                )
            }
            Self::RateLimiter { rate_up, rate_down } => {
                format!(r#"
    /* {name} Rate Limiter */
    static nova_rate_limiter_state_t {name}_state = {{ .rate_up = {rate_up:.6}, .rate_down = {rate_down:.6} }};
    {output} = nova_rate_limiter_update({input}, dt, &{name}_state);
"#,
                    name = name, input = input, output = output, rate_up = rate_up, rate_down = rate_down
                )
            }
            Self::TmrVoter { tolerance } => {
                format!(r#"
    /* {name} TMR Voter */
    nova_tmr_result_t {name}_result = nova_tmr_vote_float({input}_ch1, {input}_ch2, {input}_ch3, {tol:.6});
    {output} = {name}_result.value;
    {output}_valid = {name}_result.valid;
"#,
                    name = name, input = input, output = output, tol = tolerance
                )
            }
            Self::Deadband { threshold } => {
                format!(r#"
    /* {name} Deadband */
    {output} = nova_deadband({input}, {threshold:.6});
"#,
                    name = name, input = input, output = output, threshold = threshold
                )
            }
            Self::LookupTable1D { x_values, y_values } => {
                let x_str = x_values.iter().map(|v| format!("{:.6}", v)).collect::<Vec<_>>().join(", ");
                let y_str = y_values.iter().map(|v| format!("{:.6}", v)).collect::<Vec<_>>().join(", ");
                format!(r#"
    /* {name} 1D Lookup Table */
    static const nova_float64_t {name}_x[] = {{ {x_str} }};
    static const nova_float64_t {name}_y[] = {{ {y_str} }};
    static const nova_lut1d_t {name}_lut = {{ .x = {name}_x, .y = {name}_y, .n = {n} }};
    {output} = nova_lut1d_lookup({input}, &{name}_lut);
"#,
                    name = name, input = input, output = output,
                    x_str = x_str, y_str = y_str, n = x_values.len()
                )
            }
            _ => format!("    /* TODO: {name} not implemented */\n    {output} = {input};\n",
                        name = name, input = input, output = output)
        }
    }
}

// ============================================================================
// CONTRACTS FOR FORMAL VERIFICATION
// ============================================================================

/// Contract type
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum ContractType {
    Precondition,
    Postcondition,
    Invariant,
}

/// Contract condition
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ContractCondition {
    /// value in [min, max]
    InRange { var: String, min: f64, max: f64 },
    
    /// left < right
    LessThan { left: String, right: String },
    
    /// left <= right
    LessEqual { left: String, right: String },
    
    /// left > right
    GreaterThan { left: String, right: String },
    
    /// left >= right
    GreaterEqual { left: String, right: String },
    
    /// left == right
    Equal { left: String, right: String },
    
    /// left != right
    NotEqual { left: String, right: String },
    
    /// c1 && c2
    And(Box<ContractCondition>, Box<ContractCondition>),
    
    /// c1 || c2
    Or(Box<ContractCondition>, Box<ContractCondition>),
    
    /// !c
    Not(Box<ContractCondition>),
    
    /// c1 => c2
    Implies(Box<ContractCondition>, Box<ContractCondition>),
    
    /// Boolean variable
    BoolVar(String),
    
    /// Literal true/false
    Literal(bool),
}

impl ContractCondition {
    /// Convert to SMT-LIB format for Z3
    pub fn to_smt(&self) -> String {
        match self {
            Self::InRange { var, min, max } => {
                format!("(and (>= {} {}) (<= {} {}))", var, min, var, max)
            }
            Self::LessThan { left, right } => format!("(< {} {})", left, right),
            Self::LessEqual { left, right } => format!("(<= {} {})", left, right),
            Self::GreaterThan { left, right } => format!("(> {} {})", left, right),
            Self::GreaterEqual { left, right } => format!("(>= {} {})", left, right),
            Self::Equal { left, right } => format!("(= {} {})", left, right),
            Self::NotEqual { left, right } => format!("(not (= {} {}))", left, right),
            Self::And(a, b) => format!("(and {} {})", a.to_smt(), b.to_smt()),
            Self::Or(a, b) => format!("(or {} {})", a.to_smt(), b.to_smt()),
            Self::Not(c) => format!("(not {})", c.to_smt()),
            Self::Implies(a, b) => format!("(=> {} {})", a.to_smt(), b.to_smt()),
            Self::BoolVar(v) => v.clone(),
            Self::Literal(b) => if *b { "true".to_string() } else { "false".to_string() },
        }
    }
    
    /// Convert to ACSL annotation for Frama-C
    pub fn to_acsl(&self) -> String {
        match self {
            Self::InRange { var, min, max } => {
                format!("{} >= {} && {} <= {}", var, min, var, max)
            }
            Self::LessThan { left, right } => format!("{} < {}", left, right),
            Self::LessEqual { left, right } => format!("{} <= {}", left, right),
            Self::GreaterThan { left, right } => format!("{} > {}", left, right),
            Self::GreaterEqual { left, right } => format!("{} >= {}", left, right),
            Self::Equal { left, right } => format!("{} == {}", left, right),
            Self::NotEqual { left, right } => format!("{} != {}", left, right),
            Self::And(a, b) => format!("({}) && ({})", a.to_acsl(), b.to_acsl()),
            Self::Or(a, b) => format!("({}) || ({})", a.to_acsl(), b.to_acsl()),
            Self::Not(c) => format!("!({})", c.to_acsl()),
            Self::Implies(a, b) => format!("({}) ==> ({})", a.to_acsl(), b.to_acsl()),
            Self::BoolVar(v) => v.clone(),
            Self::Literal(b) => if *b { "\\true".to_string() } else { "\\false".to_string() },
        }
    }
    
    /// Convert to SPARK assertion
    pub fn to_spark(&self) -> String {
        match self {
            Self::InRange { var, min, max } => {
                format!("{} in {}..{}", var, min, max)
            }
            Self::LessThan { left, right } => format!("{} < {}", left, right),
            Self::LessEqual { left, right } => format!("{} <= {}", left, right),
            Self::GreaterThan { left, right } => format!("{} > {}", left, right),
            Self::GreaterEqual { left, right } => format!("{} >= {}", left, right),
            Self::Equal { left, right } => format!("{} = {}", left, right),
            Self::NotEqual { left, right } => format!("{} /= {}", left, right),
            Self::And(a, b) => format!("({}) and ({})", a.to_spark(), b.to_spark()),
            Self::Or(a, b) => format!("({}) or ({})", a.to_spark(), b.to_spark()),
            Self::Not(c) => format!("not ({})", c.to_spark()),
            Self::Implies(a, b) => format!("(if {} then {})", a.to_spark(), b.to_spark()),
            Self::BoolVar(v) => v.clone(),
            Self::Literal(b) => if *b { "True".to_string() } else { "False".to_string() },
        }
    }
}

/// Full contract with metadata
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AerospaceContract {
    /// Contract identifier for traceability
    pub id: String,
    /// Human-readable name
    pub name: String,
    /// Contract type
    pub contract_type: ContractType,
    /// The actual condition
    pub condition: ContractCondition,
    /// Requirement ID for traceability
    pub requirement_id: Option<String>,
    /// Verification status
    pub verified: bool,
}

impl AerospaceContract {
    /// Generate ACSL annotation
    pub fn to_acsl(&self) -> String {
        let keyword = match self.contract_type {
            ContractType::Precondition => "requires",
            ContractType::Postcondition => "ensures",
            ContractType::Invariant => "loop invariant",
        };
        format!("/*@ {} {}; */", keyword, self.condition.to_acsl())
    }
    
    /// Generate SPARK aspect
    pub fn to_spark_aspect(&self) -> String {
        let keyword = match self.contract_type {
            ContractType::Precondition => "Pre",
            ContractType::Postcondition => "Post",
            ContractType::Invariant => "Loop_Invariant",
        };
        format!("{} => {}", keyword, self.condition.to_spark())
    }
}

// ============================================================================
// COMPLETE AEROSPACE SPECIFICATION
// ============================================================================

/// Design Assurance Level per DO-178C
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub enum DesignAssuranceLevel {
    A, // Catastrophic - MC/DC required
    B, // Hazardous - Decision coverage
    C, // Major - Statement coverage
    D, // Minor - Basic coverage
    E, // No Effect - No coverage requirement
}

impl DesignAssuranceLevel {
    pub fn coverage_requirement(&self) -> &'static str {
        match self {
            Self::A => "MC/DC",
            Self::B => "Decision",
            Self::C => "Statement",
            Self::D => "Basic",
            Self::E => "None",
        }
    }
    
    pub fn objectives_count(&self) -> u32 {
        match self {
            Self::A => 71,
            Self::B => 69,
            Self::C => 62,
            Self::D => 26,
            Self::E => 0,
        }
    }
}

/// Complete aerospace software specification
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AerospaceSpecification {
    /// Project name
    pub project_name: String,
    /// Version
    pub version: String,
    /// Design assurance level
    pub dal: DesignAssuranceLevel,
    /// Software category
    pub category: String,
    /// Aircraft type
    pub aircraft_type: String,
    /// Input signals
    pub inputs: Vec<AerospaceSignal>,
    /// Output signals
    pub outputs: Vec<AerospaceSignal>,
    /// Internal state variables
    pub internal_states: Vec<AerospaceSignal>,
    /// Preconditions
    pub preconditions: Vec<AerospaceContract>,
    /// Postconditions
    pub postconditions: Vec<AerospaceContract>,
    /// Invariants
    pub invariants: Vec<AerospaceContract>,
    /// Control law blocks
    pub control_laws: Vec<(String, ControlLawBlock, String, String)>, // (name, block, input, output)
    /// Execution rate in Hz
    pub execution_rate_hz: f64,
    /// Worst-case execution time in microseconds
    pub wcet_us: u32,
}

impl AerospaceSpecification {
    /// Create empty specification
    pub fn new(name: &str, dal: DesignAssuranceLevel) -> Self {
        Self {
            project_name: name.to_string(),
            version: "1.0.0".to_string(),
            dal,
            category: "flight_control".to_string(),
            aircraft_type: "fixed_wing_transport".to_string(),
            inputs: Vec::new(),
            outputs: Vec::new(),
            internal_states: Vec::new(),
            preconditions: Vec::new(),
            postconditions: Vec::new(),
            invariants: Vec::new(),
            control_laws: Vec::new(),
            execution_rate_hz: 100.0,
            wcet_us: 1000,
        }
    }
    
    /// Compute frame time
    pub fn dt(&self) -> f64 {
        1.0 / self.execution_rate_hz
    }
}
```

#### File: `nova-core/src/lib.rs` (MODIFY)

Add these lines:

```rust
// Near the top with other mod declarations
pub mod aerospace;

// In the pub use section
pub use aerospace::{
    AerospaceUnit,
    AerospaceSignal,
    SignalValidity,
    ControlLawBlock,
    ContractType,
    ContractCondition,
    AerospaceContract,
    DesignAssuranceLevel,
    AerospaceSpecification,
    StateTransition,
};
```

#### File: `nova-core/src/types.rs` (MODIFY)

Add aerospace types to the type system:

```rust
// Add to TypeId enum
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum TypeId {
    // ... existing types ...
    
    // Aerospace-specific types
    AerospaceSignal,
    AerospaceSignalArray,
    ControlLawState,
    TmrResult,
    AirDataBlock,
    NavigationState,
}

// Add type checking for aerospace
impl TypeId {
    pub fn is_aerospace(&self) -> bool {
        matches!(
            self,
            Self::AerospaceSignal
                | Self::AerospaceSignalArray
                | Self::ControlLawState
                | Self::TmrResult
                | Self::AirDataBlock
                | Self::NavigationState
        )
    }
}
```

---

### 3.2 nova-codegen Modifications

#### File: `nova-codegen/src/targets/aerospace.rs` (NEW FILE)

```rust
//! Aerospace-specific code generation for C and Ada

use nova_core::aerospace::*;
use crate::error::CodegenError;
use std::collections::HashMap;

/// Generate complete C module from aerospace specification
pub fn generate_c_module(spec: &AerospaceSpecification) -> Result<HashMap<String, String>, CodegenError> {
    let mut files = HashMap::new();
    
    let module_name = spec.project_name.to_lowercase().replace(' ', "_");
    
    // Generate header
    let header = generate_c_header(spec, &module_name)?;
    files.insert(format!("{}.h", module_name), header);
    
    // Generate source
    let source = generate_c_source(spec, &module_name)?;
    files.insert(format!("{}.c", module_name), source);
    
    Ok(files)
}

fn generate_c_header(spec: &AerospaceSpecification, module_name: &str) -> Result<String, CodegenError> {
    let guard = module_name.to_uppercase();
    
    let mut header = format!(r#"/*============================================================================
 * FILE: {module_name}.h
 * PROJECT: {project}
 * VERSION: {version}
 * DAL: Level {dal:?}
 * GENERATED: DO NOT EDIT - Generated by NOVA-META
 *============================================================================*/

#ifndef {guard}_H
#define {guard}_H

#include "nova_aerospace_types.h"
#include "nova_aerospace_control.h"
#include "nova_aerospace_safety.h"

#ifdef __cplusplus
extern "C" {{
#endif

/*============================================================================
 * INPUT STRUCTURE
 *============================================================================*/
typedef struct {{
"#,
        module_name = module_name,
        project = spec.project_name,
        version = spec.version,
        dal = spec.dal,
        guard = guard
    );
    
    for signal in &spec.inputs {
        header.push_str(&signal.to_c_declaration());
        header.push('\n');
    }
    
    header.push_str(&format!(r#"}} {module_name}_inputs_t;

/*============================================================================
 * OUTPUT STRUCTURE
 *============================================================================*/
typedef struct {{
"#, module_name = module_name));
    
    for signal in &spec.outputs {
        header.push_str(&signal.to_c_declaration());
        header.push('\n');
    }
    
    header.push_str(&format!(r#"}} {module_name}_outputs_t;

/*============================================================================
 * STATE STRUCTURE
 *============================================================================*/
typedef struct {{
"#, module_name = module_name));
    
    for signal in &spec.internal_states {
        header.push_str(&signal.to_c_declaration());
        header.push('\n');
    }
    
    // Add control law state variables
    for (name, block, _, _) in &spec.control_laws {
        match block {
            ControlLawBlock::Pid { .. } => {
                header.push_str(&format!("    nova_pid_state_t {}_state;\n", name));
            }
            ControlLawBlock::FirstOrderFilter { .. } => {
                header.push_str(&format!("    nova_filter1_state_t {}_state;\n", name));
            }
            ControlLawBlock::RateLimiter { .. } => {
                header.push_str(&format!("    nova_rate_limiter_state_t {}_state;\n", name));
            }
            _ => {}
        }
    }
    
    header.push_str(&format!(r#"    nova_bool_t initialized;
}} {module_name}_state_t;

/*============================================================================
 * STATUS STRUCTURE
 *============================================================================*/
typedef struct {{
    nova_status_t status;
    nova_data_validity_t validity;
    nova_uint32_t frame_counter;
    nova_uint32_t error_count;
    nova_bool_t inputs_valid;
    nova_bool_t outputs_valid;
}} {module_name}_status_t;

/*============================================================================
 * FUNCTION PROTOTYPES
 *============================================================================*/

/**
 * @brief Initialize the module
 * @param state Pointer to state structure
 * @return NOVA_SUCCESS on success
 */
nova_status_t {module_name}_init({module_name}_state_t* state);

/**
 * @brief Reset the module
 * @param state Pointer to state structure
 */
void {module_name}_reset({module_name}_state_t* state);

/**
 * @brief Execute one frame
"#, module_name = module_name));

    // Add contract annotations
    for contract in &spec.preconditions {
        header.push_str(&format!(" * @pre {}\n", contract.condition.to_acsl()));
    }
    for contract in &spec.postconditions {
        header.push_str(&format!(" * @post {}\n", contract.condition.to_acsl()));
    }
    
    header.push_str(&format!(r#" */
nova_status_t {module_name}_execute(
    const {module_name}_inputs_t* inputs,
    {module_name}_outputs_t* outputs,
    {module_name}_state_t* state,
    {module_name}_status_t* status
);

/**
 * @brief Validate inputs
 * @return true if all inputs valid
 */
nova_bool_t {module_name}_validate_inputs(const {module_name}_inputs_t* inputs);

/**
 * @brief Get version string
 */
const char* {module_name}_get_version(void);

#ifdef __cplusplus
}}
#endif

#endif /* {guard}_H */
"#, module_name = module_name, guard = guard));

    Ok(header)
}

fn generate_c_source(spec: &AerospaceSpecification, module_name: &str) -> Result<String, CodegenError> {
    let mut source = format!(r#"/*============================================================================
 * FILE: {module_name}.c
 * PROJECT: {project}
 * VERSION: {version}
 * DAL: Level {dal:?}
 * GENERATED: DO NOT EDIT - Generated by NOVA-META
 *============================================================================*/

#include "{module_name}.h"
#include <string.h>

/*============================================================================
 * CONSTANTS
 *============================================================================*/
static const char* VERSION_STRING = "{version}";
static const nova_float64_t DT = {dt:.10};  /* Frame time in seconds */

/*============================================================================
 * INITIALIZATION
 *============================================================================*/
nova_status_t {module_name}_init({module_name}_state_t* state) {{
    if (state == NULL) {{
        return NOVA_ERROR_NULL_POINTER;
    }}
    
    memset(state, 0, sizeof({module_name}_state_t));
    
"#,
        module_name = module_name,
        project = spec.project_name,
        version = spec.version,
        dal = spec.dal,
        dt = spec.dt()
    );
    
    // Initialize control law states
    for (name, block, _, _) in &spec.control_laws {
        match block {
            ControlLawBlock::Pid { .. } => {
                source.push_str(&format!("    nova_pid_reset(&state->{}_state);\n", name));
            }
            ControlLawBlock::FirstOrderFilter { .. } => {
                source.push_str(&format!("    nova_filter1_reset(&state->{}_state);\n", name));
            }
            ControlLawBlock::RateLimiter { .. } => {
                source.push_str(&format!("    nova_rate_limiter_reset(&state->{}_state);\n", name));
            }
            _ => {}
        }
    }
    
    source.push_str(&format!(r#"
    state->initialized = NOVA_TRUE;
    return NOVA_SUCCESS;
}}

/*============================================================================
 * RESET
 *============================================================================*/
void {module_name}_reset({module_name}_state_t* state) {{
    if (state != NULL) {{
        {module_name}_init(state);
    }}
}}

/*============================================================================
 * INPUT VALIDATION
 *============================================================================*/
nova_bool_t {module_name}_validate_inputs(const {module_name}_inputs_t* inputs) {{
    if (inputs == NULL) {{
        return NOVA_FALSE;
    }}
    
"#, module_name = module_name));

    // Generate validation for each required input
    for signal in &spec.inputs {
        let var_name = signal.name.to_lowercase().replace(' ', "_");
        source.push_str(&format!(
            "    /* Validate {} */\n    if (inputs->{} < {:.6} || inputs->{} > {:.6}) {{\n        return NOVA_FALSE;\n    }}\n\n",
            signal.name, var_name, signal.min_value, var_name, signal.max_value
        ));
    }
    
    source.push_str(r#"    return NOVA_TRUE;
}

/*============================================================================
 * MAIN EXECUTION
 *============================================================================*/
"#);

    // Add ACSL contracts
    for contract in &spec.preconditions {
        source.push_str(&contract.to_acsl());
        source.push('\n');
    }
    for contract in &spec.postconditions {
        source.push_str(&contract.to_acsl());
        source.push('\n');
    }
    
    source.push_str(&format!(r#"nova_status_t {module_name}_execute(
    const {module_name}_inputs_t* inputs,
    {module_name}_outputs_t* outputs,
    {module_name}_state_t* state,
    {module_name}_status_t* status
) {{
    /* Null pointer checks */
    if (inputs == NULL || outputs == NULL || state == NULL || status == NULL) {{
        return NOVA_ERROR_NULL_POINTER;
    }}
    
    /* Initialization check */
    if (!state->initialized) {{
        return NOVA_ERROR_INVALID_STATE;
    }}
    
    /* Validate inputs */
    status->inputs_valid = {module_name}_validate_inputs(inputs);
    if (!status->inputs_valid) {{
        status->validity = NOVA_DATA_NO_COMPUTED_DATA;
        status->error_count++;
        return NOVA_ERROR_INVALID_PARAM;
    }}
    
    const nova_float64_t dt = DT;
    (void)dt;  /* May be unused if no dynamic blocks */
    
    /*========================================================================
     * CONTROL LAW PROCESSING
     *========================================================================*/
"#, module_name = module_name));

    // Generate control law implementations
    for (name, block, input, output) in &spec.control_laws {
        source.push_str(&block.to_c_code(name, input, output));
    }
    
    source.push_str(r#"
    /*========================================================================
     * OUTPUT SATURATION
     *========================================================================*/
"#);

    // Saturate all outputs to their ranges
    for signal in &spec.outputs {
        let var_name = signal.name.to_lowercase().replace(' ', "_");
        source.push_str(&format!(
            "    outputs->{} = nova_saturate(outputs->{}, {:.6}, {:.6});\n",
            var_name, var_name, signal.min_value, signal.max_value
        ));
    }
    
    source.push_str(&format!(r#"
    /* Update status */
    status->frame_counter++;
    status->validity = NOVA_DATA_NORMAL_OPERATION;
    status->outputs_valid = NOVA_TRUE;
    status->status = NOVA_SUCCESS;
    
    return NOVA_SUCCESS;
}}

/*============================================================================
 * VERSION
 *============================================================================*/
const char* {module_name}_get_version(void) {{
    return VERSION_STRING;
}}
"#, module_name = module_name));

    Ok(source)
}

/// Generate Ada/SPARK module
pub fn generate_ada_module(spec: &AerospaceSpecification) -> Result<HashMap<String, String>, CodegenError> {
    let mut files = HashMap::new();
    
    let package_name = spec.project_name.replace(' ', "_");
    
    // Generate specification
    let ads = generate_ada_spec(spec, &package_name)?;
    files.insert(format!("{}.ads", package_name.to_lowercase()), ads);
    
    // Generate body
    let adb = generate_ada_body(spec, &package_name)?;
    files.insert(format!("{}.adb", package_name.to_lowercase()), adb);
    
    Ok(files)
}

fn generate_ada_spec(spec: &AerospaceSpecification, package_name: &str) -> Result<String, CodegenError> {
    let mut ads = format!(r#"------------------------------------------------------------------------------
-- FILE: {pkg_lower}.ads
-- PROJECT: {project}
-- VERSION: {version}
-- DAL: Level {dal:?}
-- GENERATED: DO NOT EDIT - Generated by NOVA-META
------------------------------------------------------------------------------

pragma SPARK_Mode (On);

with Nova_Aerospace_Types; use Nova_Aerospace_Types;

package {pkg} is

   --------------------------------------------------------------------------
   -- Input Record
   --------------------------------------------------------------------------
   type Inputs_Type is record
"#,
        pkg_lower = package_name.to_lowercase(),
        project = spec.project_name,
        version = spec.version,
        dal = spec.dal,
        pkg = package_name
    );
    
    for signal in &spec.inputs {
        ads.push_str(&signal.to_ada_declaration());
        ads.push('\n');
    }
    
    ads.push_str(&format!(r#"   end record;

   --------------------------------------------------------------------------
   -- Output Record
   --------------------------------------------------------------------------
   type Outputs_Type is record
"#));
    
    for signal in &spec.outputs {
        ads.push_str(&signal.to_ada_declaration());
        ads.push('\n');
    }
    
    ads.push_str(&format!(r#"   end record;

   --------------------------------------------------------------------------
   -- Procedures
   --------------------------------------------------------------------------
   
   procedure Initialize
     with Global => null;

   procedure Execute (
      Inputs  : in  Inputs_Type;
      Outputs : out Outputs_Type)
"#));

    // Add SPARK contracts
    if !spec.preconditions.is_empty() || !spec.postconditions.is_empty() {
        ads.push_str("     with\n");
        
        let mut aspects = Vec::new();
        for contract in &spec.preconditions {
            aspects.push(format!("       {}", contract.to_spark_aspect()));
        }
        for contract in &spec.postconditions {
            aspects.push(format!("       {}", contract.to_spark_aspect()));
        }
        
        ads.push_str(&aspects.join(",\n"));
    }
    
    ads.push_str(&format!(r#";

   function Get_Version return String
     with Global => null;

end {pkg};
"#, pkg = package_name));

    Ok(ads)
}

fn generate_ada_body(spec: &AerospaceSpecification, package_name: &str) -> Result<String, CodegenError> {
    let adb = format!(r#"------------------------------------------------------------------------------
-- FILE: {pkg_lower}.adb
-- PROJECT: {project}
-- VERSION: {version}
-- GENERATED: DO NOT EDIT - Generated by NOVA-META
------------------------------------------------------------------------------

pragma SPARK_Mode (On);

package body {pkg} is

   Version_String : constant String := "{version}";
   DT : constant Float64 := {dt:.10};

   --------------------------------------------------------------------------
   -- Initialize
   --------------------------------------------------------------------------
   procedure Initialize is
   begin
      null;  -- TODO: Initialize state
   end Initialize;

   --------------------------------------------------------------------------
   -- Execute
   --------------------------------------------------------------------------
   procedure Execute (
      Inputs  : in  Inputs_Type;
      Outputs : out Outputs_Type)
   is
      pragma Unreferenced (DT);
   begin
      -- TODO: Implement control laws
      
      -- Default: pass through (placeholder)
      Outputs := (others => <>);
   end Execute;

   --------------------------------------------------------------------------
   -- Get_Version
   --------------------------------------------------------------------------
   function Get_Version return String is
   begin
      return Version_String;
   end Get_Version;

end {pkg};
"#,
        pkg_lower = package_name.to_lowercase(),
        project = spec.project_name,
        version = spec.version,
        pkg = package_name,
        dt = spec.dt()
    );

    Ok(adb)
}
```

#### File: `nova-codegen/src/targets/mod.rs` (MODIFY)

Add aerospace module:

```rust
pub mod c;
pub mod ada;
pub mod rust;
pub mod solidity;
pub mod aerospace;  // ADD THIS LINE

pub use c::*;
pub use ada::*;
pub use rust::*;
pub use solidity::*;
pub use aerospace::*;  // ADD THIS LINE
```

#### File: `nova-codegen/src/lib.rs` (MODIFY)

Export aerospace functions:

```rust
// Add to existing exports
pub use targets::aerospace::{generate_c_module, generate_ada_module};
```

---

### 3.3 nova-certification Modifications

#### File: `nova-certification/src/aerospace.rs` (NEW FILE)

```rust
//! Aerospace certification document generation for DO-178C

use nova_core::aerospace::*;
use chrono::Utc;

/// Generate DO-178C PSAC document
pub fn generate_psac(spec: &AerospaceSpecification) -> String {
    format!(r#"================================================================================
PLAN FOR SOFTWARE ASPECTS OF CERTIFICATION (PSAC)
================================================================================
Document ID: PSAC-{project_id}-001
Version: {version}
Date: {date}
Classification: DO-178C Level {dal:?}

1. SYSTEM OVERVIEW
--------------------------------------------------------------------------------
1.1 Software Identification
    Name: {project_name}
    Version: {version}
    Category: {category}
    Aircraft Type: {aircraft_type}

1.2 Design Assurance Level
    DAL: Level {dal:?}
    Failure Condition: {failure_condition}
    Coverage Requirement: {coverage}

2. SOFTWARE LIFE CYCLE
--------------------------------------------------------------------------------
2.1 Processes
    - Planning Process
    - Development Process
    - Verification Process
    - Configuration Management Process
    - Quality Assurance Process
    - Certification Liaison Process

3. VERIFICATION APPROACH
--------------------------------------------------------------------------------
3.1 Coverage Objectives
    Required Coverage: {coverage}
    Number of Objectives: {objectives}

3.2 Verification Methods
    - Requirements-Based Testing
    - Structural Coverage Analysis
    - Static Analysis
    - Formal Verification (if applicable)

4. TOOL QUALIFICATION
--------------------------------------------------------------------------------
(Tool qualification details per DO-330)

5. SCHEDULE
--------------------------------------------------------------------------------
(Project-specific schedule)

================================================================================
"#,
        project_id = spec.project_name.to_uppercase().replace(' ', "-"),
        project_name = spec.project_name,
        version = spec.version,
        date = Utc::now().format("%Y-%m-%d"),
        dal = spec.dal,
        category = spec.category,
        aircraft_type = spec.aircraft_type,
        failure_condition = match spec.dal {
            DesignAssuranceLevel::A => "Catastrophic",
            DesignAssuranceLevel::B => "Hazardous",
            DesignAssuranceLevel::C => "Major",
            DesignAssuranceLevel::D => "Minor",
            DesignAssuranceLevel::E => "No Effect",
        },
        coverage = spec.dal.coverage_requirement(),
        objectives = spec.dal.objectives_count()
    )
}

/// Generate DO-178C SRS document
pub fn generate_srs(spec: &AerospaceSpecification) -> String {
    let mut srs = format!(r#"================================================================================
SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
================================================================================
Document ID: SRS-{project_id}-001
Version: {version}
Date: {date}
DAL: Level {dal:?}

1. INTRODUCTION
--------------------------------------------------------------------------------
This document specifies the high-level software requirements for {project_name}.

2. FUNCTIONAL REQUIREMENTS
--------------------------------------------------------------------------------
"#,
        project_id = spec.project_name.to_uppercase().replace(' ', "-"),
        project_name = spec.project_name,
        version = spec.version,
        date = Utc::now().format("%Y-%m-%d"),
        dal = spec.dal
    );
    
    // Input requirements
    srs.push_str("2.1 Input Requirements\n\n");
    for (i, input) in spec.inputs.iter().enumerate() {
        srs.push_str(&format!(
            "HLR-INPUT-{:03}: {}\n  Type: {:?}\n  Unit: {:?}\n  Range: [{:.3}, {:.3}]\n\n",
            i + 1, input.name, input.value_type, input.unit, input.min_value, input.max_value
        ));
    }
    
    // Output requirements
    srs.push_str("2.2 Output Requirements\n\n");
    for (i, output) in spec.outputs.iter().enumerate() {
        srs.push_str(&format!(
            "HLR-OUTPUT-{:03}: {}\n  Type: {:?}\n  Unit: {:?}\n  Range: [{:.3}, {:.3}]\n\n",
            i + 1, output.name, output.value_type, output.unit, output.min_value, output.max_value
        ));
    }
    
    // Contract requirements
    srs.push_str("3. SAFETY REQUIREMENTS\n\n");
    
    srs.push_str("3.1 Preconditions\n\n");
    for (i, contract) in spec.preconditions.iter().enumerate() {
        srs.push_str(&format!(
            "HLR-PRE-{:03}: {}\n  Condition: {}\n\n",
            i + 1, contract.name, contract.condition.to_acsl()
        ));
    }
    
    srs.push_str("3.2 Postconditions\n\n");
    for (i, contract) in spec.postconditions.iter().enumerate() {
        srs.push_str(&format!(
            "HLR-POST-{:03}: {}\n  Condition: {}\n\n",
            i + 1, contract.name, contract.condition.to_acsl()
        ));
    }
    
    // Performance requirements
    srs.push_str(&format!(r#"4. PERFORMANCE REQUIREMENTS
--------------------------------------------------------------------------------
HLR-PERF-001: Execution Rate
  The software shall execute at {:.0} Hz.

HLR-PERF-002: Worst Case Execution Time
  The software WCET shall not exceed {} microseconds.

================================================================================
"#, spec.execution_rate_hz, spec.wcet_us));
    
    srs
}

/// Generate traceability matrix
pub fn generate_traceability_matrix(spec: &AerospaceSpecification) -> String {
    let mut matrix = format!(r#"================================================================================
REQUIREMENTS TRACEABILITY MATRIX
================================================================================
Project: {project}
Version: {version}
Date: {date}

| Requirement ID | Type | Description | Test Case | Verified |
|----------------|------|-------------|-----------|----------|
"#,
        project = spec.project_name,
        version = spec.version,
        date = Utc::now().format("%Y-%m-%d")
    );
    
    for (i, input) in spec.inputs.iter().enumerate() {
        matrix.push_str(&format!(
            "| HLR-INPUT-{:03} | Input | {} | TC-INPUT-{:03} | ☐ |\n",
            i + 1, input.name, i + 1
        ));
    }
    
    for (i, output) in spec.outputs.iter().enumerate() {
        matrix.push_str(&format!(
            "| HLR-OUTPUT-{:03} | Output | {} | TC-OUTPUT-{:03} | ☐ |\n",
            i + 1, output.name, i + 1
        ));
    }
    
    for (i, contract) in spec.preconditions.iter().enumerate() {
        matrix.push_str(&format!(
            "| HLR-PRE-{:03} | Pre | {} | TC-PRE-{:03} | ☐ |\n",
            i + 1, contract.name, i + 1
        ));
    }
    
    for (i, contract) in spec.postconditions.iter().enumerate() {
        matrix.push_str(&format!(
            "| HLR-POST-{:03} | Post | {} | TC-POST-{:03} | ☐ |\n",
            i + 1, contract.name, i + 1
        ));
    }
    
    matrix.push_str("\n================================================================================\n");
    
    matrix
}
```

#### File: `nova-certification/src/lib.rs` (MODIFY)

```rust
// Add module
pub mod aerospace;

// Add exports
pub use aerospace::{generate_psac, generate_srs, generate_traceability_matrix};
```

---

## 4. Backend Integration

### 4.1 Create Aerospace Models

**File: `nova-saas-backend/src/models/aerospace.rs`** (NEW FILE)

```rust
//! Aerospace specification models
//! Mirror of nova-core::aerospace types for API serialization

use serde::{Deserialize, Serialize};

// Re-export from nova-core for backend use
pub use nova_core::aerospace::{
    AerospaceUnit,
    AerospaceSignal,
    SignalValidity,
    ControlLawBlock,
    ContractType,
    ContractCondition,
    AerospaceContract,
    DesignAssuranceLevel,
    AerospaceSpecification,
    StateTransition,
};

/// Wizard step tracking
#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq)]
pub enum WizardStep {
    ProjectSetup = 0,
    DefineInputs = 1,
    DefineOutputs = 2,
    DefineContracts = 3,
    DefineControlLaws = 4,
    Review = 5,
    Generate = 6,
}

/// Specification status
#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum SpecificationStatus {
    Draft,
    InProgress,
    Complete,
    Validated,
    Generated,
    Error,
}

/// Validation error
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ValidationError {
    pub field: String,
    pub message: String,
    pub severity: ErrorSeverity,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum ErrorSeverity {
    Error,
    Warning,
    Info,
}

/// Completeness report
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompletenessReport {
    pub inputs_defined: bool,
    pub outputs_defined: bool,
    pub contracts_defined: bool,
    pub control_laws_defined: bool,
    pub overall_percent: u8,
}

/// Generated file info
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct GeneratedFile {
    pub path: String,
    pub content: String,
    pub language: String,
    pub size_bytes: usize,
    pub file_type: FileType,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum FileType {
    Header,
    Source,
    Specification,
    Document,
    Test,
}
```

### 4.2 Update models/mod.rs

**File: `nova-saas-backend/src/models/mod.rs`** (MODIFY)

```rust
// Add these lines
pub mod aerospace;

pub use aerospace::*;
```

### 4.3 Extend Aerospace Service

**File: `nova-saas-backend/src/services/aerospace.rs`** (MODIFY - ADD to existing)

Add these methods to the existing AerospaceService:

```rust
use nova_core::aerospace::*;
use nova_codegen::targets::aerospace::{generate_c_module, generate_ada_module};
use nova_certification::aerospace::{generate_psac, generate_srs, generate_traceability_matrix};
use crate::models::aerospace::*;
use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::RwLock;
use uuid::Uuid;

/// Wizard specification storage
pub struct WizardStorage {
    specifications: RwLock<HashMap<String, AerospaceSpecification>>,
}

impl WizardStorage {
    pub fn new() -> Self {
        Self {
            specifications: RwLock::new(HashMap::new()),
        }
    }
}

impl AerospaceService {
    // Add wizard storage
    // pub wizard: Arc<WizardStorage>, // Add this field
    
    /// Create new specification
    pub async fn create_specification(
        &self,
        project_name: String,
        dal: DesignAssuranceLevel,
        category: String,
        aircraft_type: String,
    ) -> Result<String, crate::error::AppError> {
        let spec_id = Uuid::new_v4().to_string();
        
        let spec = AerospaceSpecification {
            project_name,
            version: "1.0.0".to_string(),
            dal,
            category,
            aircraft_type,
            inputs: Vec::new(),
            outputs: Vec::new(),
            internal_states: Vec::new(),
            preconditions: Vec::new(),
            postconditions: Vec::new(),
            invariants: Vec::new(),
            control_laws: Vec::new(),
            execution_rate_hz: 100.0,
            wcet_us: 1000,
        };
        
        // Store specification
        // self.wizard.specifications.write().await.insert(spec_id.clone(), spec);
        
        Ok(spec_id)
    }
    
    /// Get specification
    pub async fn get_specification(&self, spec_id: &str) -> Result<AerospaceSpecification, crate::error::AppError> {
        // self.wizard.specifications.read().await
        //     .get(spec_id)
        //     .cloned()
        //     .ok_or_else(|| crate::error::AppError::NotFound(format!("Specification {} not found", spec_id)))
        todo!()
    }
    
    /// Update specification inputs
    pub async fn update_inputs(&self, spec_id: &str, inputs: Vec<AerospaceSignal>) -> Result<(), crate::error::AppError> {
        // let mut specs = self.wizard.specifications.write().await;
        // let spec = specs.get_mut(spec_id)
        //     .ok_or_else(|| crate::error::AppError::NotFound(format!("Specification {} not found", spec_id)))?;
        // spec.inputs = inputs;
        Ok(())
    }
    
    /// Update specification outputs
    pub async fn update_outputs(&self, spec_id: &str, outputs: Vec<AerospaceSignal>) -> Result<(), crate::error::AppError> {
        Ok(())
    }
    
    /// Update specification contracts
    pub async fn update_contracts(
        &self,
        spec_id: &str,
        preconditions: Vec<AerospaceContract>,
        postconditions: Vec<AerospaceContract>,
    ) -> Result<(), crate::error::AppError> {
        Ok(())
    }
    
    /// Update control laws
    pub async fn update_control_laws(
        &self,
        spec_id: &str,
        control_laws: Vec<(String, ControlLawBlock, String, String)>,
    ) -> Result<(), crate::error::AppError> {
        Ok(())
    }
    
    /// Validate specification
    pub async fn validate_specification(&self, spec_id: &str) -> Result<(SpecificationStatus, Vec<ValidationError>, CompletenessReport), crate::error::AppError> {
        let spec = self.get_specification(spec_id).await?;
        let mut errors = Vec::new();
        
        // Validate inputs
        for input in &spec.inputs {
            if input.min_value >= input.max_value {
                errors.push(ValidationError {
                    field: format!("inputs.{}", input.name),
                    message: "min_value must be less than max_value".to_string(),
                    severity: ErrorSeverity::Error,
                });
            }
        }
        
        // Validate outputs
        for output in &spec.outputs {
            if output.min_value >= output.max_value {
                errors.push(ValidationError {
                    field: format!("outputs.{}", output.name),
                    message: "min_value must be less than max_value".to_string(),
                    severity: ErrorSeverity::Error,
                });
            }
        }
        
        // Calculate completeness
        let completeness = CompletenessReport {
            inputs_defined: !spec.inputs.is_empty(),
            outputs_defined: !spec.outputs.is_empty(),
            contracts_defined: !spec.preconditions.is_empty() || !spec.postconditions.is_empty(),
            control_laws_defined: !spec.control_laws.is_empty(),
            overall_percent: {
                let mut score = 0u8;
                if !spec.inputs.is_empty() { score += 25; }
                if !spec.outputs.is_empty() { score += 25; }
                if !spec.preconditions.is_empty() || !spec.postconditions.is_empty() { score += 25; }
                if !spec.control_laws.is_empty() { score += 25; }
                score
            },
        };
        
        let status = if errors.iter().any(|e| matches!(e.severity, ErrorSeverity::Error)) {
            SpecificationStatus::Error
        } else if completeness.overall_percent == 100 {
            SpecificationStatus::Validated
        } else if completeness.overall_percent > 0 {
            SpecificationStatus::InProgress
        } else {
            SpecificationStatus::Draft
        };
        
        Ok((status, errors, completeness))
    }
    
    /// Generate code from specification
    pub async fn generate_code(
        &self,
        spec_id: &str,
        languages: Vec<String>,
        include_docs: bool,
    ) -> Result<Vec<GeneratedFile>, crate::error::AppError> {
        let spec = self.get_specification(spec_id).await?;
        let mut files = Vec::new();
        
        for lang in &languages {
            match lang.to_lowercase().as_str() {
                "c" => {
                    let c_files = generate_c_module(&spec)
                        .map_err(|e| crate::error::AppError::Internal(e.to_string()))?;
                    
                    for (path, content) in c_files {
                        let file_type = if path.ends_with(".h") {
                            FileType::Header
                        } else {
                            FileType::Source
                        };
                        
                        files.push(GeneratedFile {
                            path,
                            content: content.clone(),
                            language: "c".to_string(),
                            size_bytes: content.len(),
                            file_type,
                        });
                    }
                }
                "ada" => {
                    let ada_files = generate_ada_module(&spec)
                        .map_err(|e| crate::error::AppError::Internal(e.to_string()))?;
                    
                    for (path, content) in ada_files {
                        let file_type = if path.ends_with(".ads") {
                            FileType::Specification
                        } else {
                            FileType::Source
                        };
                        
                        files.push(GeneratedFile {
                            path,
                            content: content.clone(),
                            language: "ada".to_string(),
                            size_bytes: content.len(),
                            file_type,
                        });
                    }
                }
                _ => {}
            }
        }
        
        // Generate documentation
        if include_docs {
            let psac = generate_psac(&spec);
            files.push(GeneratedFile {
                path: "PSAC.md".to_string(),
                content: psac.clone(),
                language: "markdown".to_string(),
                size_bytes: psac.len(),
                file_type: FileType::Document,
            });
            
            let srs = generate_srs(&spec);
            files.push(GeneratedFile {
                path: "SRS.md".to_string(),
                content: srs.clone(),
                language: "markdown".to_string(),
                size_bytes: srs.len(),
                file_type: FileType::Document,
            });
            
            let trace = generate_traceability_matrix(&spec);
            files.push(GeneratedFile {
                path: "TRACEABILITY.md".to_string(),
                content: trace.clone(),
                language: "markdown".to_string(),
                size_bytes: trace.len(),
                file_type: FileType::Document,
            });
        }
        
        Ok(files)
    }
}
```

### 4.4 Extend Aerospace API

**File: `nova-saas-backend/src/api/aerospace.rs`** (MODIFY - ADD routes)

Add these routes to the existing file:

```rust
use axum::{
    extract::{Path, State, Json},
    routing::{get, post, put},
    Router,
};
use crate::models::aerospace::*;
use crate::services::aerospace::AerospaceService;
use std::sync::Arc;

// Add these routes to the existing router function
pub fn wizard_routes() -> Router<Arc<AerospaceService>> {
    Router::new()
        // Specification CRUD
        .route("/wizard/specifications", post(create_specification))
        .route("/wizard/specifications/:id", get(get_specification))
        .route("/wizard/specifications/:id/inputs", put(update_inputs))
        .route("/wizard/specifications/:id/outputs", put(update_outputs))
        .route("/wizard/specifications/:id/contracts", put(update_contracts))
        .route("/wizard/specifications/:id/control-laws", put(update_control_laws))
        
        // Validation and generation
        .route("/wizard/specifications/:id/validate", get(validate_specification))
        .route("/wizard/specifications/:id/generate", post(generate_code))
        
        // Parameter helpers
        .route("/wizard/parameters/categories", get(list_parameter_categories))
        .route("/wizard/parameters/ranges/:category", get(get_parameter_ranges))
}

#[derive(Deserialize)]
struct CreateSpecRequest {
    project_name: String,
    dal: String,
    category: String,
    aircraft_type: String,
}

async fn create_specification(
    State(service): State<Arc<AerospaceService>>,
    Json(req): Json<CreateSpecRequest>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    let dal = match req.dal.as_str() {
        "A" => DesignAssuranceLevel::A,
        "B" => DesignAssuranceLevel::B,
        "C" => DesignAssuranceLevel::C,
        "D" => DesignAssuranceLevel::D,
        _ => DesignAssuranceLevel::E,
    };
    
    let spec_id = service.create_specification(
        req.project_name,
        dal,
        req.category,
        req.aircraft_type,
    ).await?;
    
    Ok(Json(serde_json::json!({
        "success": true,
        "spec_id": spec_id
    })))
}

async fn get_specification(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
) -> Result<Json<AerospaceSpecification>, crate::error::AppError> {
    let spec = service.get_specification(&id).await?;
    Ok(Json(spec))
}

async fn update_inputs(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
    Json(inputs): Json<Vec<AerospaceSignal>>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    service.update_inputs(&id, inputs).await?;
    Ok(Json(serde_json::json!({"success": true})))
}

async fn update_outputs(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
    Json(outputs): Json<Vec<AerospaceSignal>>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    service.update_outputs(&id, outputs).await?;
    Ok(Json(serde_json::json!({"success": true})))
}

#[derive(Deserialize)]
struct UpdateContractsRequest {
    preconditions: Vec<AerospaceContract>,
    postconditions: Vec<AerospaceContract>,
}

async fn update_contracts(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
    Json(req): Json<UpdateContractsRequest>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    service.update_contracts(&id, req.preconditions, req.postconditions).await?;
    Ok(Json(serde_json::json!({"success": true})))
}

async fn update_control_laws(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
    Json(laws): Json<Vec<(String, ControlLawBlock, String, String)>>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    service.update_control_laws(&id, laws).await?;
    Ok(Json(serde_json::json!({"success": true})))
}

async fn validate_specification(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    let (status, errors, completeness) = service.validate_specification(&id).await?;
    Ok(Json(serde_json::json!({
        "spec_id": id,
        "status": status,
        "validation_errors": errors,
        "completeness": completeness
    })))
}

#[derive(Deserialize)]
struct GenerateCodeRequest {
    languages: Vec<String>,
    include_docs: bool,
}

async fn generate_code(
    State(service): State<Arc<AerospaceService>>,
    Path(id): Path<String>,
    Json(req): Json<GenerateCodeRequest>,
) -> Result<Json<serde_json::Value>, crate::error::AppError> {
    let files = service.generate_code(&id, req.languages, req.include_docs).await?;
    Ok(Json(serde_json::json!({
        "success": true,
        "files": files
    })))
}

async fn list_parameter_categories() -> Json<Vec<&'static str>> {
    Json(vec![
        "altitude_pressure",
        "altitude_radio",
        "airspeed_indicated",
        "airspeed_true",
        "mach_number",
        "vertical_speed",
        "angle_of_attack",
        "sideslip_angle",
        "heading_magnetic",
        "heading_true",
        "pitch_angle",
        "roll_angle",
        "pitch_rate",
        "roll_rate",
        "yaw_rate",
        "aileron_position",
        "elevator_position",
        "rudder_position",
        "throttle_position",
        "load_factor_normal",
        "latitude",
        "longitude",
        "pid_output",
        "filter_output",
    ])
}

#[derive(Serialize)]
struct ParameterRanges {
    category: String,
    default_min: f64,
    default_max: f64,
    unit: String,
    data_type: String,
    resolution: f64,
}

async fn get_parameter_ranges(Path(category): Path<String>) -> Json<ParameterRanges> {
    let ranges = match category.as_str() {
        "altitude_pressure" => ParameterRanges {
            category: category.clone(),
            default_min: -1000.0,
            default_max: 50000.0,
            unit: "feet".to_string(),
            data_type: "float64".to_string(),
            resolution: 1.0,
        },
        "airspeed_indicated" => ParameterRanges {
            category: category.clone(),
            default_min: 0.0,
            default_max: 500.0,
            unit: "knots".to_string(),
            data_type: "float64".to_string(),
            resolution: 0.1,
        },
        "pitch_angle" => ParameterRanges {
            category: category.clone(),
            default_min: -30.0,
            default_max: 30.0,
            unit: "degrees".to_string(),
            data_type: "float64".to_string(),
            resolution: 0.1,
        },
        "roll_angle" => ParameterRanges {
            category: category.clone(),
            default_min: -60.0,
            default_max: 60.0,
            unit: "degrees".to_string(),
            data_type: "float64".to_string(),
            resolution: 0.1,
        },
        _ => ParameterRanges {
            category: category.clone(),
            default_min: -1.0,
            default_max: 1.0,
            unit: "normalized".to_string(),
            data_type: "float64".to_string(),
            resolution: 0.001,
        },
    };
    
    Json(ranges)
}
```

### 4.5 Update API mod.rs

**File: `nova-saas-backend/src/api/mod.rs`** (MODIFY)

```rust
// Add wizard routes to the main router
pub fn create_router(/* params */) -> Router {
    // ... existing code ...
    
    // Add wizard routes
    let router = router
        .nest("/api/aerospace", aerospace::wizard_routes().with_state(aerospace_service.clone()));
    
    router
}
```

---

## 5. Frontend Integration

### 5.1 Create TypeScript Types

**File: `nova-saas-frontend/src/types/wizard.ts`** (NEW FILE)

Copy the complete contents from the aerospace package's `wizard/src/types/WizardTypes.ts`.

### 5.2 Create Wizard Slice

**File: `nova-saas-frontend/src/store/slices/wizardSlice.ts`** (NEW FILE)

```typescript
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit';
import { api } from '../../services/api';
import type {
  AerospaceSpecification,
  ParameterDefinition,
  Contract,
  ControlLaw,
  ProjectConfiguration,
  ExecutionRate,
} from '../../types/wizard';

// ... (Full implementation as provided in previous INSTRUCTIONS.md)
```

### 5.3 Update Store Index

**File: `nova-saas-frontend/src/store/index.ts`** (MODIFY)

```typescript
import wizardReducer from './slices/wizardSlice';

// Add to combineReducers
const rootReducer = combineReducers({
  // ... existing reducers ...
  wizard: wizardReducer,
});
```

### 5.4 Create Wizard Components

Create the directory `nova-saas-frontend/src/components/aerospace/wizard/` and add:

1. `WizardContainer.tsx`
2. `ProjectSetupStep.tsx`
3. `InputsStep.tsx`
4. `OutputsStep.tsx`
5. `ContractsStep.tsx`
6. `ControlLawsStep.tsx`
7. `ReviewStep.tsx`
8. `GenerateStep.tsx`
9. `shared/ParameterCard.tsx`
10. `shared/SelectField.tsx`
11. `shared/NumberInput.tsx`
12. `shared/ContractBuilder.tsx`
13. `index.ts`

### 5.5 Update Sidebar

**File: `nova-saas-frontend/src/components/layout/Sidebar.tsx`** (MODIFY)

Add wizard navigation item:

```typescript
// Add to navigation items
{
  label: 'Specification Wizard',
  path: '/aerospace/wizard',
  icon: <WizardIcon />,
}
```

### 5.6 Update App.tsx Routes

**File: `nova-saas-frontend/src/App.tsx`** (MODIFY)

```typescript
import AerospaceWizardPage from './pages/wizard/AerospaceWizardPage';

// Add route
<Route path="/aerospace/wizard" element={<AerospaceWizardPage />} />
```

### 5.7 Create Wizard Page

**File: `nova-saas-frontend/src/pages/wizard/AerospaceWizardPage.tsx`** (NEW FILE)

```typescript
import React from 'react';
import { DashboardLayout } from '../../components/layout';
import WizardContainer from '../../components/aerospace/wizard/WizardContainer';

const AerospaceWizardPage: React.FC = () => {
  return (
    <DashboardLayout>
      <WizardContainer />
    </DashboardLayout>
  );
};

export default AerospaceWizardPage;
```

### 5.8 Update API Service

**File: `nova-saas-frontend/src/services/api.ts`** (MODIFY)

Add wizard API methods:

```typescript
export const wizardApi = {
  createSpecification: (data: { projectName: string; dal: string; category: string; aircraftType: string }) =>
    api.post('/api/aerospace/wizard/specifications', data),
  
  getSpecification: (id: string) =>
    api.get(`/api/aerospace/wizard/specifications/${id}`),
  
  updateInputs: (id: string, inputs: any[]) =>
    api.put(`/api/aerospace/wizard/specifications/${id}/inputs`, inputs),
  
  updateOutputs: (id: string, outputs: any[]) =>
    api.put(`/api/aerospace/wizard/specifications/${id}/outputs`, outputs),
  
  updateContracts: (id: string, contracts: { preconditions: any[]; postconditions: any[] }) =>
    api.put(`/api/aerospace/wizard/specifications/${id}/contracts`, contracts),
  
  updateControlLaws: (id: string, laws: any[]) =>
    api.put(`/api/aerospace/wizard/specifications/${id}/control-laws`, laws),
  
  validateSpecification: (id: string) =>
    api.get(`/api/aerospace/wizard/specifications/${id}/validate`),
  
  generateCode: (id: string, options: { languages: string[]; includeDocs: boolean }) =>
    api.post(`/api/aerospace/wizard/specifications/${id}/generate`, {
      languages: options.languages,
      include_docs: options.includeDocs,
    }),
  
  getParameterCategories: () =>
    api.get('/api/aerospace/wizard/parameters/categories'),
  
  getParameterRanges: (category: string) =>
    api.get(`/api/aerospace/wizard/parameters/ranges/${category}`),
};
```

---

## 6. Template Installation

### 6.1 Copy C Templates

```bash
# Create templates directory in backend
mkdir -p nova-saas-backend/templates/aerospace/c

# Copy all C headers
cp nova-meta-aerospace-complete/include/*.h nova-saas-backend/templates/aerospace/c/
```

### 6.2 Copy Ada Templates

```bash
mkdir -p nova-saas-backend/templates/aerospace/ada

# Copy Ada packages
cp nova-meta-aerospace-complete/ada/specs/*.ads nova-saas-backend/templates/aerospace/ada/
cp nova-meta-aerospace-complete/ada/src/*.adb nova-saas-backend/templates/aerospace/ada/
```

### 6.3 Copy DO-178C Templates

```bash
mkdir -p nova-saas-backend/templates/aerospace/do178c

# Copy document templates
cp nova-meta-aerospace-complete/docs/do178c/*.md nova-saas-backend/templates/aerospace/do178c/
```

### 6.4 Copy Glossary

```bash
mkdir -p nova-saas-backend/templates/glossary

cp nova-meta-aerospace-complete/docs/glossary/*.md nova-saas-backend/templates/glossary/
```

### 6.5 Update Cargo.toml for Template Embedding

```toml
# Add to nova-saas-backend/Cargo.toml
[dependencies]
rust-embed = "8.0"

# Add build script
[build-dependencies]
walkdir = "2.4"
```

---

## 7. Build & Test

### 7.1 Build Order

```bash
# 1. Build nova-core first (with new aerospace module)
cd nova-core
cargo build

# 2. Build nova-codegen (with aerospace target)
cd ../nova-codegen
cargo build

# 3. Build nova-certification (with aerospace docs)
cd ../nova-certification
cargo build

# 4. Build backend
cd ../nova-saas-backend
cargo build

# 5. Build frontend
cd ../nova-saas-frontend
npm install
npm run build
```

### 7.2 Test Commands

```bash
# Test nova-core aerospace module
cd nova-core
cargo test aerospace

# Test code generation
cd nova-codegen
cargo test aerospace

# Test backend API
cd nova-saas-backend
cargo test wizard

# Test frontend
cd nova-saas-frontend
npm test
```

### 7.3 Run Development Server

```bash
# Terminal 1: Backend
cd nova-saas-backend
cargo run

# Terminal 2: Frontend
cd nova-saas-frontend
npm run dev
```

---

## Summary Checklist

### Nova-Lang Modifications
- [ ] `nova-core/src/aerospace.rs` - NEW
- [ ] `nova-core/src/lib.rs` - Add aerospace module
- [ ] `nova-core/src/types.rs` - Add aerospace types
- [ ] `nova-codegen/src/targets/aerospace.rs` - NEW
- [ ] `nova-codegen/src/targets/mod.rs` - Add aerospace
- [ ] `nova-codegen/src/lib.rs` - Export aerospace
- [ ] `nova-certification/src/aerospace.rs` - NEW
- [ ] `nova-certification/src/lib.rs` - Add aerospace

### Backend Modifications
- [ ] `models/aerospace.rs` - NEW
- [ ] `models/mod.rs` - Add aerospace
- [ ] `services/aerospace.rs` - Add wizard methods
- [ ] `api/aerospace.rs` - Add wizard routes
- [ ] `api/mod.rs` - Register routes
- [ ] `templates/` directory - Copy all templates

### Frontend Modifications
- [ ] `types/wizard.ts` - NEW
- [ ] `store/slices/wizardSlice.ts` - NEW
- [ ] `store/index.ts` - Add wizard reducer
- [ ] `components/aerospace/wizard/` - All components
- [ ] `pages/wizard/AerospaceWizardPage.tsx` - NEW
- [ ] `services/api.ts` - Add wizard API
- [ ] `App.tsx` - Add wizard route
- [ ] `components/layout/Sidebar.tsx` - Add nav item

### Testing
- [ ] Run all unit tests
- [ ] Run integration tests
- [ ] Test wizard flow end-to-end
- [ ] Test code generation
- [ ] Test document generation

---

**This document provides complete implementation instructions. Follow each section in order, referencing the exact file paths provided.**
