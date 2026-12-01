Welcome to the MCQFactory wiki!

# Setup (Linux)

Create a virtual environment.

```Bash
python3 -m venv venv
```

Activate the virtual environment.

```Bash
source venv/bin/activate
```

Install required packages.

```Bash
python -m pip install -r requirements.txt
```

Install source code.

```Bash
pip install -e .
```

# Test

```Bash
python -m unittest discover -v
```


