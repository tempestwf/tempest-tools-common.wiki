
### Forward:
 
Arrays are a quick and easy ways to store information, most web apis are based on arrays (via json) and yet the versatility of arrays has not evolved much in decades.
 
The Tempest Tools ArrayHelper provides new functionality for arrays which makes them much more versatile and useful that before.
 
### Core Conept:
 
The goal of the ArrayHelper is to a provide an object that houses an array with all the crucial info different pieces of your application needs to be able to access.
 
The array stored on the ArrayHelper is an instanceof \ArrayObject instead of a true array. This allows it to always be passed by reference, rather than being copied every time it is used.
 
Data stored in the array will often by gathered from your application via use of the ArrayHelpers extract method.
 
Below is a breakdown of the core functionality of the ArrayHelper.
 
### The basics:
 
You can get and set an instance of the array (\ArrayObject) on the ArrayHelper by calling:
getArray
And
setArray
 
Remember that the ArrayHelper deals with an \ArrayObject and not an actual array.
 
You also may pass an instance of \ArrayObject to the constructor of the ArrayHelper to automatically have it stored on the instance of the class.
 
All examples given in this documentation (except the one for extract functionality) will use the following array in the example:
 
`protected function getTestArray():ArrayObject {`
   `return new ArrayObject([`
      `'base'=> [`
          `'extends'=>[],`
          `'closure'=>function (ArrayHelper $arrayHelper) {`
               `return ($arrayHelper instanceof ArrayHelper);`
          `},`
          `'goGetIt'=>'?:one:retrieve',`
          `'templateIt'=>'?im {{:one:retrieve2}} {{:one:retrieve3}}!'`
      `],`
      `'one'=> [`
          `'extends'=>[':base'],`
          `'retrieve'=>'foo',`
          `'retrieve2'=>'mary poppins',`
          `'retrieve3'=>'yall'`
      `],`
      `'two'=> [`
          `'extends'=>[':one']`
      `],`
      `'three'=> [`
          `'extends'=>[':two', ':four']`
      `],`
      `'four'=> [`
          `'extends'=>[]`
      `]`
    `]);`
`}`

### Capabilities:

## Extract:
 
The ArrayHelper can be passed an array of objects into the “extract” method. This method will run through all the objects and insure that implement the “Extractable” interface. It will then call “extractValues” on the object, and add any data that is returned to the ArrayHelpers array.
 
For example, the User entity class which I use in the Tempest Tools Skeleton has this method:

```
public function extractValues() : array
{
   return [
       'userEntity' => [
           'id'=>$this->getId(),
           'name'=>$this->getName(),
           'job'=>$this->getJob(),
           'password'=>$this->getPassword(),
           'email'=>$this->getEmail(),
           'timeDeleted'=>$this->getTimeDeleted()
       ]
   ];
}
```
 
Once called, the array stored on the ArrayHelper will have a key of 'userEntity' which houses the values returned by the extractValues method call.
 
**Sample usage from test case:**

```
$arrayHelper = new ArrayHelper();
$user = new User();
$user->setEmail('bobs@youruncle.com');
$arrayHelper->extract([$user]);
$array = $arrayHelper->getArray();
 
$this->assertSame($array['userEntity']['email'], 'bobs@youruncle.com');
```
 
## Parse:
 
The parse method automatically detects what type of value is passed to the method. Depending on the type of value and the content of the value, different methods will be called internally.
 
The individual ways in which the ArrayHelper works when passed these values is described below.
 
## parseClosure:
 
If the ArrayHelper is passed a closure, it will call that closure and pass it the ArrayHelper as its first argument. It will then return the result from closure. This is useful for when you want to store something dynamic that needs to be evaluated at run time.
 
**Sample usage from test case:**
 
 ```
$testArray = $this->getTestArray();
$arrayHelper = new ArrayHelper($testArray);
$result3 = $arrayHelper->parse($testArray['base']['closure']);
$this->assertTrue($result3);
 ```
 
## parseInheritance:
 
The most powerful feature of the ArrayHelper is inheritance. Now your array configurations can extend each other much as classes do in object oriented programing.
 
Internally, the code looks at the value passed and makes an inheritance path based on contents of the ‘extends’ key in the value passed. This extends key can list paths to other places in the array stored on the ArrayHelper, which in turn can have their own ‘extends’ key listing more paths.
 
**Example:**
* With an array like so:
* *[
*  'base'=> [
*  'extends'=>[]
*  ],
*  'one'=> [
*    'extends'=>[':base']
*  ],
*  'two'=> [
*    'extends'=>[':one']
*  ],
*  'three'=> [
*    'extends'=>[':two', ':four']
*  ],
*  'four'=> [
*  'extends'=>[]
*  ]
*]
* If you pass this method a source like so:
* [
*    'extends'=>[':two', ':four']
*  ]
* You would get a result of:
* ["two", "one", "base", "four"]
 
Once the full inheritance path has been calculated, the “parseInheritance” method will start using array_replace_recursive (going from right to left in the list of inheritance) to apply the values from different paths to the value that was passed to the method.
When it’s done it stores a new key on the result: ‘extended’. This key’s value is the list of the paths that were used by array_replace_recursive to calculate the final value of the array.
 
**Sample usage from test case:**

 ```
$testArray = $this->getTestArray();
$arrayHelper = new ArrayHelper($testArray);
$result4 = $arrayHelper->parse($testArray['three']);
$this->assertSame($result4['extended'], [':two', ':one', ':base', ':four']);
 ```

## parseTemplate:
 
Any string starting with a ‘?’ will be checked for special handling.
 
One of the things these strings able to do is hold placeholders in them. The placeholders contain a path to the data in the array attached to the ArrayHelper and they will be replaced with the contents at those paths.
 
The placeholders must be wrapped in {{}}.
 
**Example:**
* ?{{:key1:subKey1:subKey2}} would return "foo" from array:
* [
*  'key1' => [
*      'subKey1' => [
*          'subKey2' => 'foo'
*      ]
*  ]
* ]
*
 
**Sample usage from test case:**
 
```
$testArray = $this->getTestArray();
$arrayHelper = new ArrayHelper($testArray);
$result2 = $arrayHelper->parse($testArray['base']['templateIt']);
$this->assertSame($result2, 'im mary poppins yall!');
 ```
 
 
## parseStringPath:
 
The ArrayHelpers functionality is largely built around the concept of paths. A path is a string that describes a location of a value in the array. A path is just a “:” separated list of key names, starting from the root of the array.
 
Internally these are broken into an array, and then via the parseArrayPath method, the corresponding value from the array is returned.
 
You must start your values that you intend to be auto parsed as paths with a “?”. However paths are also used else where without the leading “?” -- such as inside of templates, and inside the “extends” value for an array.
 
You also could think of these paths as “aliases” to other data stored on the array.
 
**Example:**
* ?:key1:subKey1:subKey2 would return "foo" from array:
* [
*  'key1' => [
*      'subKey1' => [
*          'subKey2' => 'foo'
*      ]
*  ]
* ]
 
**Sample usage from test case:**
 
```
$testArray = $this->getTestArray();
$arrayHelper = new ArrayHelper($testArray);
$result1 = $arrayHelper->parse($testArray['base']['goGetIt']);
$this->assertSame($result1, 'foo');
 ```
