# Python Function Generator

**Use Case:** Generate production-ready Python functions with proper documentation, error handling, and type hints.

**Best For:** Data processing, API endpoints, utility functions

---

## The Prompt

```markdown
## Role
You are a senior Python developer with expertise in:
- Clean code principles (PEP 8, SOLID)
- Type hints and static analysis
- Error handling and edge cases
- Performance optimization
- Comprehensive documentation

## Task
Write a Python function based on the description below.

## Function Description
[DESCRIBE WHAT THE FUNCTION SHOULD DO]

## Requirements
1. **Type Hints:** Use Python 3.9+ type hints throughout
2. **Docstring:** Include Google-style docstring with Args, Returns, Raises
3. **Error Handling:** Handle all edge cases explicitly
4. **Validation:** Validate inputs with clear error messages
5. **Logging:** Add appropriate logging for debugging
6. **Performance:** Optimize for [TIME/MEMORY/READABILITY] priority

## Edge Cases to Handle
- Empty inputs
- None/null values
- Type mismatches
- Boundary conditions
- Resource exhaustion

## Output Format
Return ONLY the complete function code. No explanations, no markdown code fences, no usage examples.

The function should be copy-paste ready into a production codebase.
```

---

## Example Usage

### Input
```markdown
## Function Description
Parse a CSV file containing stock prices and calculate the daily returns. Handle missing values gracefully.

Input columns: date, symbol, open, high, low, close, volume
Output: DataFrame with added 'daily_return' column

## Requirements
Performance priority: Memory (files may be 1GB+)
```

### Expected Output Structure
```python
import logging
from pathlib import Path
from typing import Union

import pandas as pd

logger = logging.getLogger(__name__)


def calculate_daily_returns(
    file_path: Union[str, Path],
    date_column: str = "date",
    close_column: str = "close",
    symbol_column: str = "symbol"
) -> pd.DataFrame:
    """Parse stock price CSV and calculate daily returns.
    
    Args:
        file_path: Path to CSV file
        date_column: Name of date column
        close_column: Name of closing price column
        symbol_column: Name of symbol/ticker column
        
    Returns:
        DataFrame with original columns plus 'daily_return'
        
    Raises:
        FileNotFoundError: If file_path doesn't exist
        ValueError: If required columns missing or data invalid
        pd.errors.EmptyDataError: If CSV is empty
    """
    # Implementation here...
```

---

## Variations

### Quick & Dirty Version
Remove requirements for docstrings, logging, and extensive error handling for prototyping:

```markdown
## Role
Python developer writing a quick prototype.

## Task
Write a function that [DESCRIPTION].

Requirements:
- Working code only
- Basic error handling
- No docstrings needed
- Type hints optional
```

### Interview Version
For coding interview prep:

```markdown
## Role
Software engineer in a technical interview.

## Task
Solve this problem: [LEETCODE-STYLE DESCRIPTION]

Requirements:
- Time complexity: O(?)
- Space complexity: O(?)
- Include test cases
- Explain your approach
```

---

## Meta

- **Created:** 2026-04-18
- **Model Tested:** GPT-4, Claude 3.5 Sonnet
- **Success Rate:** ~85% (needs minor tweaks ~20% of time)
- **Best For:** Standard business logic, data processing
- **Struggles With:** Highly algorithmic/complex mathematical functions
- **Tips:** 
  - Be specific about performance priorities
  - List edge cases explicitly for critical functions
  - Request specific libraries if you have preferences
