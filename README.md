## Encoding JSON to BSON and back
Encoding JSON to BSON is rarely done manually (it is too tedious to work with bytes). It is always done by a machine - a special library or the DB itself (e.g. MongoDB).

How it works:
- You write or receive data in JSON. 
- The programme (e.g., MongoDB driver or bson library in Python) automatically converts JSON to BSON.
- When you need to read the data back, the same library converts BSON back to convenient JSON.
- You work with JSON → a machine stores and transmits BSON.

## Here is a simple example using Python with the bson library (it comes with pymongo):
```py
pip install pymongo
from bson import dumps, loads

# our JSON-like dictionary
data = {
    "name": "Anna",
    "age": 25,
    "is_student": False
}

# encode to BSON (machine does it automatically)
bson_data = dumps(data)
print("BSON (in bytes):", bson_data)

# decode back to dictionary (like JSON)
decoded = loads(bson_data)
print("Decoded back:", decoded)
```
Example output:

```py
BSON (in bytes): b'\x30\x00\x00\x00\x02name\x00\x05\x00\x00\x00Anna\x00\x10age\x00\x19\x00\x00\x00\x08is_student\x00\x00\x00'
Decoded back: {'name': 'Anna', 'age': 25, 'is_student': False}
```

- For storage/transmission you use binary BSON.
- For humans/programmers it’s automatically converted back to a normal dictionary/JSON.

## Here’s an example of how to work with a BSON file on disk:

```py
pip install pymongo
from bson import loads, dumps

# saving a dictionary into a BSON file 
data = {
    "name": "Anna",
    "age": 25,
    "is_student": False
}

# encode to BSON (bytes)
bson_data = dumps(data)

# write to file
with open("example.bson", "wb") as f:
    f.write(bson_data)

print("Data saved to example.bson")

# reading back from a BSON file 
with open("example.bson", "rb") as f:
    raw_bson = f.read()

decoded_data = loads(raw_bson)
print("Read from BSON:", decoded_data)
```
A file example.bson is created (in binary form). Then we read it back and convert it into a Python dictionary (similar to JSON).

- "w" = write mode → create/overwrite the file.
- "r" = read mode → open an existing file for reading.
- "b" = binary mode → read/write raw bytes (not text).
#### So:
- "wb" = write binary → we save raw BSON bytes to disk.
- "rb" = read binary → we read raw BSON bytes back from disk.









------------
V.R
