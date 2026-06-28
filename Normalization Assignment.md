**Normalization**:

1.Normalize the following table into 1 Normal Form:



|**Member\_Id**|**First\_Name**|**Last\_Name**|**Hobbies**|
|-|-|-|-|
|101|Jayson|Mark|Cricket, Swimming, Football|
|102|Ram|Ganesh|Swimming, Running, Music|
|103|Raj|Kishore|Dancing, Singing, Running|

**Solution:** Every cell should contain atomic values.



**Table:**

|**Member\_Id**|**First\_Name**|**Last\_Name**|**Hobbies**|
|-|-|-|-|
|101|Jayson|Mark|Cricket|
|101|Jayson|Mark|Swimming|
|101|Jayson|Mark|Football|
|102|Ram|Ganesh|Swimming|
|102|Ram|Ganesh|Running|
|102|Ram|Ganesh|Music|
|103|Raj|Kishore|Dancing|
|103|Raj|Kishore|Singing|
|103|Raj|Kishore|Running|



**2.**Normalize the following table into 2 Normal Form:



|**Empno**|**Training**|**Training\_Date**|**Dept**|
|-|-|-|-|
|101|Oracle SQL|12-Aug-2015|TT|
|101|Java|21-Aug-2015|BU|
|102|Oracle SQL|18-Sep-2014|TT|

**Solution**: Remove Partial Dependency.



**Emp\_Table**:

|**Empno**|**Training**|**Training\_Date**|
|-|-|-|
|101|Oracle SQL|12-Aug-2015|
|101|Java|21-Aug-2015|
|102|Oracle SQL|18-Sep-2014|



**Training\_Table:**

|**Training**|**Training\_Date**|
|-|-|
|Oracle SQL|TT|
|Java|BU|



3.Normalize the following table into 3 Normal Form:

|**Member\_Id**|**First\_Name**|**Last\_Name**|**Sports**|**Fees**|
|-|-|-|-|-|
|101|Rajesh|Chand|Cricket|100|
|102|Jayesh|Raj|Hockey|80|
|103|Mark|Dorson|Football|90|



**Solution**: Remove Transitive Dependency.



**Member\_Table:**

|**Member\_Id**|**First\_Name**|**Last\_Name**|**Sports**|
|-|-|-|-|
|101|Rajesh|Chand|Cricket|
|102|Jayesh|Raj|Hockey|
|103|Mark|Dorson|Football|



**Sports\_Table**:

|**Sports**|**Fees**|
|-|-|
|Cricket|100|
|Hockey|80|
|Football|90|













