1. of(T value) : create a Optional Object with value != null
2. ofNullable(T value) : create a Optional Object with value is nullalbe
3. isPresent() 👍 return true if the value is present , else return false
4. orElse() and orElseGet() 👍  return Object of Optional if is not empty, if is empty then return default is parammeter of this method.
orElse() always is excuted (Optional empty or not empty)
orElseGet() only is excuted when Optional is empty
* param of orElseGet() is a lambda expression
5. map() 👍 if Optional is present then excute function that passed to. If that function return not null then return a Optional of result, else return Optoinal empty