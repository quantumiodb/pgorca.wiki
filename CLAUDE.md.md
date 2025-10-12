# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Apache Cloudberry (Incubating) is an advanced open-source Massively Parallel Processing (MPP) database, evolved from Greenplum Database with a newer PostgreSQL kernel (14.4). It serves as a data warehouse and supports large-scale analytics and AI/ML workloads.

**Key Characteristics:**
- MPP architecture with coordinator-segment model
- Dual optimizer support: PostgreSQL planner and GPORCA (optional)
- Based on PostgreSQL 14.4 with Cloudberry-specific extensions in `cdb/` directories

## Build System

Cloudberry uses a GNU Make-based build system with autotools configuration:

### Initial Configuration
```bash
# Configure with standard options (default prefix: /usr/local/cbdb)
./configure --with-perl --with-python --with-libxml --with-gssapi --prefix=/usr/local/cloudberry

# Common configure options:
# --disable-orca    # Build without GPORCA optimizer
# --disable-pxf     # Build without PXF extension framework
# --enable-debug    # Build with debug symbols and assertions
# --prefix=PATH     # Installation directory (default: /usr/local/cbdb)
```

### Core Build Commands
```bash
# Build the database
make -j8

# Install (after building)
make -j8 install

# Clean builds
make clean          # Remove built files
make distclean      # Remove all generated files including configure output

# Bring environment into shell
source /usr/local/cloudberry/cloudberry-env.sh
```

### Demo Cluster
```bash
# Create and start demo cluster
make create-demo-cluster
source gpAux/gpdemo/gpdemo-env.sh

# Alternative with custom settings
DATADIRS=/tmp/cbdb-cluster PORT_BASE=5555 make cluster
```

## Testing

### Primary Test Commands
```bash
# Main regression test suite (runs both PostgreSQL and Cloudberry tests)
make installcheck-world

# Specific test suites
make -C src/test/regress installcheck-good       # Combined parallel + greenplum schedules
make -C src/test/regress installcheck-cbdb        # Cloudberry-specific tests only
make -C src/test/isolation2 installcheck          # Cloudberry isolation/concurrency tests
make -C src/test/isolation installcheck           # PostgreSQL isolation tests
make -C src/test installcheck-cbdb-parallel       # Parallel execution tests

# Run single test file(s)
make -C src/test/regress installcheck-good EXTRA_TESTS="test_name another_test"

# Test with custom port (if demo cluster uses non-default port)
PGPORT=7000 make installcheck-world

# Test with optimizer settings
PGOPTIONS='-c optimizer=on' make installcheck-world
PGOPTIONS='-c optimizer=off' make installcheck-world

# Test ORCA with parallel execution enabled
PGOPTIONS='-c optimizer=on -c enable_parallel=on -c min_parallel_table_scan_size=0 -c parallel_setup_cost=0 -c max_parallel_workers_per_gather=2' make -C src/test/regress installcheck-good
```

### Test Organization
- `src/test/regress/` - Core PostgreSQL + Cloudberry regression tests
  - `parallel_schedule` - PostgreSQL baseline tests
  - `greenplum_schedule` - Cloudberry-specific tests
  - `installcheck-good` runs both schedules
- `src/test/isolation2/` - Cloudberry-specific isolation and concurrency tests
- `src/test/isolation/` - Standard PostgreSQL isolation tests
- `contrib/*/` - Individual extension tests (run `make installcheck` in each)
- `gpcontrib/*/` - Cloudberry-specific contrib extensions

**Important:** Always use `installcheck` targets (not `check`) as Cloudberry requires a running cluster. The `check` target attempts to start a temporary instance which doesn't work for MPP.

## Architecture

### Key Components
- **Core Database Engine** (`src/backend/`) - PostgreSQL 14.4-based engine with Cloudberry extensions
- **CDB Layer** (`src/backend/cdb/`) - Cloudberry-specific MPP functionality
  - Query dispatch and execution coordination
  - Inter-segment communication (Motion nodes)
  - Distributed transaction management
  - Path/plan generation for MPP execution
  - Most Cloudberry-specific code lives here
- **GPORCA** (`src/backend/gporca/`) - Advanced cost-based query optimizer (C++, optional)
  - Alternative to PostgreSQL planner
  - Better for complex analytical queries
  - Can be enabled/disabled per-query with `optimizer` GUC
- **Cluster Management** (`gpMgmt/`) - Python-based cluster administration tools
- **Extensions** (`contrib/`, `gpcontrib/`) - Database extensions and utilities

