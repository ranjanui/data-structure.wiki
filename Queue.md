# Queue
* FIFO - First In First Out
* Linear Data Structure
* Unlike Stack, Queue deletes only the oldest data
* Practical Example - Event loop of web browser, when user click button to do operation it should be handle in the same order in which it is clicked.
* queue us similar to stack, the only difference is item removal

### Operation on Queue
#### enqueue(data) - adds data to queue
#### dequeue() - removes oldest data from queue

### Implementation of Queue
#### Properties of a Queue
```
function Queue() {
  this._oldestIndex = 1;
  this._newestIndex = 1;
  this._storage = {};
}
```

#### Methods of a Queue
##### size()
* Retains correct size of queue
* Retains correct range of keys for queue
```
Queue.prototype.size = function() {
  return this._newestIndex - this._oldestIndex;
}
```

##### enque(data)
* this._newestIndex is the key for this.storage
* increment this._newestIndex by one.
```
Queue.prototype.enque = function(data) {
  this.storage[this._newestIndex] = data;
  this._newestIndex++;
}
```

#### dequeue()
```
Queue.prototype.dequeue = function() {
  var newestIndex = this._newestIndex,
      oldestIndex = this._oldestIndex,
      item;

  if(newestIndex !== oldestIndex) {
    item = this.storage[oldestIndex];
    delete this.storage[oldestIndex];
    this._oldestIndex--;
    return item
  }
}
```

##### Complete Code
```
function Queue() {
  this._oldestIndex = 1;
  this._newestIndex = 1;
  this._storage = {};
}

Queue.prototype.size = function() {
  return this._newestIndex - this._oldestIndex;
}

Queue.prototype.enque = function(data) {
  this.storage[this._newestIndex] = data;
  this._newestIndex++;
}

Queue.prototype.dequeue = function() {
  var newestIndex = this._newestIndex,
      oldestIndex = this._oldestIndex,
      item;

  if(newestIndex !== oldestIndex) {
    item = this.storage[oldestIndex];
    delete this.storage[oldestIndex];
    this._oldestIndex--;
    return item
  }
}
```