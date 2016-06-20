Welcome to the MultiStepSlider wiki!
# MultiStepSlider

A custom UIControl which functions like UISlider where you can set multiple intervals with different step values for each interval. 

#Installation

Add following lines in your pod file  
```
pod ‘MultiStepSlider’, '~> 1.1'
```

#Usage
 
```objc
import ‘MultiStepSlider’
```

In interface builder, drag one UIView and set its class as MultiStepSlider.

#### Configuration

```
@IBOutlet weak var slider: MultiStepRangeSlider!
override func viewDidLoad() {
   super.viewDidLoad()
   let intervals = [Interval(min: 50000, max: 100000, stepValue: 10000),
		    Interval(min: 100000, max: 1000000, stepValue: 100000),
		    Interval(min: 1000000, max: 3000000, stepValue: 500000)]
   slider.configureSlider(intervals: intervals, preSelectedRange: nil)
   print("continuous: lower = \(slider.continuousCurrentValues.lower) higher = \(slider.continuousCurrentValues.upper)")
   print("discrete: lower = \(slider.discreteCurrentValue.lower) higher = \(slider.discreteCurrentValue.upper)")
 }
```  