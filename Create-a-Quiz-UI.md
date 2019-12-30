Let's start with an annotated example of how to create a quiz UI, displaying a question, two buttons (answer A or answer B) and a submission button. BaseComponents used in this example: ControlClosures & SplitView.

```
//
//  QuizViewController.swift
//  PCSplitView
//
//  Created by mmackh on 28.12.19.
//  Copyright © 2019 proconsult.at gmbh. All rights reserved.
//

import UIKit

import BaseComponents

class QuizViewController: UIViewController {

    // Variables for the UI components
    var splitView: SplitView?
    var questionLabel: UILabel?
    var answerA: UIButton?
    var answerB: UIButton?
    
    // State
    var selectedAnswerButton: UIButton?
    var currentQuestion: Dictionary<String,String>?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        title = "Quiz Time!"
        view.backgroundColor = .white
        

        // Initiate root splitView - added unowed self to prevent retain cycles
        splitView = SplitView(superview: self.view) { [unowned self] (splitView) in

            // ensure that the splitView lays the components out in a vertical fashion
            splitView.direction = .vertical
            
            // add top padding to account for navigation bar
            splitView.insertSafeAreaInsetsPadding(form: splitView, paddingDirection: .top)

            // add sub splitView for padding purposes
            SplitView(superSplitView: splitView, valueHandler: { (parentRect) -> SplitViewLayoutInstruction in
                return SplitViewLayoutInstruction(value: 150, layoutType: .fixed)
            }) { (splitViewLabel) in
                
                // add padding to the left of question label
                splitViewLabel.addSubview(UIView(), layoutType: .fixed, value: 25)
                
                // add question label with automatic sizing, depending on content, to splitView
                let questionLabel = UILabel()
                questionLabel.textAlignment = .center
                questionLabel.numberOfLines = 0
                questionLabel.font = .boldSystemFont(ofSize: 24)
                splitViewLabel.addSubview(questionLabel, layoutType: .equal)
                self.questionLabel = questionLabel
                
                // add padding to the right of question label
                splitViewLabel.addSubview(UIView(), layoutType: .fixed, value: 25)
            }
            
            // add 2 buttons for selecting the answer, each with 50% of the remaining hight of the splitView
            let answerA = UIButton()
            answerA.backgroundColor = UIColor.blue.withAlphaComponent(0.1)
            answerA.titleLabel?.font = .systemFont(ofSize: 20)
            answerA.addAction(for: .touchUpInside) { (control) in
                self.selectAnswer(button: control as? UIButton)
            }
            splitView.addSubview(answerA, layoutType: .percentage, value: 50)
            self.answerA = answerA
            
            let answerB = UIButton()
            answerB.titleLabel?.font = .systemFont(ofSize: 20)
            answerB.addAction(for: .touchUpInside) { (control) in
                self.selectAnswer(button: control as? UIButton)
            }
            splitView.addSubview(answerB, layoutType: .percentage, value: 50)
            self.answerB = answerB
            
            // add a submit button for checking the answer, height should be 54px
            let submitButton = UIButton(type: .system)
            submitButton.titleLabel?.font = .boldSystemFont(ofSize: 18)
            submitButton.setTitle("Submit Answer", for: .normal)
            submitButton.addAction(for: .touchUpInside) { (control) in
                self.submitAnswer()
            }
            splitView.addSubview(submitButton, layoutType: .fixed, value: 54)
            
            // add bottom padding to account for the home indicator, if present (this padding will default to 0 on iPhones/iPads with a home button)
            splitView.insertSafeAreaInsetsPadding(form: splitView, paddingDirection: .bottom)
            
        }
        nextQuestion()
    }
    
    func selectAnswer(button: UIButton?) {
        answerA?.backgroundColor = UIColor.blue.withAlphaComponent(0.1)
        answerA?.setTitleColor(.black, for: .normal)
        
        answerB?.backgroundColor = UIColor.purple.withAlphaComponent(0.1)
        answerB?.setTitleColor(.black, for: .normal)
        
        button?.backgroundColor = button?.backgroundColor?.withAlphaComponent(1)
        button?.setTitleColor(.white, for: .normal)
        selectedAnswerButton = button
    }
    
    func submitAnswer() {
        if (selectedAnswerButton == nil) {
            return
        }
        
        let selectedButton: String = (selectedAnswerButton == answerA ? "a" : "b")
        let answeredCorrectly = (currentQuestion?["ans"] == selectedButton)
        
        let alertController = UIAlertController(title: "You answered", message: (answeredCorrectly ? "Correctly, well done!" : "Incorrectly. Try again in the next round!"), preferredStyle: .alert)
        alertController.addAction(UIAlertAction(title: "Next Question", style: .default, handler: { [unowned self] (action) in
            self.nextQuestion()
        }))
        self.present(alertController, animated: true, completion: nil)
        
    }
    
    var currentQuestionIdx: Int = -1
    let questions = [["que":"During good weather, the sky is usually...","a":"Blue","b":"Green","ans":"a"],
                     ["que":"Where is the city of Salzburg located?","a":"Austria","b":"Germany","ans":"a"],
                     ["que":"What UI framework is used to develop iOS apps nativly?","a":"CocoaTouch","b":"UIKit","ans":"b"],
                     ["que":"When it rains it ...","a":"pours","b":"waters the plants","ans":"b"]]
    
    func nextQuestion() {
        currentQuestionIdx += 1
        if (currentQuestionIdx > questions.count - 1) {
            currentQuestionIdx = 0
        }
        
        let question = questions[currentQuestionIdx]
        questionLabel?.text = question["que"]
        answerA?.setTitle(question["a"], for: .normal)
        answerB?.setTitle(question["b"], for: .normal)
        currentQuestion = question
        
        UIView.animate(withDuration: 0.3) {
            self.splitView?.invalidateLayout()
            self.selectAnswer(button: nil)
        }
    }
}
```