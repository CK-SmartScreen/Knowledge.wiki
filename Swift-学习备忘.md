# Swift3

## 开发过程： 
1. 创建项目   
1. 入资源文件  
**Assistant Editor:**  
放置空间，设置属性  
设计UI layout & Constrains  
连接控件Outlet和Action  
**Standard Editor:**
编写控件的响应，确保各个控件的点击相应正确，可以暂时没有数据。
编写数据算法，得出正确数据，输出。


## Section 1: Foundation
**1. Change the keyboard's "return" key into "Done"**  
Create an action with event "Did End On Exit"  
hide the keyboard after click "Done" button   
`self.resignFirstResponder()`

## Section 4: Actions
**1. Random value generator**  
```
let array = ["The word Phuket actually means mountain jewel.",
             "Phuket is known for its beaches, in particular Patong which is one of the biggest tourist attractions for the island, there are 36 beaches spanning the island in total.",
             "Kathu Mining Museum is a museum established to commemorate the thriving tin mining industry that ruled the island for centuries.",
             "70% of Phuket is covered in mountains stretching north to south."]
label.text = array[Int(arc4random_uniform(UInt32(array.count)))]
```

**1. Timer()**  
```
//how to use timer
timer = Timer.scheduledTimer(timeInterval: 1.0, target: self, selector: #selector(ViewController.updateTimer), userInfo: nil, repeats: true)

// get the current time/date
func updateTimer(){   
        let timerFormatter = DateFormatter()  
        timerFormatter.timeStyle = .medium
        label.text = timerFormatter.string(from: Date())
}
```

**1. Segment**  
```
if textcolourSeg.selectedSegmentIndex == 0 {
            
            label.textColor = UIColor.white
            
}
```


**1. Slider**  
`label.font = UIFont(name: "Verdana", size: CGFloat(fontsizeSlider.value))`

**1. guard**
```
            guard let text = textField.text, let Fahrenheit = Double(text) else {
                
                enterLabel.text = "Please input numbers only!"
                return
                
            }
```