### Directory Structure
- `src/` - Core database source code (C/C++)
  - `src/backend/cdb/` - All Cloudberry MPP-specific backend code
  - `src/backend/gporca/` - GPORCA optimizer implementation
  - `src/test/regress/` - Regression test suite
  - `src/test/isolation2/` - Cloudberry isolation tests
- `gpMgmt/` - Cluster management utilities (Python)
- `gpcontrib/` - Cloudberry-specific extensions
- `contrib/` - Standard PostgreSQL extensions
- `gpAux/` - Development tools
  - `gpAux/gpdemo/` - Demo cluster scripts and configuration

### File Patterns
- `*.mk`, `Makefile*` - Build system files
- `*.sql` - SQL test files and schema definitions
- `*.c`, `*.h` - C source and header files
- `*.py` - Python management tools and tests
- `*.pl` - Perl utility scripts

## Parallel Execution Model

Cloudberry supports **intra-segment parallel execution** through GPORCA, combining MPP parallelism with worker-level parallelism.

### Execution Hierarchy

Cloudberry's parallel execution has a **two-tier architecture**:

```
Query Coordinator
    ↓
Segments (MPP parallelism - inter-segment)
    ↓
Workers per Segment (Parallel execution - intra-segment)
```

**Key Concepts:**
- **Segment-level distribution**: Data distributed across segments (nodes) using hash, random, or replicated strategies
- **Worker-level distribution**: Within each segment, multiple parallel workers scan local data independently
- **Hierarchical model**: Worker parallelism is **independent** of MPP distribution

### ORCA Parallel Scan Implementation

Located in `src/backend/gporca/`:

**Core Components:**
- `CPhysicalParallelTableScan` - Physical operator for parallel table scans
- `CDistributionSpecWorkerRandom` - Worker-level random distribution specification
- `CXformGet2ParallelTableScan` - Transformation from logical Get to parallel scan
- Cost model adjustments in `CCostModelGPDB::CostParallelTableScan()`

**Key Files:**
- `libgpopt/include/gpopt/operators/CPhysicalParallelTableScan.h`
- `libgpopt/src/operators/CPhysicalParallelTableScan.cpp`
- `libgpopt/include/gpopt/base/CDistributionSpecWorkerRandom.h`
- `libgpopt/src/base/CDistributionSpecWorkerRandom.cpp`
- `libgpopt/include/gpopt/xforms/CXformGet2ParallelTableScan.h`
- `libgpopt/src/xforms/CXformGet2ParallelTableScan.cpp`

### Parallel Safety Checks

ORCA's parallel scan transformation performs comprehensive safety checks:

**Incompatible Operations** (rejected for parallel execution):
- CTE producers/consumers (`EopLogicalCTEProducer`, `EopLogicalCTEConsumer`)
- Dynamic table/index scans (`EopLogicalDynamicGet`, `EopLogicalDynamicIndexGet`)
- Foreign scans (`EopLogicalForeignGet`)
- Index-only scans (`EopLogicalIndexOnlyGet`)
- Bitmap table scans (`EopLogicalBitmapTableGet`)
- Set operations (UNION, INTERSECT, EXCEPT)
- Const table gets (`EopLogicalConstTableGet`)
- Replicated tables

**Distribution Requirements:**
- Only segment-distributed tables (hash or random) support parallel scans
- Replicated and coordinator-only tables are excluded

### Configuration Parameters

**Primary GUC:**
```sql
max_parallel_workers_per_gather = N  -- Number of parallel workers per segment (default: 2)
```

**Parallel Enablement:**
```sql
-- Enable parallel plans (checked by planner)
-- Query must be parallel-safe (no parallel-unsafe functions)
-- Cursor options must allow parallel execution
```

**Cost-related GUCs** (from PostgreSQL):
```sql
parallel_setup_cost = 1000.0      -- Cost of starting parallel workers
parallel_tuple_cost = 0.1         -- Cost per tuple in parallel mode
```

### Cost Model

ORCA's parallel cost model (`CCostModelGPDB::CostParallelTableScan`):

**Formula:**
```
ParallelCost = (BaseScanCost / (Workers × Efficiency)) + WorkerStartupCost
```

**Efficiency Degradation:**
- Uses logarithmic scaling: `Efficiency = 1 / (1 + 0.1 × log₂(workers))`
- 2 workers: 91% efficiency
- 4 workers: 83% efficiency
- 8 workers: 77% efficiency

**Cost Conversion:**
- PostgreSQL's `parallel_setup_cost` converted to ORCA scale (×0.001)
- Accounts for ORCA's different cost unit scale

### Plan Translation

