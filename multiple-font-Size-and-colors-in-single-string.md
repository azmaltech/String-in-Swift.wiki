import UIKit

class ViewController: UIViewController {
    
    let userProfileLikes = "28"
    let userGoldStars = "33"
    let userSilverStars = "22"
    let userTotalFollowers = "44"
    let catName = "Animal is not good part to bangladeshi people"
   
    @IBOutlet weak var label: UILabel!
    
    override func viewDidLoad() {
        
        super.viewDidLoad()
        label.numberOfLines = 0

        
        let stringValue = "\(userProfileLikes  ?? "") Likes | \(Int(userGoldStars  ?? "" )! + Int(userSilverStars)!) Stars | \(userTotalFollowers ?? "") Followers | Category : \(catName  ?? "")"
        
        self.label.text = stringValue
        
        let main_string = stringValue
        
        
        let userProfileLikes_to_Font = "\(userProfileLikes  ?? "")"
        let goldSilverStar_to_Font = "\(Int(userGoldStars  ?? "" )! + Int(userSilverStars)!)"
        let userTotalFollowers_to_Font = "\(userTotalFollowers ?? "")"
        let category_to_color = "\(catName  ?? "")"
        
        let userProfileLike_range = (main_string as NSString).range(of: userProfileLikes_to_Font)
        let goldSilverStar_range = (main_string as NSString).range(of: goldSilverStar_to_Font)
        let userTotalFollowers_range = (main_string as NSString).range(of: userTotalFollowers_to_Font)
        let category_range = (main_string as NSString).range(of: category_to_color)
        
        

        let attribute = NSMutableAttributedString.init(string: main_string)
        
        attribute.addAttribute(NSAttributedString.Key.foregroundColor, value: UIColor.blue , range: category_range)
        
        attribute.addAttribute(NSAttributedString.Key.font, value: UIFont.boldSystemFont(ofSize: 24), range: userProfileLike_range)
        
        attribute.addAttribute(NSAttributedString.Key.font, value: UIFont.boldSystemFont(ofSize: 24), range: goldSilverStar_range)
        
        attribute.addAttribute(NSAttributedString.Key.font, value: UIFont.boldSystemFont(ofSize: 24), range: userTotalFollowers_range)
        
        attribute.addAttribute(NSAttributedString.Key.font, value: UIFont.boldSystemFont(ofSize: 24), range: category_range)
        
      
        label.attributedText = attribute

    }


}
