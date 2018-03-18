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


## Version 1.1: Blocking Queue with Deque

### Implementation

1. The main bottle neck that was observed during improving on Version 1 was the use of array and the overhead of keeping track of different pointers. This definitely wouldn't scale well.
2. In-order to get rid of the moving parts, I decided to use a Deque (LinkedList) as the backing queue instead of array. This reduced the complexity and overhead of managing space, and pointers to a great extent.
3. Apart from this major change, a map was added to keep track of the elements which are read and hence are not readable for subsequent consumers. 
4. Similar to the version 1, every element was moved to the end of the queue (list) after being read once. But, due to the FIFO stye add/remove property of the queue this solution did not work and it failed to surface the newest element to the consumer if the existing queue contains all non-readable elements before adding a new one.
5. There were a few ways this was handled, but in the long run this would cause a problem for scaling.
6. Upto this point, I realized that the most important issue that was and would have created a huge bottle-neck while scaling was trying to use the same queue to maintain the readable and non-readable elements.
7. This lead to the Version 2.0 which was a major design change and overcomes the bottle-neck.

## Version 2.0: High Throughput Concurrent Queue - Using Concurrent Linked Queue

### Implementation
1. This version uses 2 separate queues, one to maintain the readable elements (which is our main queue) and another temporary queue which stores the non-readable elements.