**DXL → Executor Translation** (`CTranslatorDXLToPlStmt::TranslateDXLParallelTblScan`):

Parallel table scans translate to PostgreSQL `SeqScan` nodes with:
```c
plan->parallel_aware = true;   // Operator knows it's in parallel mode
plan->parallel_safe = true;    // Safe for parallel execution
plan->parallel = N;            // Number of workers
plan->plan_rows = rows / N;    // Per-worker row estimate
```

### Rewindability Constraints

Parallel table scans are **non-rewindable** (`ErtNone`):
- Cannot be used as inner child of nested loop joins
- Requires materialization (Spool) if rewindability needed
- Validation in `CPhysicalParallelTableScan::FValidContext()`

### Development Guidelines

**When Adding Parallel-Aware Operators:**
1. Extend from appropriate physical operator base class
2. Implement `FValidContext()` to reject incompatible contexts (e.g., NL inner child)
3. Set rewindability specification in `PrsDerive()`
4. Handle worker-level distribution in `PdsDerive()`
5. Update `CXformGet2ParallelTableScan::FHasParallelIncompatibleOps()` if needed

**Testing Parallel Execution:**
```bash
# Enable parallel execution in tests
PGOPTIONS='-c optimizer=on -c max_parallel_workers_per_gather=2' \
  make -C src/test/regress installcheck-good

# Verify parallel plan
psql -c "set optimizer=on; set max_parallel_workers_per_gather=2;
         explain select * from large_table;"
```

**Debugging:**
```sql
-- Check if parallel plan was chosen
explain (verbose) select * from table;
-- Look for "parallel_aware: true" and "Workers Planned: N"

-- Disable parallel execution
set max_parallel_workers_per_gather = 0;
```

### Known Limitations

- No parallel support for dynamic partition scans (partition pruning at runtime)
- Index scans not parallelized by ORCA (sequential only)
- CTE scans excluded from parallelization
- Parallel degree is **uniform** across all table scans in a query

## Development Workflow

### Code Style
- Follow existing PostgreSQL coding conventions
- Use tabs for indentation in C code
- Maintain compatibility with PostgreSQL patterns
- Place Cloudberry-specific code in `cdb/` subdirectories when possible

### Testing Requirements
- Always run `make installcheck-world` before submitting changes
- For specific areas, run targeted test suites (e.g., `installcheck-good` for core changes)
- Test both with GPORCA on and off if query planning is affected
- Ensure demo cluster is running before testing

### Common Development Tasks
```bash
# Build and test cycle
make -j8 && make installcheck-world

# Quick test of specific component
make -C src/test/regress installcheck-good

# Check syntax/compilation without full build
make -C src/backend/

# Rebuild after configure changes
make distclean && ./configure [options] && make -j8
```

### Special Considerations
- **MPP Architecture**: Always consider coordinator vs segment execution
  - Some operations run only on coordinator (e.g., DDL coordination)
  - Others dispatch to segments (e.g., table scans, joins)
  - Motion nodes handle data redistribution between segments
- **Dual Optimizer System**: Test changes with both optimizers when relevant
  - PostgreSQL planner: `set optimizer=off`
  - GPORCA: `set optimizer=on`
  - Some tests have separate answer files for each optimizer
- **Demo Cluster**: Development requires a running cluster
  - Use `gpAux/gpdemo/` for local development
  - Default port is typically 7000 (check `gpdemo-env.sh`)
  - Environment must be sourced: `source gpAux/gpdemo/gpdemo-env.sh`

## Debugging and Development

### Connecting to Demo Cluster
```bash
# After starting demo cluster, source environment
source gpAux/gpdemo/gpdemo-env.sh

# Connect with psql (uses PGPORT from environment)
psql postgres

# Or specify port explicitly
psql -p 7000 postgres
```

### Examining Query Plans
```bash
# View PostgreSQL planner's plan
psql -c "set optimizer=off; explain <query>;"

# View GPORCA's plan
psql -c "set optimizer=on; explain <query>;"

# See which optimizer was used
psql -c "set optimizer=on; explain (verbose) <query>;" | grep "Optimizer"
```

### Common GUCs for Development
```sql
-- Optimizer selection
set optimizer = on|off;

-- Parallel execution (works with both optimizers)
set enable_parallel = on;
set max_parallel_workers_per_gather = 2;
set parallel_setup_cost = 0;
set min_parallel_table_scan_size = 0;

-- Debugging query execution
set client_min_messages = log;
set log_min_messages = debug1;

-- Show data distribution
set gp_enable_segment_debug_info = on;
```
