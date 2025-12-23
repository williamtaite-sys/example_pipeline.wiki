This document provides comprehensive technical documentation for the `data_processor.py` Python module.

---

# `data_processor.py` Documentation

## 1. Module Overview

The `data_processor.py` module is designed to facilitate the initial stages of data processing, specifically focusing on data cleaning and validation. It provides utility functions to standardize individual data records by cleaning their contents and ensuring that a collection of records adheres to a predefined structure by checking for the presence of essential fields. This module is crucial for maintaining data quality and consistency in data pipelines before further processing or storage.

## 2. Functions

### `clean_record(record)`

Cleans a single data record by performing two primary operations:
1.  It removes leading and trailing whitespace from all string values within the record.
2.  It converts all keys in the record dictionary to lowercase.

This function helps in standardizing the format of individual records, making them easier to process and query consistently, regardless of the original casing of keys or potential extraneous whitespace in string values.

#### Parameters

*   `record` (dict): The raw data record to be cleaned. It is expected to be a dictionary where keys represent field names and values are the associated data.

#### Return Values

*   `dict`: The cleaned record. All string values will have whitespace trimmed, and all keys will be converted to lowercase. Non-string values remain unchanged.

#### Usage Example

```python
from data_processor import clean_record

# Example 1: Basic cleaning
raw_record_1 = {
    " Name ": " Alice ",
    "AGE": 30,
    " City ": " New York "
}
cleaned_record_1 = clean_record(raw_record_1)
print("Cleaned Record 1:", cleaned_record_1)
# Expected Output: {'name': 'Alice', 'age': 30, 'city': 'New York'}

# Example 2: Record with non-string values
raw_record_2 = {
    "ID": " 123 ",
    " VALUE ": 100.5,
    " ACTIVE ": True
}
cleaned_record_2 = clean_record(raw_record_2)
print("Cleaned Record 2:", cleaned_record_2)
# Expected Output: {'id': '123', 'value': 100.5, 'active': True}
```

### `validate_data(data_list, required_fields)`

Checks if all records in a given list of data records contain a specified set of required fields. This function iterates through each record and verifies the presence of every field listed in `required_fields`. It collects and reports any missing fields, providing clear error messages for each identified issue.

This function is essential for enforcing data schema compliance, ensuring that critical data points are present in all records before they are used in downstream operations.

#### Parameters

*   `data_list` (list): A list of dictionaries, where each dictionary represents a single data record.
*   `required_fields` (list): A list of strings, where each string is the name of a field that must be present in every record within `data_list`.

#### Return Values

*   `tuple`: A tuple containing two elements:
    *   `bool`: `True` if all records are valid (i.e., all required fields are present in all records). `False` otherwise.
    *   `list`: A list of error messages (strings). This list will be empty if validation is successful. Each error message specifies the record index and the missing field.

#### Usage Example

```python
from data_processor import validate_data

# Sample data
data = [
    {"id": "1", "name": "Alice", "email": "alice@example.com"},
    {"id": "2", "name": "Bob", "email": "bob@example.com"},
    {"id": "3", "name": "Charlie", "phone": "555-1234"}, # Missing 'email'
    {"id": "4", "email": "diana@example.com"} # Missing 'name'
]

# Required fields for validation
fields_to_check = ["id", "name", "email"]

# Example 1: Successful validation (hypothetical, if all were valid)
# Let's create a valid subset
valid_data_subset = [
    {"id": "1", "name": "Alice", "email": "alice@example.com"},
    {"id": "2", "name": "Bob", "email": "bob@example.com"}
]
is_valid_subset, errors_subset = validate_data(valid_data_subset, fields_to_check)
print("Validation Result (Subset):")
print(f"Is Valid: {is_valid_subset}")
print(f"Errors: {errors_subset}\n")
# Expected Output:
# Is Valid: True
# Errors: []

# Example 2: Validation with errors
is_valid, errors = validate_data(data, fields_to_check)
print("Validation Result (Full Data):")
print(f"Is Valid: {is_valid}")
print(f"Errors: {errors}")
# Expected Output:
# Is Valid: False
# Errors: [
#   'Record 2 is missing required field: email',
#   'Record 3 is missing required field: name'
# ]