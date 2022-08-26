## 2. integer

integer is 4-state data type, integer can be either 0,1,x and z which represent a 32-bit signed number. default value of integer is x. integer can hold values ranging from -2^31 to (2^31)-1.

****Syntax :**** `integer variable_name;`  
****Example :**** `integer data;`

![integer](https://user-images.githubusercontent.com/110448382/186824975-f4a0493d-fe8d-4da9-8c6d-f9eaf43de032.png)


## 3. time

time is special data type for simulation time measuring. time is 4-state data type, time represent 64-bit unsigned integer, that can be used in conjunction with the $time system task to hold current simulation time.

****Syntax :**** `time variable_name;`  
****Example :**** `time t;`       
`t=$time;`    

![time](https://user-images.githubusercontent.com/110448382/186825013-5d37ca86-66d8-4012-a437-d9b3c7f4d611.png)


## 4. real

The real data type implemented as a 64-bit real number. Real numbers can be specified in either decimal notation (4.43) or in scientific notation (42e8). initial value of real data type is 0.

****Syntax :**** `real variable_name;`  
****Example :**** `real data;`      
`data = 4.43;`   

![real](https://user-images.githubusercontent.com/110448382/186825049-8e139a76-5e2d-43f1-af75-f8e886d79ef3.png)


## 5. bit

bit is 2-state 32-bit unsigned integer which is used most often testbenches. bit can be either 0 or 1 which represents a single bit. initial value of bit data type is 0.

****Syntax :**** `bit variable_name;`  
****Example :**** `bit data;`        
`bit [0:31] data`    

![bit](https://user-images.githubusercontent.com/110448382/186825098-59e5284a-6a0f-4fdc-8ad6-ff434a685832.png)


## 6. byte

byte is 2-state data type which is used most often testbenches. byte can be either 0 or 1 which represent a 8-bit signed integer. initial value of byte is 0.

****Syntax :**** `byte variable_name;`  
****Example :**** `byte data;`   

![byte](https://user-images.githubusercontent.com/110448382/186825136-81275ffc-0942-43fe-b7bf-5aa42ba24ca9.png)


## 7. shortint 

shortint is 2-state data type, shortint can be either 0 or 1 which represent a 16-bit signed integer. initial value of shortint is 0.

****Syntax :**** `shortint variable_name;`  
****Example :**** `shortint data;`

![shortint](https://user-images.githubusercontent.com/110448382/186825172-17bb35a1-c1a4-4071-ad9f-6e45e9011b8f.png)


## 8. int 

int is 2-state data type which is used most often testbenches. int can be either 0 or 1 which represent a 32-bit signed integer. initial value of int is 0.

****Syntax :**** `int variable_name;`  
****Example :**** `int data;`

![int](https://user-images.githubusercontent.com/110448382/186825210-010b32ee-95c4-4c6e-b638-9f81ec703812.png)


## 9. longint 

longint is 2-state data type, longint can be either 0 or 1 which represent a 64-bit signed integer. initial value of longint is 0.

****Syntax :**** `longint variable_name;`  
****Example :**** `longint data;`

![longint](https://user-images.githubusercontent.com/110448382/186825249-c7470eb9-2738-4218-8d16-ce9634cd5c31.png)







# enum

Enumerated data types defines a set of named values.

****Syntax**** : `enum enum_base_type(optional) { <enum_name_declaration> = constant_expr(optional)...} <enum_type_identifier>;`  

****Example :**** `enum {monday, tuesday, wednesday, thursday, friday, saturday, sunday} days;`

* An enumerated type is stored as type ‘int’ unless specified as something else.
* This type automatically gives a unique value to every name in the list.
* Values default to the ‘int’ type starting at 0 and then incrementing by 1.
* If a value is not specified for a name, it gets the value of the previous name in the list incremented by 1.

In the below figure output of default value of enum. 
  
![default_enum](https://user-images.githubusercontent.com/110448382/186869397-d54b85a0-2276-4c1a-98a1-bc23bfef1ea4.png)

In the below figure output of set value of enum.  

![set_enum](https://user-images.githubusercontent.com/110448382/186869460-cf12764a-49ec-4379-a174-7b3870a0c6e0.png)

---


****enum method :****

sl.no|Method | Description
-- |-- | --
1|first() | returns the value of the first member of the enumeration
2|last() | returns the value of the last member of the enumeration
3|next() | returns the value of next member of the enumeration
4|prev() | returns the value of previous member of the enumeration
5|num() | returns the number of elements in the given enumeration
6|name() | returns the string representation of the given enumeration value


---

### enumerated types data type typedef

In typedef a type name can be given so that the same type can be used in many places.  

****Syntax**** : `typedef enum enum_base_type(optional) { <enum_name_declaration> = constant_expr(optional)...} <enum_type_identifier>;`  

****Example :**** `typedef enum {monday, tuesday, wednesday, thursday, friday, saturday, sunday} week;`  
`week = day;`  

In below figure declare typedef type and output using enum methods.

![typedef_enum](https://user-images.githubusercontent.com/110448382/186874037-c29e2317-5854-4fd9-a859-df544365b10a.png)


---