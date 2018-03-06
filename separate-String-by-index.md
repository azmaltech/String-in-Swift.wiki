
// separate String by index


      var string = "222#3344"
     var numbers = string.components(separatedBy: "#")
         var number0 = numbers[0]   // 222
         var number1 = numbers[1]  // 3344

           print(numbers)  // "222", "3344"