***

<h3 align="center">
    PROJECT DOCS
</h3>

***

> Doubly Linked List Data Structure
<h5 align="center">
Doubly-linked is a data structure that contains nodes every node has the address of its next and previous node. Each node consists of a data value.
</h5>

```C++
// Doubly-Linked List Node
template<class T>
class Node{
public:
    T data;
    Node *prev , *next;
};
```
<br/>

<p align="center"> Class Declaration</p1>

```C++
// Doubly Linked List
template<class T> class DLinkedList{}
```
**CONSTRUCTOR:**

```c++
DLinkedList(void) = default;
```

**PUBLIC METHODS:**
 