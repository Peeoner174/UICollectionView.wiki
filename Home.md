Welcome to the UICollectionView wiki!

В performBatchUpdates всегда первым выполнится удаление эдементов, потом добавление.

toggleDeletes are processed before inserts in batch operations. This means the indexes for the deletions are processed relative to the indexes of the collection view’s state before the batch operation, and the indexes for the insertions are processed relative to the indexes of the state after all the deletions in the batch operation.

https://github.com/onmyway133/DeepDiff