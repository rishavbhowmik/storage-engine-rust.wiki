```rs
/// Store data in block of limited size, against a block_index
/// Good for efficient storage and retrieval of data
fn Storage(path: Path, block_len: BlockLen) -> UniformSegmentStorage {}

/// Engine to implement the Blob IORequest interface on top of UniformSegmentStorage
/// - write_request(BlobStorageEngineReq<Vec<u8>>) -> Vec<BlockIndex>
/// - read_request(BlobStorageEngineReq<Vec<BlockIndex>>) -> Vec<u8>
/// - delete_request(BlobStorageEngineReq<Vec<BlockIndex>>) -> Vec<BlockIndex>
fn BlobStorageEngine(storage: &mut Storage) -> SyncSender<BlobStorageEngineReq> {}

/// # LogStorageEngine
/// Engine to implement the Log IORequest interface on top of UniformSegmentStorage
/// Meant to store chained data, where each block data stores index of next block.
/// > lets refer each chained data as a "log"
/// Each Log storage must start with start of main log, at block_index 0
/// Main log stores log of starting block_index of each log
/// - init() // create main log
/// - append_log(log_id, playload: Vec<u8>) // if (!exists(log_id)) { append_log(MAIN_LOG, new_log_entry(log_id))}
/// - delete_log(log_id)
/// - copy_log(source_log_id, destination_log_id)
/// - read_log(log_id) -> Reciver<(byte:u8,isEnd:bool)>
/// Since, LogStorageEngine function on Storage, BlobStorageEngine function can share same storage, once the main log is created.
fn LogStorageEngine(storage: &mut Storage) -> SyncSender<LogStorageEngineReq> {}
```