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
 
```c++
 void DLinkedList<T>::Push(T& data);
```

```c++
 void DLinkedList<T>::Push_Back(T& data);
```

```c++
 void DLinkedList<T>::Push_After(Node<T>* node , T& data);
```

```c++
 void DLinkedList<T>::Push_Before(Node<T>* node , T& data);
```

```c++
 void DLinkedList<T>::Remove(Node<T>* node);
```

```c++
 void DLinkedList<T>::Pop(void);
```

```c++
 void DLinkedList<T>::RemoveFromLast(void);
```

```c++
 Node<T>* DLinkedList<T>::IsContainNode(T& matchData , bool startFromTail = false) const;
```

```c++
 void DLinkedList<T>::IsEmpty();
```
```c++
 void DLinkedList<T>::IsEmpty();
```
```c++
 bool DLinkedList<T>::IsEmpty();
```
```c++
 bool DLinkedList<T>::Contains(T& Data);
```

```c++
void DLinkedList<T>::Display();
```
**GETTER:**
```c++
Node<T>* DLinkedList<T>::getHead() const;
```

```c++
Node<T>* DLinkedList<T>::getTail() const;
```
