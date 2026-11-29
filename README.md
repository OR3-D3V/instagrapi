## Building and Testing from Source

### Requirements
- Python 3.11 or newer
- Git

### Setup

Clone the repository:

    git clone https://github.com/subzeroid/instagrapi.git
    cd instagrapi

Create and activate a virtual environment:

    python -m venv .venv

On macOS/Linux:

    source .venv/bin/activate

On Windows:

    .venv\Scripts\activate

Install the project and test dependencies:

    python -m pip install --upgrade pip
    python -m pip install -e ".[test]"

Install the optional MoviePy dependency:

    python -m pip install --no-deps "moviepy==2.2.1"

### Run Tests

    pytest -q tests/regression