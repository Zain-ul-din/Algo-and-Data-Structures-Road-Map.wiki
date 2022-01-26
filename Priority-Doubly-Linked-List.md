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
#
**CONSTRUCTOR:**

<br/>

```c++
DLinkedList(void) = default;
```
#
**PUBLIC METHODS:**

<br/>

```c++
 void DLinkedList<T>::Push(T& data);
```
``Inserts data on the top of list``
#

```c++
 void DLinkedList<T>::Push_Back(T& data);
```
`Appends data at the end of list`

#

```c++
 void DLinkedList<T>::Push_After(Node<T>* node , T& data);
```
`Appends data after the given node`
#
```c++
 void DLinkedList<T>::Push_Before(Node<T>* node , T& data);
```
`Appends data before the given node`
#
```c++
 void DLinkedList<T>::Remove(Node<T>* node);
```
`Removes given node from the list `
#
```c++
 void DLinkedList<T>::Pop(void);
```
`Removes the first element of the list`
#
```c++
 void DLinkedList<T>::RemoveFromLast(void);
```
`Removes the last element of the list`
#
```c++
 Node<T>* DLinkedList<T>::IsContainNode(T& matchData , bool startFromTail = false) const;
```
 `Returns given node present in list`
#
```c++
 bool DLinkedList<T>::IsEmpty();
```
`Returns list is Empty`

#
```c++
 bool DLinkedList<T>::Contains(T& Data);
```
`Returns given data in node`
#
```c++
void DLinkedList<T>::Display();
```
`Displays all list data on console`
#
**GETTER:**

<br/>

```c++
Node<T>* DLinkedList<T>::getHead() const;
```
#
```c++
Node<T>* DLinkedList<T>::getTail() const;
```
#

<br/>

---

<br/>

> Priority Doubly-Linked List Data Structure
<h5 align="center">
Priority linked list use 'doubly-linked list' functionality and it stores data in sorted order
</h5>


<br/>

<p align="center"> Class Declaration</p1>

```C++
template<class T>
class Priority_DLinkedList{}
```
#

**CONSTRUCTOR:**

<br/>

```c++
Priority_DLinkedList(void);
```
#
**PUBLIC METHODS:**
 
<br/>

```c++
 void Priority_DLinkedList<T>::Insert(T& data,bool save=true);
```
``Inserts data in a sorted format. the second argument 'save' allow to save data in text-file ``
#

```c++
 void Priority_DLinkedList<T>::Display(void);
```
`Displays all data on console`

#

```c++
 template<class CB>
    void Priority_DLinkedList<T>::ForEach(CB Func);
```
`ForEach Allow to access all nodes in the list. Where 'CB' is a callBack function that'll be called after every iteration`
`Signature of the function must be same like given in example`
```c++
// Example : CallBack Signature
Func(Node<T>* node, bool &stopItr);
```
` 'bool &stopItr' is a flag by default it's false but, if it'll true iteration will stop `

#

**OPERATOR OVERLOADING:**

<br/>

```c++
 Node<T>* Priority_DLinkedList<T>::operator [] (int &index);
```
` Returns Value at the given index. return null in the case of 'out of index' `
#
```c++
 friend ostream& operator << (ostream& out , Priority_DLinkedList<T>& list)
```
`std output`
#
```c++
 void Priority_DLinkedList<T>::operator -= (int id);
```
`Remove Element by given index`
#
```c++
 void Priority_DLinkedList<T>::operator ++();
```
`Save Data to file if any changes occur on run time`
#
```c++
 void operator += (T& data);
```
 `Similar to 'void Priority_DLinkedList<T>::Insert(T& data,bool save=true)' but no 2nd argu`
#
[View Source Code](https://github.com/Zain-ul-din/Algo-and-Data-Structures-Road-Map/blob/master/C%2B%2B%20DSA%20Project/ContactManagerApp.cpp)

