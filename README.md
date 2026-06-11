# Email1

A simple Python app that gathers fake person information and saves it into a SQLite database using a browser-based HTML interface.

## Files

- `main.py` - Python web server and HTML app for entering person information.
- `schema.sql` - SQL file that creates the `people` table.
- `.gitignore` - Ignores the `database.db` file.
- `database.db` - The SQLite database file created at runtime.

## Requirements

- Python 3
- No external libraries needed

## How to run

1. Open a terminal in the project folder.
2. Run:

```bash
python main.py
```

3. Open your browser and visit:

```text
http://localhost:8000
```

4. Use the form to add fake people.
5. The page displays all saved records below the form.
