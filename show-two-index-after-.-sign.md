// show two index after . sign


      var string = "222.9900000"
       var numbers = string.components(separatedBy: ".")
      var number0 = numbers[0]   // 222
      var number1 = numbers[1]  // 3344

      print(numbers)  // "222", "3344"

      let endIndex = number1.index((number1.startIndex), offsetBy: 2)


      let subString = number1.substring(to: endIndex)   // 99
      let finalString = number0 + "." + subString  // 222.99