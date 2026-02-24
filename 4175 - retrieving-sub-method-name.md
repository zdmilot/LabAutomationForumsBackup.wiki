# Retrieving Sub-Method Name

- **Topic URL:** https://labautomation.io/t/retrieving-sub-method-name/4175
- **Topic ID:** 4175
- **Total Posts:** 5

---

## [Question #1] William Eborall (@WillEb)
*Posted: 2024-07-25T09:34:15.989Z*

Hi everyone,

Is it possible to retrieve the name of the current sub-method running?

I’m building a sub-method library with functions that can be called by methods, but also by sub-methods within itself. I’d like to be able to detect whether or not the function call is external or internal without having to ask the user configuring the step within a method. Does anyone know if this is possible?

E.g.  
Example 1 - Method 1 > Sub-method Library A > Function X  
Example 2 - Sub-method Library A > Function Y > Function X  
Was Function X called by Method 1 or Function Y?

Many thanks for any help!  
Will

---

## [Reply #2] Brandon Bare (@BrandonBare_Hamilton)
*Posted: 2024-07-25T13:49:05.796Z*

Hi [@WillEb](/u/willeb) ,

You can retrieve the submethod name using the HSL command **GetFunctionName()**. You just need to initialize a variable outside of the code to pass it to the method for you to use. See below:

![image](images/4175_001_2cf4ab8b8f81c77a413bfe975793904909337386.png)

---

## [Reply #3] William Eborall (@WillEb)
*Posted: 2024-07-25T14:10:22.323Z*

Thanks Brandon - that’s really helpful.

Will

---

## [Reply #4] Gareth Price (@Gareth)
*Posted: 2024-07-25T14:25:30.474Z*

That’s what I thought too, initially, but its not quite what Will needs? `GetFunctionName()` will return the submethod name, in which case for his example, will always return “Function X”…

---

## [Reply #5] Roooo (@Roooo)
*Posted: 2024-07-25T20:21:40.565Z*

I’m interpreting it as pass the output of GetFunctionName() to FunctionX as an argument

---
