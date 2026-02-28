# PSA Utils

A central collection of utilities for PSA projects.

## Modules

### 1. Logger
A high-visibility, block-structured logging utility designed for clean terminal output and file tracking.

#### Features
- **Block Alignment:** Fixed-width columns for Time, Level, Context, and Location for maximum readability.
- **Color Coding:** Full-line coloring (DEBUG=Cyan, INFO=Blue, WARNING=Yellow, ERROR=Red).
- **Session Clean:** Optional wiping of old logs on startup using `clear_old_logs=True`.
- **Dual Output:** Simultaneous colored console output and clean, formatted file logs.

#### Quick Start
```python
from psa_utils import configure_logging, get_logger
import logging

# Initialize once at application start
configure_logging(log_dir="logs", clear_old_logs=True)

# Create module-specific logger
log = get_logger("Server", filename="api.log", level=logging.DEBUG)

log.debug("System initialization started")
log.info("API server online")