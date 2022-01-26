---

<h3 align = "center" >Project Docs</h3>

---
>Contact Class
<br/>
<h5 align= "center " > Class Declaration</h5>

```c++
#define ll long long // call long long as ll hereinafter
```
```c++
class Contact {};
```
**PRIVATE DATA:**
```c++
private:
    string userName;
    ll userContactNumber;
    bool fav;
```
#
**CONSTRUCTOR:**

<br/>

`Default`
```c++
Contact();
```
#

`Parameterized`
```c++
Contact(const string& userName, ll& userContactNumber);
```
#
**PUBLIC METHODS:**

<br/>

```c++
string Contact::ToString();
```
`Returns all members in string format (UserName$ContactNumber$Fav)`
#
```c++
bool Contact::IsFavourite(void);
```
`Returns Contact is Favourite`
#
**GETTER / SETTER:**

<br/>

```c++
const string& Contact::getUserName();
```
```c++
void Contact::setUserName(const string& userName);
```
```c++
const ll& Contact::getUserContactNumber();
```
```c++
void Contact::setUserContactNumber(ll userContactNumber);
```
```c++
void Contact::SetFav(bool state);
```
#
**OPERATOR OVERLOADING:**

<br/>

```c++
 friend ostream& operator << (ostream& out, Contact& contact);
```
`STD output`
#
```c++
 friend istream& operator >>(istream& in, Contact& contact);
```
`STD input`
#
```c++
 friend ofstream& operator << (ofstream& fileOut , Contact& contact);
```
`STD ofstream `
#
```c++
bool Contact::operator == (Contact& contact);
```
`Return Comparison of both Name & ContactNumber (name == obj.name) && (contact == obj.contact)`
#
```c++
bool Contact::operator >= (Contact& contact);
```
`Returns Obj >= Obj2 . Compares only name!`
#
```c++
bool Contact::operator <= (Contact& contact);
```
`Returns Obj1 <= Obj2 . Compares only name!`
#
```c++
bool Contact::operator != (Contact& obj);
```
`Returns Obj1 != Obj2 . Compares both name and number!`
#
**STATIC METHODS:**

<br/>

```c++
static Contact Contact::StrToContact(string ss);
```
`Converts std::string to Contact Class Object`
#
[View Source Code](https://github.com/Zain-ul-din/Algo-and-Data-Structures-Road-Map/blob/master/C%2B%2B%20DSA%20Project/ContactManagerApp.cpp)










