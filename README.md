# Daytona Chart Generator Example

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Daytona](https://img.shields.io/badge/Daytona-SDK-FF6B6B)](https://www.daytona.io/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?logo=python&logoColor=white)](https://matplotlib.org/)

Example project demonstrating the Daytona SDK's chart generation capabilities — executes matplotlib code in sandboxed environments and extracts structured chart data with PNG artifacts.

## Features

- **Sandboxed execution** — runs matplotlib code in isolated Daytona containers
- **Structured chart parsing** — extracts data from line, scatter, bar, pie, and box-and-whisker charts
- **PNG artifact extraction** — automatically saves chart images from sandbox output
- **Composite chart support** — handles multi-chart outputs with typed parsing
- **Auto-provisioned environments** — spins up Debian containers with pip-installed dependencies

## Charts Generated

| Chart Type | Description |
|-----------|-------------|
| Line Chart | Sine wave with labeled axes |
| Scatter Plot | Color-mapped scatter with variable point sizes |
| Bar Chart | Category comparison with styled bars |
| Pie Chart | Distribution percentages with legend |
| Box & Whisker | Statistical distribution across groups |

## Tech Stack

- **Language**: Python 3.13
- **SDK**: Daytona (sandbox creation and code execution)
- **Visualization**: Matplotlib + NumPy (executed inside sandbox)

## Getting Started

### Prerequisites

- Python 3.10+
- Daytona account and SDK configured

### Installation

```bash
pip install daytona matplotlib numpy
```

### Run

```bash
python app.py
```

The script creates a Daytona sandbox, executes matplotlib code inside it, saves chart PNGs locally, and prints structured chart data to the console.

## How It Works

1. **Create sandbox** from a Debian slim image with matplotlib pre-installed
2. **Execute Python code** that generates 5 different chart types
3. **Parse chart artifacts** from the sandbox response (typed as Line, Scatter, Bar, Pie, BoxAndWhisker)
4. **Save PNG images** decoded from base64 artifacts
5. **Clean up** by deleting the sandbox

## Project Structure

```
├── app.py       # Main script — sandbox creation, code execution, chart extraction
└── README.md
```

## License

MIT
