# ViewController

Force landscape mode 

    func viewDidLoad() {
        let value = UIInterfaceOrientation.LandscapeLeft.rawValue
        UIDevice.currentDevice().setValue(value, forKey: "orientation")
    }

    override func shouldAutorotate() -> Bool {
        return true
    }

Orientation changing method:

    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        if UIDevice.current.orientation.isLandscape {
            print("Landscape")
        } else {
            print("Portrait")
        }
    }

# TableView

Cells separator without left padding:

`cell.separatorInset = .zero`
`cell.layoutMargins = .zero`

Not scrollable table background image:

`tableView.backgroundView = UIImageView(image: UIImage(named: "taylor-swift"))`

# UIVisualEffects
Add blur effect:

    let blurEffect = UIBlurEffect(style: UIBlurEffectStyle.Light)
    let blurView = UIVisualEffectView(effect: blurEffect)
    blurView.frame = imageView.bounds
    imageView.addSubview(blurView)

# Constraints 
Add UIView and constraints for it:

    let timeLineView = UIView(frame: tableView.bounds)
    timeLineView.bounds.size.width = 10
    timeLineView.translatesAutoresizingMaskIntoConstraints = false

    backgroundView.addSubview(timeLineView)    
    
    let margins = tableView.layoutMarginsGuide
    timeLineView.leadingAnchor.constraint(equalTo: margins.leadingAnchor, constant: 10).isActive = true
    timeLineView.widthAnchor.constraint(equalToConstant: 3).isActive = true
