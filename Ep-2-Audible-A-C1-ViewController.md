
import UIKit

class ViewController: UIViewController, UICollectionViewDelegate, UICollectionViewDataSource, UICollectionViewDelegateFlowLayout {
  
 lazy var collectionView: UICollectionView = {
  
    let layout = UICollectionViewFlowLayout()

    let cv = UICollectionView(frame: .zero, collectionViewLayout: layout)
  // default vertical scroll
  layout.scrollDirection = .horizontal
  cv.backgroundColor = .green
    cv.dataSource = self
    cv.delegate = self
  cv.isPagingEnabled = true // it will preview one page by one page
    return cv
  }()
  
  let cellId = "cellIdOne"

  let pages: [Page] = {

    let firstPage =  Page(title: "Share a great listen", message: "It's free to send your books to the people in your life. Every recipient's first book is on us", imageName: "imageName3")
  
    let secondPage = Page(title: "send from your library", message: "Tap the more menu next to any book. Choose \"send this book\"", imageName: "imageName2")
    
    let thirdPage = Page(title: "Send from the player", message: "Tab the more menu in the upper corner. Choose \"Send this Book newly\"", imageName: "imageName1")

    return [firstPage, secondPage, thirdPage]
  }()
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
     view.addSubview(collectionView)

 // use autolayout instead // to make view in full screen, it called UIView extension
   collectionView.anchorToTop(top: view.topAnchor, left: view.leftAnchor, bottom: view.bottomAnchor, right: view.rightAnchor)
    
    collectionView.register(PageCell.self, forCellWithReuseIdentifier: cellId)
  }
  
  func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
    
    return pages.count
  }
  
  func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
    
    let cell = collectionView.dequeueReusableCell(withReuseIdentifier: cellId, for: indexPath) as! PageCell
   
    let page = pages[indexPath.item]
    cell.page = page
    
    return cell
  }
  
  func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {

    return CGSize(width: view.frame.width - 20 , height: view.frame.height - 40) //sir size CGSize(width: view.frame.width, height: view.frame.height)
  }

}
// UIView extension just copy and paste
extension UIView {
  
  func anchorToTop(top: NSLayoutYAxisAnchor? = nil, left: NSLayoutXAxisAnchor? = nil, bottom: NSLayoutYAxisAnchor? = nil, right: NSLayoutXAxisAnchor? = nil) {
    
    anchorWithConstantsToTop(top: top, left: left, bottom: bottom, right: right, topConstant: 0, leftConstant: 0, bottomConstant: 0, rightConstant: 0)
  }
  
  func anchorWithConstantsToTop(top: NSLayoutYAxisAnchor? = nil, left: NSLayoutXAxisAnchor? = nil, bottom: NSLayoutYAxisAnchor? = nil, right: NSLayoutXAxisAnchor? = nil, topConstant: CGFloat = 0, leftConstant: CGFloat = 0, bottomConstant: CGFloat = 0, rightConstant: CGFloat = 0) {
    
    translatesAutoresizingMaskIntoConstraints = false
    
    if let top = top {
      topAnchor.constraint(equalTo: top, constant: topConstant).isActive = true
    }
    
    if let bottom = bottom {
      bottomAnchor.constraint(equalTo: bottom, constant: topConstant).isActive = true
    }
    
    if let left = left {
      leftAnchor.constraint(equalTo: left,constant: leftConstant).isActive = true
    }
    
    if let right = right {
      rightAnchor.constraint(equalTo: right, constant: rightConstant).isActive = true
    
  }
  
  }
}
