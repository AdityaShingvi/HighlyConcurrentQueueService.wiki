# High Level Design Details

## Version 1: Blocking Queue with Array

### Implementation

1. The initial version uses a simple array as the backing queue (a.k.a main queue) for the library. This version does not include timeout feature (was excluded initially for simplicity giving more focus on other features.)
2. We use Reentrant Locks on the enqueue, dequeue and read operations to prevent data loss and ensure thread safety.
3. Two pointers, nextWriteIndex and nextReadIndex hold the next write and read index for the Producers and Consumers respectively and are updated after every enqueue and read operation.
4. As we are using an array we need to reuse the deleted indexes whenever an element is dequeued. To maintain this, we use a PriorityQueue to store all the indexes as the elements are deleted. This list is used by the enqueue operation whenever the main queue reaches its last index, it removes the head index from the PriorityQueue.



## Version 1.1: Blocking Queue with LinkedList

## Version 2: High Throughput Concurrent Queue - Using Concurrent Linked Queue


