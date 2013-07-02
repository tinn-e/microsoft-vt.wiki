Протестируем метод Join сервлета OurServlet, принимающий две строчки и возвращающий результат их объединения.

* 1.`public void Test() { `
* 2.`String a = "Micro"; // в строку a записываем строчку Micro`
* 3.`String b = "soft"; // в строку b записываем строчку soft`
* 4.`String expResult = "Microsoft"; // строка хранящая ожидаемый результат, т.е. срока Microsoft`
* 5.`String result = OurServlet. Join (a, b); // записываем в строку result, результат работы какого-то метода Join, который должен склеивать строки`
* 6.`assertEquals(expResult, result); //вызываем метод assertEquals, сравнивающий ожидаемый и реальный результаты`
* 7.`}`

Протестируем тот же метод, на нулевых значениях. Наша цель - вывести исключения с сообщением о том, что строки не заполнены.

* 1.`public void TestException() { `
* 2.`String a = null; // в строку a записываем null`
* 3.`String b = null; // в строку b записываем null`
* 4.`try {`
* 5.`String result = OurServlet.Join (a, b);`
* 6.`fail("Exception expected");`
* 7.`}`
* 8.`catch(NullPointerException e){`
* 9.`...`
* 10.`}`
* 11.`}`