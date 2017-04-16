**箭头操作符（->)**  
假设有一个指向类类型对象的指针（或迭代器），下面的表达式相互等价：  
`(*p).foo;  // dereference p to get an object and fetch its member named foo`   
`p->foo;    // equivalent way to fetch the foo from the object to which p points`  
具体地，可将same_isbn的调用重写为：   
`sp->same_isbn(item2);     // equivalent to (*sp).same_isbn(item2)`