// Remove index after reaching last .(dot) sign index in multiple .(dot) sign index

    let myString = "there are. it is. there are too much good person in Malaysia. some people says it is incorrent"

    let rangeIndex = myString.range(of: ".", options: .backwards)?.lowerBound

    if let substring3 = rangeIndex.map((myString.substring(to:))) {
   
    print(substring3)  // there are. it is. there are too much good person in Malaysia
    }
