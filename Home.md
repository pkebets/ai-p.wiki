This project intended for research of Machine Learning (ML) and Artificial Intelligence (AI) in test automation.

## Goals
Design intelligent test system which will automatically conduct tests emulating human interactions with a test subject based on visual perception.
The intelligent test system shall automatically:
1. recognize new test subject (TS)
1. preform TS auto-discovery
1. recognize objects
1. capture recognized object's metadata
1. pre-generate basic automated test

## Synopsis
There are 2 basic directions of intelligent test automation:
1. ******Image-based****** visual test automation: utilizes image analyses and object access by object coordinates (i.e. XY pointer coordinates on the screen), without digesting content of a test subject (DOM, Xpath, etc.)
2. ******Data-based****** test automation: utilizes access of test subject objects by programatic object references, such as ObjectID, Object Name, AutomationID, xPath, DOM etc.
## High-level logic
![High-level logic](https://github.com/pkebets/ai-p/blob/master/wiki/AI-Test-Conceptual-Flow-2.png)
## AI Test - conceptual design
![AI Test - conceptual design](https://github.com/pkebets/ai-p/blob/master/wiki/AI_Test_Conceptual_Design-2.png)

## Image processing flow
1. capture image
2. identify objects
3. catalog objects and their metadata
4. compare objects

### Identify each object
1. capture screen resolution @screenshot
2. draw outline box
3. calculate center coordinates: XY=234:345
4. determine caption: “email” 
5. determine type: “textbox”
6. capture parent object name: “sign In”

#### Object types
* Button
* Text Field
* Text Area (Multiline textbox)
* Check Box
* Radio Button
* Label
* Select
* Slider
* Link
* List
* Drop-down
* Image (i.e. Logo etc.)
* Video
* Grid (data table)

**WebPage**

![](https://github.com/pkebets/ai-p/blob/master/wiki/Screenshot_AI_object_recon.jpg)

**xBox One**

![xBox screenshot](https://github.com/pkebets/ai-p/blob/master/wiki/xBox_Screenshot2_MLB.jpg)

## Screen Objects reference - FindBy (XY) 
A unified test subject definition will have multiple references to the same object: XY coordinates (different, by screen resolution) and programatic (ObjectID, Object Name, AutomationID, xPath).
Object coordinates shall be correlated to the screen size on which they were identified. Use screen size "ID" based on the standard [screen size definitions](https://github.com/pkebets/ai-p/wiki/Screen-Size-definitions)
### unified test object definition 
```
driver.manage().window().maximize();
screenTypeID = getScreenTypeID (driver.manage().window().getSize())); 
   //webdriver returns: (3840, 2160),
   //matching getScreenTypeID: "4KUHD"
   //see https://github.com/pkebets/ai-p/wiki/Screen-Size-definitions

   // introduce extended selenium and appium object locator by XY coordinates, 
   // which will be used to position cursor over the object.
   @FindBy(XY =(getObjectCoordinatesFromObjectRegistry(this.pageObjectID,this.pageObjectID.objectID,screenTypeID)))
   public ExtendedObjectElement lastNameXY;

   @FindBy(xpath = "//div[@id='lastName']/p")
   public ExtendedObjectElement lastNameX;

   @FindBy(id = "lastName")
   public ExtendedObjectElement lastNameID;
	
   @FindBy(linkText = "Last Name")
   public ExtendedObjectElement lastNameT;
```
## ML/AI technology notes
### AWS:
* https://aws.amazon.com/amazon-ai/
* https://aws.amazon.com/machine-learning/
* https://aws.amazon.com/rekognition/
* MXNet: http://mxnet.io Optimized C++, supports 7 languages, Python, C++, Scala: Imperative/Declarative
### Google:
* Google MI: https://research.google.com/pubs/MachineIntelligence.html
* TensorFlow: https://www.tensorflow.org  / Declarative
### Microsoft:
* MS Cortana: https://www.microsoft.com/en-us/cloud-platform/what-is-cortana-intelligence-suite
* CNTK - Microsoft Cognitive Toolkit (hard to program): https://www.microsoft.com/en-us/research/product/cognitive-toolkit/
* Azure ML:  https://studio.azureml.net
### Facebook:
* Prophet  - https://github.com/facebookincubator/prophet  
* * NOTE: Just curious which open source ML/AI solutions the Prophet use?
* * Caffe: http://caffe.berkeleyvision.org/tutorial - by Berkley Vision and Learning Center (BVLC). Most deployed framework (used by Facebook) not flexible
* Caffe2 - https://caffe2.ai - new, promising ML learning algorithms!
### Other
* Torch: http://torch.ch - purely research tool, backed by facebook. Imperative/Declarative - just released python support
* Cuda Drivers: https://developer.nvidia.com/cuda-downloads
* Jupyter: http://jupyter.org
* Anaconda: https://docs.continuum.io/ae-notebooks
* Keras - https://keras.io
* Theano - Python - http://deeplearning.net/software/theano
* Apache Spark: https://spark.apache.org/docs/latest/mllib-guide.html
* H2O: http://www.h2o.ai
## Technology stack for POC
* **Python** (or **Scala**) as primary integration language
* Preferred ML solutions to use: [**TensorFlow**](https://www.tensorflow.org)
* Build custom optimized AMI using TensorFlow ([AMI pre-configured by AWS does not work for this project.](https://aws.amazon.com/marketplace/pp/B01M0AXXQB) )
* [OpenCV (Computer Vision library)](http://opencv.org)
* [TensorBox](https://github.com/TensorBox/TensorBox)
* [DarkFlow](https://github.com/thtrieu/darkflow)
## To research
1. Find open source Crowlers/bots for restful service  - google may have some for indexing internet resources
1. Find open source parsers for rest service requests responses
1. Are there any open source data processors?
1. Determine architecture for platform independent Raw Data Storage and Big Data Storage
1. For ML/AI will narrow research to [MXNet](http://mxnet.io) and [TensorFlow](https://www.tensorflow.org)
1. Which language to use?: **Python** is preferred.
1. Build POC as micro service, modular and platform-independent.
## Misc notes
tools for service discovery: https://github.com/LendingClub/mercator