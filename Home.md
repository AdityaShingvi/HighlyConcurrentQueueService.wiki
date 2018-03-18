# High Level Design Details

## Version 1: Blocking Queue with Array

### Implementation

1. The initial version uses a simple array as the backing queue (a.k.a main queue) for the library. This version does not include timeout feature (was excluded initially for simplicity giving more focus on other features.)
2. We use Reentrant Locks on the enqueue, dequeue and read operations to prevent data loss and ensure thread safety.
3. Two pointers, nextWriteIndex and nextReadIndex hold the next write and read index for the Producers and Consumers respectively and are updated after every enqueue and read operation.
4. A Map is used to store the mapping of (element-Id -> index) which is populated during the enqueue operation and removed during dequeue (As dequeue operation is based on element-id and not the traditional dequeue)
5. As we are using an array we need to reuse the deleted indexes whenever an element is dequeued. To maintain this, we use a PriorityQueue to store all the indexes as the elements are deleted. This list is used by the enqueue operation whenever the main queue reaches its last index, it removes the head index from the PriorityQueue.
6. Next, the feature that, once an element is read by a consumer, its not available for other consumers until the timeout is expired, is handled as follows. Every time and element is read, it is removed from the queue and re-enqueued at the nextWriteIndex. This ensures that subsequent consumers don't read the same element.
7. This design worked fine with blocking queue fulfilling the desired conditions. But, with introduction of timeouts, this would get complicated. Version 1.1 makes some improvements on this.


## Version 1.1: Blocking Queue with LinkedList

### Implementation



## Version 2: High Throughput Concurrent Queue - Using Concurrent Linked Queue


