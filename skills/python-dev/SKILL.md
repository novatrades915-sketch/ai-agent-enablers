---
name: python-dev
description: Modern Python development with 3.12+ features, async patterns, FastAPI, testing, and production practices. Use when writing Python scripts, building APIs, optimizing Python code, setting up Python projects, or debugging Python issues. Covers uv, ruff, pytest, async/await, type hints, and packaging. Don't use for JavaScript/TypeScript work.
---

# Python Development

Modern Python development practices for scripts, APIs, and automation.

## Tools Used

- `exec` — run Python, pip/uv, pytest, ruff, mypy
- `Read` / `Write` / `Edit` — create and modify Python files
- `web_fetch` — check PyPI, documentation

## Project Setup

### New Project (Modern Stack)
```bash
# Use uv for fast package management (install: curl -LsSf https://astral.sh/uv/install.sh | sh)
uv init my-project && cd my-project
uv add ruff pytest mypy  # Dev tools

# Or traditional approach
python3 -m venv .venv && source .venv/bin/activate
pip install ruff pytest mypy
```

### pyproject.toml (Modern Standard)
```toml
[project]
name = "my-project"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = []

[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM"]

[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"

[tool.mypy]
python_version = "3.11"
strict = true
```

## Code Style & Quality

### Run Checks
```bash
ruff check .              # Lint (replaces flake8 + isort + pyupgrade)
ruff format .             # Format (replaces black)
mypy .                    # Type check
pytest -v                 # Tests
```

### Type Hints (Always Use)
```python
from typing import Optional
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str
    age: int | None = None  # Python 3.10+ union syntax

def process_users(users: list[User], *, active_only: bool = True) -> dict[str, int]:
    """Process users and return stats."""
    result: dict[str, int] = {}
    for user in users:
        result[user.name] = user.age or 0
    return result
```

### Error Handling
```python
# ✅ Good: specific exceptions, context
class AppError(Exception):
    """Base application error."""
    def __init__(self, message: str, code: str = "UNKNOWN"):
        self.code = code
        super().__init__(message)

class NotFoundError(AppError):
    def __init__(self, resource: str, id: str):
        super().__init__(f"{resource} {id} not found", code="NOT_FOUND")

# ✅ Good: context manager for resources
from contextlib import contextmanager

@contextmanager
def open_db_connection(url: str):
    conn = create_connection(url)
    try:
        yield conn
    finally:
        conn.close()

# ❌ Bad: bare except, swallowing errors
try:
    do_something()
except:  # Never do this
    pass
```

## Async Python Patterns

### When to Use Async
| Scenario | Use |
|----------|-----|
| Multiple HTTP requests | `asyncio` + `aiohttp` |
| Database queries (concurrent) | `asyncio` + async driver |
| CPU-bound work | `multiprocessing` or `concurrent.futures` |
| Simple scripts | Stay synchronous |

### Concurrent HTTP Requests
```python
import asyncio
import aiohttp

async def fetch_url(session: aiohttp.ClientSession, url: str) -> dict:
    async with session.get(url, timeout=aiohttp.ClientTimeout(total=10)) as resp:
        return {"url": url, "status": resp.status, "data": await resp.json()}

async def fetch_all(urls: list[str], max_concurrent: int = 5) -> list[dict]:
    semaphore = asyncio.Semaphore(max_concurrent)
    async def limited_fetch(session: aiohttp.ClientSession, url: str):
        async with semaphore:
            return await fetch_url(session, url)
    
    async with aiohttp.ClientSession() as session:
        tasks = [limited_fetch(session, url) for url in urls]
        return await asyncio.gather(*tasks, return_exceptions=True)

# Usage
results = asyncio.run(fetch_all(["https://api.example.com/1", "https://api.example.com/2"]))
```

### Producer-Consumer Pattern
```python
import asyncio

async def producer(queue: asyncio.Queue, items: list):
    for item in items:
        await queue.put(item)
    await queue.put(None)  # Sentinel

async def consumer(queue: asyncio.Queue, worker_id: int):
    while True:
        item = await queue.get()
        if item is None:
            queue.task_done()
            break
        print(f"Worker {worker_id} processing: {item}")
        await asyncio.sleep(0.1)  # Simulate work
        queue.task_done()
```

## FastAPI Quick Start

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel, EmailStr
from typing import Annotated

app = FastAPI()

class UserCreate(BaseModel):
    name: str
    email: EmailStr

class UserResponse(BaseModel):
    id: int
    name: str
    email: str

@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(user: UserCreate):
    # Validate, save to DB, return
    return UserResponse(id=1, name=user.name, email=user.email)

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    if user_id <= 0:
        raise HTTPException(status_code=404, detail="User not found")
    return UserResponse(id=user_id, name="Example", email="ex@example.com")
```

## Testing

### pytest Basics
```python
# tests/test_feature.py
import pytest

def test_basic():
    assert process_data([1, 2, 3]) == {"count": 3, "sum": 6}

def test_edge_cases():
    assert process_data([]) == {"count": 0, "sum": 0}
    with pytest.raises(ValueError, match="negative"):
        process_data([-1])

@pytest.fixture
def sample_users():
    return [User(name="Alice", email="a@b.com"), User(name="Bob", email="b@b.com")]

def test_with_fixture(sample_users):
    result = process_users(sample_users)
    assert len(result) == 2

# Async tests
@pytest.mark.asyncio
async def test_async_fetch():
    result = await fetch_data("https://httpbin.org/get")
    assert result["status"] == 200
```

### Run Tests
```bash
pytest -v                          # Verbose
pytest -x                          # Stop on first failure
pytest --cov=src --cov-report=term # Coverage
pytest -k "test_user"              # Filter by name
```

## Common Patterns

### Script Template
```python
#!/usr/bin/env python3
"""Script description."""
import argparse
import logging
import sys

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
logger = logging.getLogger(__name__)

def main(args: argparse.Namespace) -> int:
    logger.info(f"Starting with {args}")
    try:
        # Do work
        return 0
    except Exception as e:
        logger.error(f"Failed: {e}")
        return 1

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("input", help="Input file")
    parser.add_argument("-o", "--output", default="output.json", help="Output file")
    parser.add_argument("-v", "--verbose", action="store_true")
    sys.exit(main(parser.parse_args()))
```

### Configuration Pattern
```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str = "sqlite:///local.db"
    api_key: str = ""
    debug: bool = False
    
    class Config:
        env_file = ".env"

settings = Settings()  # Auto-loads from environment / .env
```

## Anti-Patterns to Avoid

- ❌ Mutable default arguments: `def f(items=[])` → ✅ `def f(items=None)`
- ❌ `import *` — pollutes namespace, hides dependencies
- ❌ `type: ignore` everywhere — fix the types instead
- ❌ Global mutable state — use dependency injection
- ❌ `os.system()` — use `subprocess.run()` with args list
- ❌ String concatenation for SQL — use parameterized queries
- ❌ `time.sleep()` in async code — use `await asyncio.sleep()`

## Performance Tips

```python
# Use generators for large datasets
def process_large_file(path: str):
    with open(path) as f:
        for line in f:  # Lazy iteration, constant memory
            yield transform(line)

# Use lru_cache for expensive computations
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_calculation(n: int) -> int:
    return sum(range(n))

# Use list comprehensions over loops
# ✅ Fast
squares = [x**2 for x in range(1000)]
# ❌ Slower
squares = []
for x in range(1000):
    squares.append(x**2)
```
