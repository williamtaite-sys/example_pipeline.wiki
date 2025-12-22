This document provides comprehensive technical documentation for the `data_processor.py` module.

---

## `data_processor.py` Module Documentation

### 1. Module Overview

The `data_processor.py` module offers essential utilities designed for the robust cleaning and validation of pipeline data. It includes functions to standardize individual data records by cleaning string values and normalizing keys, and to ensure the completeness of datasets by verifying the presence of specified required fields across multiple records. This module is ideal for initial data preparation steps in data pipelines.

### 2. Functions

---

#### `clean_record(record)`

Cleans a single data record by standardizing its format. This involves removing any leading or trailing whitespace from string values and converting all dictionary keys to lowercase for consistent access.

##### Parameters

*   `record` (`dict`): The raw data record (a dictionary) that needs to be cleaned.

##### Return Values

*   `dict`: The cleaned record, with string values stripped of whitespace and all keys converted to lowercase.

##### Usage Example

```python
from data_processor import clean_record

# Example 1: Basic cleaning
raw_data_1 = {
    "  Name  ": " Alice Smith ",
    "AGE": 30,
    "  EMAIL  ": "alice@example.com   "
}
cleaned_data_1 = clean_record(raw_data_1)
print(f"Cleaned Data 1: {cleaned_data_1}")
# Expected output: {'name': 'Alice Smith', 'age': 30, 'email': 'alice@example.com'}

# Example 2: Data with non-string values
raw_data_2 = {
    "ID": 123,
    "  STATUS  ": " ACTIVE ",
    "TIMESTAMP": 1678886400
}
cleaned_data_2 = clean_record(raw_data_2)
print(f"Cleaned Data 2: {cleaned_data_2}")
# Expected output: {'id': 123, 'status': 'ACTIVE', 'timestamp': 1678886400}
```

---

#### `validate_data(data_list, required_fields)`

Verifies a list of data records to ensure that each record contains a specified set of required fields. This function is crucial for maintaining data integrity and ensuring that all necessary information is present before further processing.

##### Parameters

*   `data_list` (`list`): A list of dictionaries, where each dictionary represents a data record.
*   `required_fields` (`list`): A list of strings, each representing a field name that must be present in every record.

##### Return Values

*   `tuple`: A tuple containing two elements:
    *   `bool`: `True` if all records are valid (i.e., contain all required fields), `False` otherwise.
    *   `list`: A list of strings, where each string is an error message indicating which record and which field is missing. This list will be empty if all records are valid.

##### Usage Example

```python
from data_processor import validate_data

# Example 1: Data with missing fields
records_to_validate_1 = [
    {'id': 1, 'name': 'Alice', 'email': 'alice@example.com'},
    {'id': 2, 'name': 'Bob'}, # Missing 'email'
    {'id': 3, 'email': 'charlie@example.com', 'status': 'active'} # Missing 'name', 'id'
]
required_fields_1 = ['id', 'name', 'email']

is_valid_1, errors_1 = validate_data(records_to_validate_1, required_fields_1)
print(f"Validation Result 1: Is Valid? {is_valid_1}")
print(f"Validation Errors 1: {errors_1}")
# Expected output:
# Validation Result 1: Is Valid? False
# Validation Errors 1: [
#   'Record 1 is missing required field: email',
#   'Record 2 is missing required field: id',
#   'Record 2 is missing required field: name'
# ]

# Example 2: Valid data
records_to_validate_2 = [
    {'product_id': 'P101', 'item_name': 'Laptop', 'price': 1200},
    {'product_id': 'P102', 'item_name': 'Mouse', 'price': 25},
    {'product_id': 'P103', 'item_name': 'Keyboard', 'price': 75}
]
required_fields_2 = ['product_id', 'item_name', 'price']

is_valid_2, errors_2 = validate_data(records_to_validate_2, required_fields_2)
print(f"\nValidation Result 2: Is Valid? {is_valid_2}")
print(f"Validation Errors 2: {errors_2}")
# Expected output:
# Validation Result 2: Is Valid? True
# Validation Errors 2: []
```