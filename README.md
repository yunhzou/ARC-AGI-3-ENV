# ARC-AGI-3 Development Environment

This repository contains the setup for developing and experimenting with ARC-AGI-3 (Abstraction and Reasoning Corpus) interactive reasoning benchmark.

## Overview

ARC-AGI-3 is an Interactive Reasoning Benchmark designed to measure AI systems' ability to generalize in novel, unseen environments. This setup includes:

- **ARC-AGI Toolkit** (`arc-agi-toolkit/`) - Official Python SDK for interacting with ARC-AGI-3 environments
- **ARC-AGI-3 Agents** (`arc-agi-3-agents/`) - Reference agent implementations and examples

## Quick Start

### 1. Activate the Environment

```bash
# Using mamba (recommended)
mamba activate arc-agi-3

# Or using conda
conda activate arc-agi-3
```

### 2. Set Your API Key (Optional)

Get an API key from [https://three.arcprize.org](https://three.arcprize.org) for access to more games and online features.

```bash
# Option 1: Export directly
export ARC_API_KEY="your-api-key-here"

# Option 2: Add to .env file
echo 'ARC_API_KEY=your-api-key-here' >> .env
```

> Note: Without an API key, the toolkit uses an anonymous key with limited access.

### 3. Play Your First Game

```bash
cd arc-agi-toolkit
python quickstart.py
```

Or in Python:

```python
import arc_agi
from arcengine import GameAction, GameState

# Initialize the ARC-AGI-3 client
arc = arc_agi.Arcade()

# Create an environment with terminal rendering
env = arc.make("ls20", render_mode="terminal")

# Check available actions
print(env.action_space)

# Take an action
obs = env.step(GameAction.ACTION1)

# Check your scorecard
print(arc.get_scorecard())
```

## Directory Structure

```
ARC-AGI3/
├── arc-agi-toolkit/          # ARC-AGI Toolkit (SDK)
│   ├── arc_agi/              # Main package
│   ├── quickstart.py         # Quick start example
│   ├── main.py               # CLI entry point
│   └── test_environment_files/
├── arc-agi-3-agents/         # Agent implementations
│   ├── agents/               # Various agent implementations
│   │   ├── random/           # Random action agent
│   │   ├── langchain/        # LangChain-based agent
│   │   └── smolagent/        # SmolaGent-based agent
│   └── main.py               # Agent runner
└── README.md                 # This file
```

## Using the ARC-AGI Toolkit

### Available Games

List all available environments:

```python
import arc_agi

arc = arc_agi.Arcade()
envs = arc.get_environments()
for env in envs:
    print(f"{env.game_id}: {env.title}")
```

### Creating an Environment

```python
# Basic creation with terminal rendering
env = arc.make("ls20", render_mode="terminal")

# With specific seed for reproducibility
env = arc.make("ls20", seed=42)

# With recording enabled
env = arc.make("ls20", save_recording=True)

# Fast terminal rendering (unbounded FPS)
env = arc.make("ls20", render_mode="terminal-fast")

# Matplotlib visualization
env = arc.make("ls20", render_mode="human")
```

### Taking Actions

```python
from arcengine import GameAction, GameState
import random

# Simple action
obs = env.step(GameAction.ACTION1)

# Complex action with coordinates
obs = env.step(
    GameAction.ACTION6,
    data={"x": 32, "y": 32}
)

# Check game state
if obs and obs.state == GameState.WIN:
    print("You won!")
elif obs and obs.state == GameState.GAME_OVER:
    env.reset()
```

### Managing Scorecards

```python
# Create a new scorecard
scorecard_id = arc.create_scorecard(tags=["experiment", "v1"])

# Use specific scorecard for an environment
env = arc.make("ls20", scorecard_id=scorecard_id)

# Get scorecard results
scorecard = arc.get_scorecard()
print(f"Score: {scorecard.score}")
print(f"Games played: {len(scorecard.games)}")

# Close scorecard
final = arc.close_scorecard()
```

## Running the Reference Agents

Navigate to the agents directory and run:

```bash
cd arc-agi-3-agents

# Run random agent
python main.py --agent=random --game=ls20

# Run with different games
python main.py --agent=random --game=fto9
python main.py --agent=random --game=vc33
```

### Available Agents

| Agent | Description |
|-------|-------------|
| `random` | Generates random actions |
| `langchain` | Uses LangChain for LLM-based reasoning |
| `smolagent` | Uses HuggingFace's smolagents |

## Operation Modes

The toolkit supports three operation modes:

```python
from arc_agi import Arcade, OperationMode

# Normal mode: local + API (default)
arc = Arcade(operation_mode=OperationMode.NORMAL)

# Online mode: API only
arc = Arcade(operation_mode=OperationMode.ONLINE)

# Offline mode: local only (no API required)
arc = Arcade(operation_mode=OperationMode.OFFLINE)
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ARC_API_KEY` | API key for ARC Prize API | Anonymous key |
| `ARC_BASE_URL` | Base URL for API | `https://three.arcprize.org` |
| `OPERATION_MODE` | `NORMAL`, `ONLINE`, or `OFFLINE` | `NORMAL` |
| `ENVIRONMENTS_DIR` | Directory for local game files | `environment_files` |
| `RECORDINGS_DIR` | Directory for recordings | `recordings` |

## Creating Custom Environments

You can create custom game environments. See the [official documentation](https://docs.arcprize.org/add_game) for details.

## Running Tests

```bash
# Test the toolkit
cd arc-agi-toolkit
pytest

# Test the agents
cd arc-agi-3-agents
pytest
```

## Resources

- **Documentation**: [https://docs.arcprize.org](https://docs.arcprize.org)
- **ARC Prize Website**: [https://arcprize.org](https://arcprize.org)
- **ARC-AGI-3 Portal**: [https://three.arcprize.org](https://three.arcprize.org)
- **Toolkit Repository**: [https://github.com/arcprize/ARC-AGI](https://github.com/arcprize/ARC-AGI)
- **Agents Repository**: [https://github.com/arcprize/ARC-AGI-3-Agents](https://github.com/arcprize/ARC-AGI-3-Agents)
- **Tutorial Video**: [https://youtu.be/xEVg9dcJMkw](https://youtu.be/xEVg9dcJMkw)

## Troubleshooting

### Environment not found

Make sure you've activated the environment:
```bash
mamba activate arc-agi-3
```

### API Key errors

If you see authentication errors, either:
1. Set a valid API key: `export ARC_API_KEY="your-key"`
2. Use offline mode for local-only execution

### Import errors

Ensure the toolkit is installed:
```bash
pip install arc-agi
```

## License

Both the ARC-AGI Toolkit and ARC-AGI-3 Agents are licensed under the MIT License.

## Citation

```bibtex
@software{arc_agi,
  author       = {ARC Prize Foundation},
  title        = {ARC-AGI Toolkit},
  year         = {2026},
  url          = {https://github.com/arcprize/ARC-AGI}
}
```
