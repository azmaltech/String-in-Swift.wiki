// show at the start index

    let myString = "there are too much good person in Malaysia ###"
    let endIndex = myString.index((myString.startIndex), offsetBy: 5)


    let afterRemoveStartIndex = myString.substring(to: endIndex)  // there 