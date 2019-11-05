         extension NSMutableAttributedString {
    
    func setColorForText(textForAttribute: String, withColor color: UIColor) {
        let range: NSRange = self.mutableString.range(of: textForAttribute, options: .caseInsensitive)
        self.addAttribute(NSAttributedStringKey.foregroundColor, value: color, range: range)
    }
    
     }

// viewController

          let mutualFriendLabel: UILabel = {
        
        let label = UILabel()
        label.text = "i love to code in ios"
       
        label.translatesAutoresizingMaskIntoConstraints = false
        return label
    }()



// in setupView

       let stringValue = mutualFriendLabel.text
        
        let attributedString: NSMutableAttributedString = NSMutableAttributedString(string: stringValue!)
        attributedString.setColorForText(textForAttribute: "i love", withColor: UIColor.lightGray)
        attributedString.setColorForText(textForAttribute: "to code", withColor: UIColor(red:0.29, green:0.53, blue:0.91, alpha:1.0))
       attributedString.setColorForText(textForAttribute: "in ios", withColor: UIColor.red)
        
         self.mutualFriendLabel.font = UIFont.systemFont(ofSize: 14)
        
        mutualFriendLabel.attributedText = attributedString
    addSubview(mutualFriendLabel)