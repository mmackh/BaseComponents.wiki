```swift
//
//  ConditionalLayoutViewController.swift
//  BaseComponents Playground
//
//  Created by mmackh on 30/06/2020.
//  Copyright © 2020 proconsult.at gmbh. All rights reserved.
//

import UIKit
import BaseComponents

class ConditionalLayoutViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        
        title = "Music Player"
        view.color(.background, .white)

        if #available(iOS 13.0, *) {
            let musicPlayerView: MusicPlayerView = MusicPlayerView()
            musicPlayerView.frame = view.bounds
            musicPlayerView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
            view.addSubview(musicPlayerView)
        } else {
            // Fallback on earlier versions
        }
    }
}

@available(iOS 13.0, *)
class MusicPlayerView: UIView {
    enum State {
        case compact
        case expanded
    }
    
    static var compactHeight: CGFloat = 64
    static var compactBackgroundColor: UIColor = .init(white: 0.91, alpha: 1)
    
    lazy var splitView: SplitView = {
        addSplitView { [unowned self] (splitView) in
            splitView.addSubview(UIView()) { (parentRect) -> SplitViewLayoutInstruction in
                return self.currentState == .compact ? .init(layoutType: .percentage, value: 100) : .init(layoutType: .percentage, value: 20)
            }
            
            splitView.addSplitView(configurationHandler: { (musicPlayerSplitView) in
                musicPlayerSplitView.color(.background, MusicPlayerView.compactBackgroundColor)
                
                let container = UIView()
                musicPlayerSplitView.addSubview(container, layoutType: .percentage, value: 100)
                container.addConditionalLayoutView { [unowned self] (conditionalLayoutView) in
                    
                    // Compact Layout
                    conditionalLayoutView.addSubviews { (targetView) in
                        targetView.didLayoutSubviews {
                            self.currentTrackTitle
                                .size(.body, .bold)
                                UIView.animate(withDuration: 4.3) {
                                
                                self.playButton.transform = .identity
                            }
                            self.toggleStateButton.transform = .identity
                        }
                        
                        targetView.direction = .horizontal
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(albumImageView, layoutType: .fixed, value: 40)
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(currentTrackTitle, layoutType: .percentage, value: 100)
                        
                        targetView.addSubview(backwardButton, layoutType: .fixed, value: 30)
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(playButton, layoutType: .fixed, value: 30)
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(forwardButton, layoutType: .fixed, value: 30)
                        
                        targetView.addPadding(30)
                        
                        targetView.addSubview(toggleStateButton, layoutType: .automatic, value: 0)
                        
                        targetView.addPadding(15)
                        
                    } conditionHandler: { (traitCollection) -> Bool in
                        return self.currentState == .compact
                    }

                    // Expanded Layout Portrait
                    conditionalLayoutView.addSubviews { (targetView) in
                        targetView.didLayoutSubviews {
                            self.currentTrackTitle
                                .size(.title3, .bold)
                            
                            self.toggleStateButton.transform = .init(rotationAngle: .pi)
                            self.playButton.transform = .init(scaleX: 2.2, y: 2.2)
                        }
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(toggleStateButton, layoutType: .automatic)
                        
                        targetView.addPadding(10)
                        
                        targetView.addSubview(albumImageView, layoutType: .percentage, value: 100, edgeInsets: .init(horizontal: 10, vertical: 10))
                        
                        targetView.addPadding(10)
                        
                        targetView.addSplitView { (splitView) in
                            splitView.direction = .horizontal
                            
                            splitView.addPadding(layoutType: .equal)
                            splitView.addSubview(currentTrackTitle, layoutType: .automatic)
                            splitView.addPadding(layoutType: .equal)
                        } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                            .init(layoutType: .fixed, value: 40)
                        }

                        
                        targetView.addSplitView { (splitView) in
                            splitView.direction = .horizontal
                            
                            splitView.addPadding(layoutType: .percentage, value: 50)
                            
                            splitView.addSubview(backwardButton, layoutType: .fixed, value: 80)
                            splitView.addSubview(playButton, layoutType: .fixed, value: 120)
                            splitView.addSubview(forwardButton, layoutType: .fixed, value: 80)
                            
                            splitView.addPadding(layoutType: .percentage, value: 50)
                            
                        } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                            return .init(layoutType: .fixed, value: 100)
                        }

                        
                        targetView.addPadding(15)
                    } conditionHandler: { (traitCollection) -> Bool in
                        return self.currentState == .expanded && self.bounds.height > self.bounds.width
                    }
                    
                    // Expanded Layout Landscape
                    conditionalLayoutView.addSubviews { (targetView) in
                        targetView.didLayoutSubviews {
                            self.currentTrackTitle
                                .size(.title3, .bold)
                            
                            self.toggleStateButton.transform = .init(rotationAngle: .pi)
                            self.playButton.transform = .init(scaleX: 2.2, y: 2.2)
                        }
                        
                        targetView.addPadding(15)
                        
                        targetView.addSubview(toggleStateButton, layoutType: .automatic)
                        
                        targetView.addPadding(15)
                        
                        targetView.addSplitView { (splitView) in
                            splitView.direction = .horizontal
                            
                            splitView.addSubview(albumImageView, layoutType: .percentage, value: 50)
                            
                            splitView.addPadding(10)
                            
                            splitView.addSplitView { (splitView) in
                                splitView.addSplitView { (splitView) in
                                    splitView.direction = .horizontal
                                    
                                    splitView.addPadding(layoutType: .equal)
                                    splitView.addSubview(currentTrackTitle, layoutType: .automatic)
                                    splitView.addPadding(layoutType: .equal)
                                } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                                    .init(layoutType: .fixed, value: 40)
                                }

                                
                                splitView.addSplitView { (splitView) in
                                    splitView.direction = .horizontal
                                    
                                    splitView.addPadding(layoutType: .percentage, value: 50)
                                    
                                    splitView.addSubview(backwardButton, layoutType: .fixed, value: 80)
                                    splitView.addSubview(playButton, layoutType: .fixed, value: 120)
                                    splitView.addSubview(forwardButton, layoutType: .fixed, value: 80)
                                    
                                    splitView.addPadding(layoutType: .percentage, value: 50)
                                    
                                } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                                    return .init(layoutType: .fixed, value: 100)
                                }
                            } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                                .init(layoutType: .percentage, value: 50)
                            }

                            
                        } valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                            .init(layoutType: .percentage, value: 100)
                        }
                        
                        targetView.addPadding(15)
                    } conditionHandler: { (traitCollection) -> Bool in
                        return self.currentState == .expanded && self.bounds.height < self.bounds.width
                    }
                    
                }
                
                
                let tap = UITapGestureRecognizer { (tap) in
                    self.currentState = self.currentState == .compact ? .expanded : .compact
                }
                musicPlayerSplitView.addGestureRecognizer(tap)
                
            }) { (parentRect) -> SplitViewLayoutInstruction in
                return self.currentState == .compact ? .init(layoutType: .fixed, value: MusicPlayerView.compactHeight) : .init(layoutType: .percentage, value: 80)
            }
            
            splitView.insertSafeAreaInsetsPadding(form: self, paddingDirection: .bottom)
        }
    }()
    
    
    let currentTrackTitle: UILabel = UILabel("Dark Side of the Moon")
        .color(.text, .darkGray)
    let albumImageView: UIImageView = UIImageView().image(urlString: "https://tonimarino.co.uk/wp-content/uploads/2019/11/Dark-Side-of-the-Moon-album-cover-1200x1200.jpeg").mode(.scaleAspectFit)
    let playButton: UIButton = UIButton(symbol: "play.fill")
    let backwardButton: UIButton = UIButton(symbol: "backward.fill")
    let forwardButton: UIButton = UIButton(symbol: "forward.fill")
    lazy var toggleStateButton: UIButton = {
        let button = UIButton(symbol: "chevron.compact.up", weight: .bold, mode: .scaleAspectFit).addAction(for: .touchUpInside) { [unowned self] (button) in
            
                self.currentState = self.currentState == .compact ? .expanded : .compact
        }
        button.tintColor = .lightGray
        return button
    }()
    
    var currentState: State = .compact {
        didSet {
            UIView.animate(withDuration: 0.7, delay: 0, usingSpringWithDamping: 0.8, initialSpringVelocity: 0.7, options: .allowUserInteraction) {
                self.splitView.invalidateLayout()
            } completion: { (completed) in
                
            }

        }
    }
    
    init() {
        super.init(frame: .zero)
        
        splitView.invalidateLayout()
    }
    
    required init?(coder: NSCoder) { fatalError("init(coder:) has not been implemented") }
}
```