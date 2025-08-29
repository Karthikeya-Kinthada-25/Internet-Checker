# Internet Connection Test Script

A simple Python script to test internet connectivity by attempting to connect to Google.

## Overview

This script checks whether your device has an active internet connection by sending a `GET` request to `https://www.google.com`. It uses the popular `requests` library to perform the HTTP request and handles common connection errors gracefully.

## Features
- Tests internet connectivity by reaching a reliable external website (Google)
- Handles connection errors and timeouts
- Provides clear console output about connection status
- Returns a boolean result (`True` for success, `False` for failure)

## Usage

1. Make sure you have Python and `requests` installed.
2. Save the script as `InternetCheck.py` (or any name you prefer).
3. Run the script:

```bash
python InternetCheck.py
```

## Example Output

```
Attempting to connect to https://www.google.com/ to determine internet connection status.
https://www.google.com/
Connection to https://www.google.com/ was successful.
```

Or, in case of failure:

```
Attempting to connect to https://www.google.com/ to determine internet connection status.
https://www.google.com/
Failed to connect to https://www.google.com/.
```

## Requirements

- Python 3.x
- `requests` library

Install dependencies:

```bash
pip install requests
```

## Functions

### `internet_connection_test()`
- **Purpose**: Checks if the device can connect to the internet.
- **Returns**: `True` if connection succeeds, `False` otherwise.
- **Exceptions Handled**:
  - `ConnectionError`: If the network connection fails
  - Generic exceptions (e.g., DNS failure, timeout)
