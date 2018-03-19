# High Level Design Details

## System Architecture (For Final Version: 2.1)
![](https://github.com/AdityaShingvi/HighlyConcurrentQueueService/blob/master/system_architecture/HighlyConcurrentQueueService.png)

## Version 1: Blocking Queue with Array

### Implementation

1. The initial version uses a simple array as the backing queue (a.k.a main queue) for the library. This version does not include timeout feature (was excluded initially for simplicity giving more focus on all the features except with timeouts)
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
6. Upto this point, I realized that the most important issue that would have created a huge bottle-neck in terms of scaling and concurrency was, using the same queue to maintain the readable and non-readable elements.
7. This lead to Version 2.0 which was a major design change and overcomes the bottle-neck.

## Version 2.0: High Throughput Concurrent Queue - Using Concurrent Linked Queue

### Implementation
This version introduces some important design changes which proved crucial to make it scalable and efficient:
1. This version uses 2 separate queues, one to maintain the readable elements (which is our main queue) and another temporary queue which stores the non-readable elements.
2. The Locking mechanism was removed to make the queue service highly concurrent. The queue was replaced by a ConcurrentLinkedQueue which is a non-blocking queue. The backbone of this queue is its CAS (Compare and Swap) backed operations which ensures atomicity and concurrency.
3. Executor Service is introduced to manage thread pool and their lifecycle. This gives the flexibility to scale from 1 thread to several thousand threads very efficiently. 
4. Scheduled Executors are introduced to handle the read timeout mechanisms within the queue library. Every read operation schedules a thread execution to be run after the specified timeout. This thread removes the element from the temporary queue and adds it back to the main queue to be read by other consumers.
5. The dequeue operation now was done on the temporary queue as the elements were moved to temp queue after read.
6. Few minor improvements were made to this version to give us the final version 2.1 of this library.


## Version 2.1: High Throughput Concurrent Queue - Using Concurrent Linked Queue (Optimized)
1. Instead of using an additional queue for non-readable elements, the already existing map of elementId->Object was utilized.
2. A single Executor Service was used to manage the Producers as well as the Consumers. This gave a more clear concurrent experience in terms of producing and consuming.
3. Dequeue operation is now tied to the map removal as that is where the non-readable elements are. This improved the time complexity for dequeue operation from O(n) to O(1) which is a significant improvement.

## Performance Summary
* This design scaled well and was tested from 50 threads to 5000 threads concurrently. The queue library gives a FIFO behavior along with high throughput. 
* The enqueue/dequeue/read operations operates with O(1) time complexity
* Latency test - (These are taken under one time performance test on a single machine and may not be accurate)

                 50 Threads - Avg. Enqueue Latency = 0.2 ms, Min Latency = 0 ms, Max Latency = 2 ms
                              Avg. Read Latency = 0 ms, Min Latency = 0 ms, Max Latency = 5 ms

                 500 Threads - Avg. Enqueue Latency = 0.2 ms, Min Latency = 0 ms, Max Latency = 1 ms
                               Avg. Read Latency = 0.2 ms, Min Latency = 0 ms, Max Latency = 2 ms

                 1000 Threads - Avg. Enqueue Latency = 0.2 ms, Min Latency = 0 ms, Max Latency = 1 ms
                                Avg. Read Latency = 0.8 ms, Min Latency = 0 ms, Max Latency = 10 ms