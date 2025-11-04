# Requirements-Misdirection-Compiler

A Clarity smart contract system that converts clear goals into mutually exclusive acceptance criteria, bringing chaos theory to project management.

## Overview

The Requirements-Misdirection-Compiler is a decentralized system built on the Stacks blockchain that manages project requirements through creative misdirection. It consists of two core contracts that work together to create a unique project management experience.

## Contracts

### gantt-chart-escherizer
Projects timelines onto non-Euclidean sprints, transforming linear project schedules into impossible geometries that make traditional project management tools obsolete.

**Key Features:**
- Create and manage timeline projections
- Track sprint iterations in non-linear space
- Calculate paradoxical deadlines
- Handle multi-dimensional project phases
- Store timeline metadata on-chain

### stakeholder-schrodinger
Makes every decision both approved and not approved until launch, implementing quantum superposition for project decision-making.

**Key Features:**
- Create quantum decision states
- Manage stakeholder approvals in superposition
- Collapse decision states at observation
- Track decision history across states
- Implement voting mechanisms with probabilistic outcomes

## Technical Architecture

Both contracts are built using Clarity, the smart contract language for the Stacks blockchain. They utilize:
- Data maps for efficient storage
- Public and read-only functions for state management
- Error handling with descriptive codes
- Unsigned integer arithmetic for counters and IDs
- Principal-based access control

## Installation

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm (optional, for testing)

### Setup
```bash
# Clone the repository
git clone <repository-url>
cd Requirements-Misdirection-Compiler

# Check contracts
clarinet check

# Run tests
clarinet test
```

## Usage

### gantt-chart-escherizer

```clarity
;; Create a new timeline projection
(contract-call? .gantt-chart-escherizer create-timeline "Q1 2025" u90 u4)

;; Add a sprint to a timeline
(contract-call? .gantt-chart-escherizer add-sprint u1 "Sprint Alpha" u14 u3)

;; Calculate paradoxical deadline
(contract-call? .gantt-chart-escherizer calculate-paradox u1 u2)
```

### stakeholder-schrodinger

```clarity
;; Create a new decision
(contract-call? .stakeholder-schrodinger create-decision "Feature X Approval" u5)

;; Vote on a decision
(contract-call? .stakeholder-schrodinger vote-decision u1 true)

;; Collapse decision state
(contract-call? .stakeholder-schrodinger collapse-state u1)
```

## Contract Functions

### gantt-chart-escherizer Functions
- `create-timeline`: Initialize a new non-Euclidean timeline
- `add-sprint`: Add a sprint iteration to a timeline
- `update-sprint-status`: Modify sprint state
- `calculate-paradox`: Compute paradoxical deadline metrics
- `get-timeline`: Retrieve timeline information
- `get-sprint`: Fetch sprint details

### stakeholder-schrodinger Functions
- `create-decision`: Initialize a quantum decision state
- `vote-decision`: Cast a vote in superposition
- `collapse-state`: Observe and collapse decision state
- `get-decision`: Retrieve decision information
- `check-vote`: Verify voting status
- `get-approval-rate`: Calculate current approval probability

## Error Codes

### gantt-chart-escherizer
- `u100`: Unauthorized access
- `u101`: Timeline not found
- `u102`: Sprint not found
- `u103`: Invalid dimensions
- `u104`: Timeline already exists

### stakeholder-schrodinger
- `u200`: Unauthorized access
- `u201`: Decision not found
- `u202`: Already voted
- `u203`: Decision already collapsed
- `u204`: Invalid quorum

## Development

### Running Tests
```bash
clarinet test
```

### Deploying
```bash
clarinet deploy
```

## Contributing

Contributions are welcome! Please ensure all contracts pass `clarinet check` before submitting.

## License

MIT License

## Acknowledgments

Built with Clarity on the Stacks blockchain, bringing quantum uncertainty and non-Euclidean geometry to project management.
