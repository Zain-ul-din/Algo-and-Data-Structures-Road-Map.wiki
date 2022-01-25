---

<h3 align = "center" >Project Docs</h3>

---
<br/>
<h5 align= "center " > Class Declaration</h5>


```c++
#define ll long long // call long long as ll hereinafter
class Contact {};
```

**CONSTRUCTOR:**
#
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
#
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









