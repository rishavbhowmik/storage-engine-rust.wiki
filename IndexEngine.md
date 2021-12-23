# Index Engine 1

## Index Log File

Index log file serially stores insert/delete operations, while they are updated in memory.

The index in memory is basically a BTreeMap with key as string and value as array of block indexes.

### INSERT INDEX Tupple

```
|-------------------------------|
| ENUM_INSERT          <1 Byte> |
|-------------------------------|
| KEY_LEN             <4 Bytes> | <- Length of key
|-------------------------------|
| KEY_DATA      <KEY_LEN Bytes> | <- Key data
|-------------------------------|
| IND_LEN             <4 Bytes> | <- Index Count
|-------------------------------|
| INDEXS    <4 * IND_LEN Bytes> | <- Array of indexs
|-------------------------------|
```

### DELETE INDEX Tupple

```
|-------------------------------|
| ENUM_DELETE          <1 Byte> |
|-------------------------------|
| KEY_LEN             <4 Bytes> | <- Length of key
|-------------------------------|
| KEY_DATA      <KEY_LEN Bytes> | <- Key data
|-------------------------------|
```

## How it works:

- When a new index is inserted to the Map, Log file is appended with `INSERT INDEX` log. _(insert is same as update)_
- When an index is deleted from the Map, Log file is appended with `DELETE INDEX` log.

## Full flow

### 1. Initialize fresh Index

- Create BTreeMap with key as string and value as array of block indexes, in memory.
- Create Index Log file.
- Append Index Log file as the BTreeMap is updated.

### 2. If Index Log file already has some data

- Create BTreeMap with key as string and value as array of block indexes, in memory.
- Read Index Log file and apply changes to BTreeMap.
- Append Index Log file as the BTreeMap is updated.

### 3. If Index Log file is too big with too many deletes

Now we may need to reduce the size of Index Log file.

- Create BTreeMap with key as string and value as array of block indexes, in memory.
- Read Index Log file and apply changes to BTreeMap.
- Create new Index Log file.
- Append Index Log file with all existing indexs, as `INSERT INDEX` log.
- Use the new Index Log file to update BTreeMap.
