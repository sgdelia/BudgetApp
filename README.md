# BudgetApp
A Python project written to import and clean personal expense data from an Excel or csv export. Standardizes "Date," "Amount," "Description," and "Category" data. Total expenses are itemized, summed by category, and copied to clipboard. 

## Setup
Install the dependencies with:

```powershell
python -m pip install -r requirements.txt
```

Python 3.15 is supported. The dependency versions in `requirements.txt` are selected for its Windows wheels.
# Example Usage
## Arguments
- -p or --path is the location of the exported data
- -t is the type of statement export, either 'bank' or 'amex'  

## Example
python3 BudgetScript.py --path <Path to Export\> -t <Export Type\>