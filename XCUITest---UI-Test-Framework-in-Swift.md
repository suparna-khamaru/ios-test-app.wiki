# Welcome to "XCUITest - UI Test Framework in Swift"

The UI Test Automation Framework used in this sample project has the following prime compositions:

## 1. BaseClass
- extends **XCTestCase** class of XCTest framework
- serves as the universal Base Class to the entire UI Test framework
- All tests in the UI Test project shall follow the commands mentioned in BaseClass 
- Invokes the following methods: 
  - setUp() 
  - tearDown()

## 2. TestClass
- extends the above mentioned **BaseClass**
- consists of tests 

Each test follow **Fluent Page Object Model design Pattern**:

     func testCalculateSum() {
        let calculateScreen = CalculateScreen(app)
        
        calculateScreen
            .enter(number: two, in: calculateScreen.firstTextField)
            .enter(number: five, in: calculateScreen.secondTextField)
            .tapOn(button: calculateScreen.computeButton)
        
        XCTAssertEqual(seven, calculateScreen.actual)
     }


## 3. TestData enum

  
## 4. UniqueId enum
- Accessibility Identifiers
- Intention is to use the same accessibility identifiers in dev code and test code for all the elements

  public enum UniqueId {
    static let answerLabel = "Answer"
    static let firstTextField = "IntegerA"
    static let secondTextField = "IntegerB"
    static let computeButton = "ComputeSumButton"
    
    enum expectedTexts {
        static let computeSumText = "Compute Sum"
    }
  }


## 5. LandingPageElements class

## 6. UIStatus enum 
- Wait for different kind of actions

## 7. CalculateScreen class
- basis of page objects
- consists of optimised test code 
- concentrates on reusability 
- helps in achieving fluent interface 