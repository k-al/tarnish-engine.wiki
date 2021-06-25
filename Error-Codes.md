# All the error codes I have used
(may change in Future)


## 700 Wrong function
The program flow has encountered "deleted" / deprecated function and thus cannot work as intended.

### 70X: A default-constructor is used where it shouldn't.
(often a error message is printed to stdout [should change soon into stderr])

701: Default-constructor of chunk is encountered.
(But needed to exist by std::unordered_map)