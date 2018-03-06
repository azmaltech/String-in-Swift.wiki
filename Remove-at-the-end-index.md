// remove at the end index

      let myString = "there are too much good person in Malaysia ###"
      let endIndex = myString.index((myString.endIndex), offsetBy: -3)


      let afterRemoveEndIndex = myString.substring(to: endIndex)  // there are too much good person in Malaysia