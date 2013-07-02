_Протестируем метод Join сервлета OurServlet, принимающий две строчки и возвращающий результат их объединения._

**public void Test()**

**{**

 **String a = "Micro"; // в строку a записываем строчку Micro**

 **String b = "soft"; // в строку b записываем строчку soft**

 **String expResult = "Microsoft"; // строка хранящая ожидаемый результат, т.е. срока Microsoft**

 **String result = OurServlet. Join (a, b); // записываем в строку result, результат работы какого-то метода Join, который должен склеивать строки**

 **assertEquals(expResult, result); //вызываем метод assertEquals, сравнивающий ожидаемый и реальный результаты**
**}**

***




_Протестируем тот же метод, на нулевых значениях. Наша цель - вывести исключения с сообщением о том, что строки не заполнены._




**public void TestException() {**

 **String a = null; // в строку a записываем null**

 **String b = null; // в строку b записываем null**

 **try {**

 **String result = OurServlet.Join (a, b);**

 **fail("Exception expected");**

 **}**

 **catch(NullPointerException e){**

 **...**

 **}**

 **}**

# Кое-что по JUnit

[Тестирование в Java. JUnit](http://habrahabr.ru/post/120101/)