### Release 3.2

1. Updated the build system from Maven to Gradle. Gradle is more flexible system.
1. Added source code of Utilities.jar to ExpressionOasis? project itself
1. Improved code for Type system and fixed few issues

### Release 3.1

1. Grammar class is loaded from configuration flexibly. Now, developers can implement custom Grammar class and can specify this in configuration. ExpressionOasis? will pick this at runtime.
1. Made config.xml path configurable from System Property (Contribution by Girish Kumar)
1. Made grammar.xml path configurable by exporting it to config.xml
1. Improved code for ExpressionFactory? to improve the performance
1. Defined new way to add function definition using new API in Grammar interface
1. Exposed Grammar through ExpressionEngine? Class, so that user can get the metadata if required and also can add specific metadata like custom function identification etc
1. Added three new String operation expressions > startsWith, endsWith, contains (Contribution by Girish Kumar)
1. Improved documentation

###Release 3.0.1

1. A micro-release with few but important bugs fixes. The new 3.0.1 version should be used to have bug free solution.
1. Fixed issues are: GoogleCode?: #1, #4

###Release 3.0

1. License changed from GPL to LGPLv3, so that more people can be benefited by using this free software
1. Major change in root packages name. Package name is changed from org.ganges.expressionengine to org.vedantatree.expressionoasis
1. Introduced Maven build system, earlier it was based on Ant (Contributions by Kris Marwood)
1. Dynamic function support. Now custom functions can be defined in xml file, i.e. customfunctions.xml. System will pick these functions at runtime and make these available (Contributions by Kris Marwood)
1. Merged configurations in single config.xml file
1. In memory cache for Compiled Expressions - In memory cache may be useful for performance reasons. It can be turned on/off from config by setting value of 'cacheCompiledExpressions' element
1.  Issue #2 , #3 are fixed listed at Google Code
1. Many New test cases have been added

###Release 2.3

1. Support for ternary operator
1. Support for XML expressions, using Xalan XPath
1. XML Expressions will return only String type value.
1. We can change it to other specific types also, like Number, String etc in future depending upon data or we may provide some type casting function
1. Added more test cases
1. More at http://www.vedantatree.com/

###Release 2.2

1. Support for more math functions
1. Support for Bitwise operators
1. Change precedence of operators - http://en.wikipedia.org/wiki/Order_of_operations
1. - Change '=' operator with '=='

###Release 2.1

1. Documentation Update
1. Support for unary operators. Now expressions with unary operators are supported. For example, (!false), (!false && true), (-3 + 2/-4) etc
1. Please refer to http://expressionoasis.vedantatree.com/ and http://www.vedantatree.com/ for further details