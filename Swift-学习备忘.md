```
let array = ["The word Phuket actually means mountain jewel.",
             "Phuket is known for its beaches, in particular Patong which is one of the biggest tourist attractions for the island, there are 36 beaches spanning the island in total.",
             "Kathu Mining Museum is a museum established to commemorate the thriving tin mining industry that ruled the island for centuries.",
             "70% of Phuket is covered in mountains stretching north to south."]
label.text = array[Int(arc4random_uniform(UInt32(array.count)))]
```

Timer()
```
timer = Timer.scheduledTimer(timeInterval: 1.0, target: self, selector: #selector(ViewController.updateTimer), userInfo: nil, repeats: true)