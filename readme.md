# Digital Guest Check-In — Diátaxis Documentation Portfolio

Author: **Marcell Vaz Fernandes**

---

## Overview

This repository contains a complete documentation portfolio for a fictional **Digital Guest Check-In system**, designed to demonstrate professional technical writing skills using the **Diátaxis documentation framework**.

The project models a real-world hospitality workflow where guest information is collected digitally before arrival, reducing reception friction, improving legal compliance, and streamlining hotel operations.

The documentation is structured to clearly separate:

- learning
- task execution
- system understanding
- technical reference

This mirrors how mature product documentation should be organized.

---

## System Concept

The Digital Guest Check-In system integrates with a hotel’s Property Management System (PMS) to automate guest registration before arrival.

### Core workflow

1. A reservation is created inside the PMS with guest details:
   - guest name
   - email
   - phone number
   - room assignment

2. The PMS pushes reservation data to the Digital Check-In service.

3. The system sends a secure invitation to the guest.

4. The guest completes a legally required hospitality registration form digitally, including:
   - identity validation
   - document verification
   - optional biometric confirmation
   - digital signature

5. Submitted data is stored and synchronized back to the PMS.

6. Upon arrival, reception verifies completion and begins the stay without paperwork delays.

The system also generates official hospitality registration documentation automatically.

---

## Operational Goals Modeled

This fictional system was designed to represent realistic hospitality software objectives:

- reduce reception workload
- eliminate paper registration bottlenecks
- improve guest experience
- maintain legal compliance
- tolerate PMS outages through standalone operation
- support reminder automation and dashboard monitoring

The workflow includes status tracking:

```
Pending → Initiated → Completed
```

with partial save capability, retry mechanisms, and recovery scenarios.

---

## Documentation Architecture — Diátaxis

This portfolio intentionally follows the Diátaxis framework:

### Tutorials

Guided learning paths focused on accomplishing tasks step-by-step.

### How-to guides

Practical instructions for solving specific operational situations.

### Reference

Precise descriptions of system behaviors, structures, and definitions.

### Explanation

Contextual understanding of design decisions and operational impact.

This separation demonstrates structured documentation thinking rather than mixed content.

---

## Why This Project Exists

This repository is not a product manual — it is a **technical writing showcase**.

It demonstrates the ability to:

- model real operational workflows
- structure documentation for clarity
- design learning paths
- separate conceptual vs procedural content
- represent integrations and system behaviors
- communicate complex processes simply

Everything here is fictional but grounded in realistic hospitality operations.

---

## Running the Documentation Locally

Install MkDocs:

```bash
python -m pip install mkdocs mkdocs-material
```

Run locally:

```bash
python -m mkdocs serve
```

Open:

```
http://127.0.0.1:8000
```

---

## Intended Audience

This portfolio is aimed at:

- hiring managers evaluating technical writing structure
- product teams interested in documentation strategy
- engineers reviewing system modeling clarity
- hospitality workflow designers

---

## Portfolio Highlights

- Realistic system modeling
- Integration scenarios
- Operational workflows
- Legal compliance simulation
- Failure and recovery handling
- Dashboard and lifecycle design
- Diátaxis architecture implementation

---

## Disclaimer

This is a fictional system created exclusively for documentation portfolio purposes.

No proprietary software, real guest data, or production systems are represented.

---

## Author

**Marcell Vaz Fernandes**  
Technical Writing Portfolio Project

---

End of README.
