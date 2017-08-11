# TableView

Cells separator without left padding:

`cell.separatorInset = .zero`

Not scrollable table background image:

`tableView.backgroundView = UIImageView(image: UIImage(named: "taylor-swift"))`

# UIVisualEffects
Add blur effect:

    let blurEffect = UIBlurEffect(style: UIBlurEffectStyle.Light)
    let blurView = UIVisualEffectView(effect: blurEffect)
    blurView.frame = imageView.bounds
    imageView.addSubview(blurView)