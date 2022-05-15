# Practice: NUnit Basics
This document defines the practice and homework assignments for the  "QA Automation" Course @ SoftUni.
## Unit Testing the Collection\<T\> Class
You are given a C# class **Collection\<T\>**, which implements a generic collection, holding an indexed sequence of elements:
  
![image](https://user-images.githubusercontent.com/72747194/168462254-8b1062e0-992b-4f7c-bb77-0b0deff11e92.png)

Write unit tests for the class **Collection\<T\>**. Ensure that the code coverage is high and that all interesting cases are covered: test all public methods, test the auto growing of the underlying array, test with valid and invalid ranges, and try to cover all other special cases.
## Hints
- Test all public methods.
- Think about all the different scenarios, which can happen, e. g. insert at the start, insert at the end, insert at the middle, insert with auto-grow, insert at an invalid position, insert into an empty collection, etc.
- Ensure you test each method with valid and invalid data.
- Implement a performance test with 1 million items, with a timeout.
You may implement the following unit tests:
 
![image](https://user-images.githubusercontent.com/72747194/168462298-e01ddbbf-ed3a-4ba0-87df-0f87da804710.png)
